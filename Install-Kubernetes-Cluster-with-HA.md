# Install Kubernetes Cluster with HA
```

LB -> master 01, master 02. -> worker 01


```


## 1. For all master nodes and worker nodes
* Install [kubeadm](https://v1-33.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/), kubelet and kubectl

Update
```
$sudo apt update && sudo apt install -y apt-transport-https ca-certificates curl

$curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
$echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Install kubeadm, kubelet and kubectl
```
$sudo apt update
$sudo apt install -y kubeadm kubelet kubectl
$sudo apt-mark hold kubeadm kubelet kubectl
```

Check
```
$kubeadm version
$kubelet --version
$kubectl version --client
```

