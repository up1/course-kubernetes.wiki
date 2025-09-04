# Install kubernetes cluster with minikube
* Ubuntu
* minikube
* kubectl
* docker

## 1. Install Docker
```
$sudo apt update -y
$sudo apt install docker.io -y
$sudo systemctl start docker
$sudo systemctl enable docker
$sudo apt install -y apt-transport-https ca-certificates curl
$sudo apt-get install docker-compose-plugin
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