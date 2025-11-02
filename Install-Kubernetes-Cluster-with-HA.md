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

### Load Containerd modules (all nodes)
```
$sudo modprobe overlay
$sudo modprobe br_netfilter

$sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
```

### Configure Kubernetes IPv4 networking 
```
$sudo vi /etc/sysctl.d/k8s.conf

net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward   = 1
```
Apply
```
$sudo sysctl --system
```

## 2. Install Docker Engine on Ubuntu for All nodes
```
$for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done

# Add Docker's official GPG key:
$sudo apt-get update
$sudo apt-get install ca-certificates curl
$sudo install -m 0755 -d /etc/apt/keyrings
$sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
$sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
$echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
$sudo apt-get update

$sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

$sudo systemctl status docker
$sudo systemctl status containerd
```


## 3. Setup Load balance with HAProxy

```
$sudo apt update
$sudo apt install haproxy -y
```

Configure HAProxy
```
$sudo vi /etc/haproxy/haproxy.cfg
```

```
frontend k8s-api
    bind *:6443
    mode tcp
    option tcplog
    default_backend k8s-masters

backend k8s-masters
    mode tcp
    balance roundrobin
    server master1 <control-plane-1-IP>:6443 check
    server master2 <control-plane-2-IP>:6443 check
    server master3 <control-plane-3-IP>:6443 check
```

Restart and check status
```
$sudo systemctl restart haproxy
$sudo systemctl status haproxy
```

Check connection to LB
```
$telnet lb-ip 6443
```

## 4. Initialize the First Control Plane Node
* [Create cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

Initial cluster
```
$sudo kubeadm init --control-plane-endpoint "<haproxy_ip>:6443" --upload-certs
```

Config containerd
* Remove disabled_plugins = ["cri"] 
```
$vi /etc/containerd/config.toml
```
and restart containerd

```
$sudo systemctl restart containerd
$sudo systemctl status containerd
```

To start using your cluster, you need to run the following as a regular user:
```
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

And join command from other control plane
```
$sudo kubeadm join <haproxy_ip>:6443 --token <your_token> \
    --discovery-token-ca-cert-hash sha256:<hash> \
    --control-plane --certificate-key <certificate_key>
```

Check nodes in cluster
```
$kubectl get node
NAME       STATUS   ROLES           AGE   VERSION
server01   Ready    control-plane   99s   v1.33.5

$kubectl get pods -n kube-system -o wide
$journalctl -xeu kubelet
$sudo systemctl status kubelet
```

Got error !!
```
Container runtime network not ready" networkReady="NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized"

```

Get url to join worker node or data plane
```
$sudo kubeadm token create --print-join-command
```


## 5. Install the Network Plugin (CNI)
* To enable communication between nodes, install a [network plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
* https://kubernetes.io/docs/concepts/cluster-administration/addons/
* https://github.com/flannel-io/flannel


Got error !!
```
$kubectl get node
```

Install on first control plane node
```
$kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
$kubectl get pods -n kube-flannel -o wide
```

## 6. Try to deploy ...
```
$kubectl apply -f https://k8s.io/examples/pods/simple-pod.yaml

$kubectl get pod
```

## Delete cluster
* https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-reset/
```
$kubectl config get-contexts

$kubectl config delete-cluster kubernetes

$sudo rm -rf /var/lib/etcd
$sudo systemctl stop kubelet
$sudo kubeadm reset
$sudo systemctl restart kubelet

# Try to create !!
```

Error :: Warning  DNSConfigForming  9m34s (x19 over 10m)   kubelet  Nameserver limits were exceeded, some nameservers have been omitted, the applied nameserver line is: 67.207.67.3 67.207.67.2 67.207.67.3
```
$vi /run/systemd/resolve/resolv.conf
```

## Reference websites
* https://www.cherryservers.com/blog/install-kubernetes-ubuntu


