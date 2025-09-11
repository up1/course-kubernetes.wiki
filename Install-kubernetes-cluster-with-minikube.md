# Install kubernetes cluster with minikube
* Ubuntu
* minikube
* kubectl
* docker

## 1. Install Docker

Prepare
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```


```
$sudo apt update -y
$sudo apt install docker.io -y
$sudo systemctl start docker
$sudo systemctl enable docker
$sudo apt install -y apt-transport-https ca-certificates curl
$sudo apt-get install docker-compose-plugin -y
```

Check docker
```
$docker version
$docker compose version
```

## 2. Install kubectl
```
$sudo snap install kubectl --classic

$kubectl version --client
```

## 3. Install minikube
```
$curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
$sudo install minikube-linux-amd64 /usr/local/bin/minikube

$minikube version
```

Start minikube with docker driver
```
$minikube start --driver=docker --force
```

Check status of minikube
```
$minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

Get all nodes in cluster
```
$kubectl get node
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   34s   v1.33.1
```

## Remove all
```
1. remove docker 

sudo systemctl stop docker
sudo apt-get purge docker.io
sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

sudo apt-get autoremove -y
sudo apt-get autoclean

2. remove kubectl

sudo snap remove kubectl

3. remove minikube

minikube delete
sudo rm /usr/local/bin/minikube
```