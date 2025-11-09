# Руководство по развертыванию k3s на Debian 12

## Оглавление
- [Введение](#введение)
- [Системные требования](#системные-требования)
- [Подготовка системы](#подготовка-системы)
- [Установка k3s](#установка-k3s)
- [Настройка Nginx Ingress](#настройка-nginx-ingress)
- [Установка Longhorn](#установка-longhorn)
- [Установка Rancher Web UI](#установка-rancher-web-ui)
- [Проверка работоспособности](#проверка-работоспособности)
- [Troubleshooting](#troubleshooting)

---

## Введение

Данное руководство описывает процесс развертывания **k3s** - облегченного дистрибутива Kubernetes на Debian 12 в конфигурации single-node с дополнительными компонентами:
- **Nginx Ingress Controller** - для управления внешним доступом к сервисам
- **Longhorn** - распределенная система хранения данных

### Что такое k3s?

k3s - это сертифицированный Kubernetes дистрибутив, оптимизированный для Edge, IoT и ресурсоограниченных сред. Основные преимущества:
- Малый размер бинарника (~70MB)
- Минимальные требования к ресурсам
- Простая установка и обслуживание
- Полная совместимость с Kubernetes API

### Архитектура решения

```
┌─────────────────────────────────────────┐
│         k3s Single Node                  │
│  ┌────────────────────────────────────┐ │
│  │  Control Plane + Worker Node        │ │
│  │  - API Server                       │ │
│  │  - Controller Manager               │ │
│  │  - Scheduler                        │ │
│  │  - Kubelet                          │ │
│  │  - Container Runtime (containerd)   │ │
│  └────────────────────────────────────┘ │
│                                          │
│  ┌────────────────┐  ┌────────────────┐ │
│  │ Nginx Ingress  │  │   Longhorn     │ │
│  │   Controller   │  │   Storage      │ │
│  └────────────────┘  └────────────────┘ │
└─────────────────────────────────────────┘
```

---

## Системные требования

### Минимальные требования для single-node

| Компонент | Минимум | Рекомендуется |
|-----------|---------|---------------|
| CPU | 2 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 40 GB | 100 GB (для Longhorn) |
| OS | Debian 12 (Bookworm) | Debian 12 (свежая установка) |
| Network | 1 Gbps | 1 Gbps+ |

### Дополнительные требования

- **Для Longhorn**: 
  - Минимум 10 GB свободного места на каждом диске для хранилища
  - Установленный `open-iscsi` пакет
  - Директория `/var/lib/longhorn` с достаточным местом

- **Сетевые порты**:
  - `6443` - Kubernetes API
  - `10250` - Kubelet metrics
  - `80/443` - HTTP/HTTPS трафик (Ingress)
  - `2379-2380` - etcd (при HA)

### Программное обеспечение

Необходимые пакеты (будут установлены в процессе):
- `curl`
- `open-iscsi`
- `nfs-common` (опционально, для NFS поддержки)
- `jq` (для удобства работы с JSON)

---

## Подготовка системы

### Шаг 1: Обновление системы

Обновите систему до актуального состояния:

```bash
sudo apt update && sudo apt upgrade -y
```

### Шаг 2: Установка базовых зависимостей

```bash
sudo apt install -y \
  curl \
  apt-transport-https \
  ca-certificates \
  gnupg \
  lsb-release \
  open-iscsi \
  nfs-common \
  jq
```

### Шаг 3: Включение необходимых kernel модулей

Для корректной работы k3s и Longhorn необходимо убедиться, что загружены нужные модули ядра:

```bash
# Добавляем модули в автозагрузку
cat <<EOF | sudo tee /etc/modules-load.d/k3s.conf
overlay
br_netfilter
iscsi_tcp
EOF

# Загружаем модули
sudo modprobe overlay
sudo modprobe br_netfilter
sudo modprobe iscsi_tcp
```

### Шаг 4: Настройка sysctl параметров

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k3s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Применяем настройки
sudo sysctl --system
```

### Шаг 5: Запуск и включение iscsid

Longhorn требует работающий iSCSI daemon:

```bash
sudo systemctl enable --now iscsid
sudo systemctl status iscsid
```

Вы должны увидеть статус `active (running)`.

### Шаг 6: Настройка hostname и hosts (опционально)

Убедитесь, что hostname настроен корректно:

```bash
# Проверка текущего hostname
hostnamectl

# Установка hostname (если нужно)
sudo hostnamectl set-hostname k3s-node1

# Добавление записи в /etc/hosts
echo "127.0.1.1 k3s-node1" | sudo tee -a /etc/hosts
```

Если система использует swap:
```bash
# Проверка swap
free -h

# k3s может работать со swap, но для production рекомендуется его отключить
sudo swapoff -a
sudo sed -i 's/^\(.* swap .*\)/#\1/' /etc/fstab
```
---

## Установка k3s

После успешной подготовки системы переходим к установке k3s.

### Шаг 1: Установка k3s server
Проверим список релизов доступных для установки
```
 curl -s https://api.github.com/repos/k3s-io/k3s/releases | jq -r '.[].tag_name' | head
```

k3s имеет удобный скрипт установки. Мы установим k3s с отключенным встроенным Traefik, так как будем использовать Nginx Ingress.

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.32.9+k3s1 sh -s - server \
  --disable traefik \
  --write-kubeconfig-mode 644
```

**Параметры установки:**
- `--disable traefik` - отключаем встроенный Traefik Ingress (будем использовать Nginx)
- `--write-kubeconfig-mode 644` - делаем kubeconfig читаемым для всех пользователей

**Процесс установки займет 1-3 минуты.** Вы увидите сообщения о скачивании компонентов и запуске сервисов.

### Шаг 2: Проверка статуса k3s

После установки проверьте, что сервис k3s запущен:

```bash
sudo systemctl status k3s
```

Вы должны увидеть:
```
● k3s.service - Lightweight Kubernetes
     Loaded: loaded (/etc/systemd/system/k3s.service; enabled; preset: enabled)
     Active: active (running) since ...
```

### Шаг 3: Настройка kubectl (опционально)

Для удобства работы можно настроить kubectl без sudo. k3s устанавливает свою копию kubectl в `/usr/local/bin/k3s kubectl`.

**Вариант А: Создание алиаса**

```bash
echo "alias kubectl='k3s kubectl'" >> ~/.bashrc
source ~/.bashrc
```

**Вариант Б: Копирование kubeconfig**

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config
```

После этого можно использовать просто `kubectl` вместо `k3s kubectl`.

### Шаг 4: Проверка работы кластера

Проверьте, что кластер работает корректно:

```bash
kubectl get nodes
```

Ожидаемый вывод:
```
NAME        STATUS   ROLES                  AGE   VERSION
k3s-node1   Ready    control-plane,master   1m    v1.28.x+k3s1
```

Статус должен быть **Ready**.

Проверьте состояние всех pods:

```bash
kubectl get pods -A
```

Вы увидите системные поды в namespace `kube-system`:
```
NAMESPACE     NAME                                     READY   STATUS    RESTARTS   AGE
kube-system   coredns-...                              1/1     Running   0          2m
kube-system   local-path-provisioner-...               1/1     Running   0          2m
kube-system   metrics-server-...                       1/1     Running   0          2m
```

Все поды должны иметь статус **Running** и **1/1** в колонке READY.

### Шаг 5: Получение информации о кластере

Получите подробную информацию о версии и компонентах:

```bash
kubectl version --short
kubectl cluster-info
```

### Шаг 6: Настройка автодополнения kubectl (опционально)

Для удобства работы настройте автодополнение команд kubectl:

```bash
# Для bash
kubectl completion bash | sudo tee  ~/.bashrc > /dev/null
source ~/.bashrc

# Проверка автодополнения
kubectl get <TAB><TAB>
```

### Шаг 7: Создание тестового namespace

Создайте тестовый namespace для проверки:

```bash
kubectl create namespace test
kubectl get namespaces
```

### Понимание структуры k3s

После установки k3s создает следующую структуру:

**Важные директории:**
- `/etc/rancher/k3s/` - конфигурационные файлы
- `/var/lib/rancher/k3s/` - данные кластера
- `/etc/rancher/k3s/k3s.yaml` - kubeconfig файл

**Важные файлы:**
- `/usr/local/bin/k3s` - основной бинарник k3s
- `/etc/systemd/system/k3s.service` - systemd unit файл

**Логи и мониторинг:**

```bash
# Просмотр логов k3s
sudo journalctl -u k3s -f

# Просмотр логов через k3s
sudo k3s crictl logs <container-id>

# Список контейнеров
sudo k3s crictl ps
```


### Резервное копирование токена

Сохраните node-token для возможного добавления worker-нод в будущем:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Сохраните этот токен в безопасном месте. Он понадобится, если захотите добавить worker-ноды.

## Установка компонентов

### Установка helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
```
---


------------------
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
--namespace cert-manager --create-namespace \
--set installCRDs=true

kubectl -n cert-manager get pods

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
    acme:
        server: https://acme-staging-v02.api.letsencrypt.org/directory
        email: rp92mi@gamil.com
        privateKeySecretRef:
          name: letsencrypt-staging
        solvers:
        - http01:
            ingress:
              class: nginx
```
------------------


### Установка NGINX Ingress Controller

#### Добавляем репозиторий и обновляем

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

#### Пример установки (NodePort — bare‑metal)

```bash
helm install ingress-nginx ingress-nginx/ingress-nginx \
--namespace ingress-nginx --create-namespace \
--set controller.replicaCount=1 \
--set controller.service.type=NodePort \
--set controller.service.nodePorts.http=30080 \
--set controller.service.nodePorts.https=30443
```

#### Проверка

```bash
kubectl -n ingress-nginx get pods,svc
```

### Установка Rancher (helm)

#### Добавляем репозиторий Rancher и обновляем

```bash
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update
```
#### Установки Rancher (с TLS через cert-manager)

```bash
kubectl create namespace cattle-system

helm install rancher rancher-stable/rancher \
--namespace cattle-system \
--set hostname=rancher.example.com \
--set ingress.tls.source=letsEncrypt \
--set bootstrapPassword=admin \
--set ingress.extraAnnotations."kubernetes\.io/ingress\.class"=nginx \
--set replicas=1
```

#### Проверка статуса

```bash
kubectl -n cattle-system get deploy,sts,pods,ingress
kubectl -n cattle-system get svc
```

### Установка Longhorn (helm)

Необходимо подготовить директорию `/var/lib/longhorn` примаунтить отдельный диск, либо примаунтить в иную диеркторию, при этом указать ее при развертывании Longhorn
```
--set defaultSettings.defaultDataPath="/mnt/longhorn"
```

#### Добавляем Helm репозиторий Longhorn
```bash
helm repo add longhorn https://charts.longhorn.io
helm repo update
```
#### Создаём namespace
```bash
kubectl create namespace longhorn-system
```
#### Установка Longhorn

Простейшая установка по умолчанию:

helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --set defaultSettings.default-replica-count="1" \
  --set persistence.defaultClassReplicaCount=1 \
  --set defaultSettings.default-data-path="/var/lib/longhorn" \
  --set defaultSettings.backup-target="s3://longhorn-backups@us-east-1" \
  --set defaultSettings.backup-target-credential-secret="longhorn-s3-secret" \
  --set defaultSettings.backupstore-poll-interval="300" \
  --set csi.enabled=true \
  --set service.ui.type=ClusterIP


helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --set defaultSettings.default-replica-count="1" \
  --set defaultSettings.default-data-path="/var/lib/longhorn" \
  --set csi.enabled=true \
  --set service.ui.type=ClusterIP

apiVersion: longhorn.io/v1beta2
kind: Setting
metadata:
  name: default-replica-count
  namespace: longhorn-system
value: '{"v1":"3","v2":"3"}'


После установки подожди, пока все поды станут Running:

kubectl get pods -n longhorn-system