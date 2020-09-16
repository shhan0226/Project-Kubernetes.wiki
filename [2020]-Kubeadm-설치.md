## 개요
본 프로젝트는 kubeadm을 통해 두개의 가상머신에 Kubernetes를 설치하는 것을 목적으로 한다.

#### 설치 방법은 다음의 사이트를 참고하였다.
- [Kubernetes 공식 사이트](https://kubernetes.io/docs/home/)
- [Installing Kubernetes with deployment tools](https://kubernetes.io/docs/setup/production-environment/tools/)
- [How to Install Kubernetes on Ubuntu 18.04](https://phoenixnap.com/kb/install-kubernetes-on-ubuntu)
- [kubeadm을 사용하여 kubernetes 설치하기 (ubuntu 18.04)](https://medium.com/@dirty49374/kubeadm%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-kubernetes-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0-ubuntu-18-04-61710f0b4db8)
- [How to install Kubernetes on Ubuntu 18.04 Bionic Beaver Linux](https://linuxconfig.org/how-to-install-kubernetes-on-ubuntu-18-04-bionic-beaver-linux)

<br>

***

<br>

## Set up Base
```bash
apt update & apt dist-upgrade
apt-get install curl
apt-get update && apt-get install -y apt-transport-https ca-certificate
```

<br>

## Set up Docker

### Step 1: Install Docker
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -

add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/
$(lsb_release -cs) \
able"
```

### Step 2: Start and Enable Docker
```bash
sudo systemctl enable docker
sudo systemctl status docker
sudo systemctl start docker

docker --version
```

<br>

## Install Kubernetes
### Step 3: Add Kubernetes Signing Key
```bash
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
```

### Step 4: Add Software Repositories
```bash
sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"
```

### Step 5: Kubernetes Installation Tools
```bash
sudo apt-get install kubeadm kubelet kubectl
sudo apt-mark hold kubeadm kubelet kubectl

kubeadm version
```

<br>

## Kubernetes Deployment
### Step 6: Start by disabling the swap memory on each server
```bash
swapoff -a

vi /etc/fstab
# swap에 해당하는 영역을 #로 커맨트
```

### Step 7: Assign Unique Hostname for Each Server Node
```bash
# Master
sudo hostnamectl set-hostname master

# Worker
sudo hostnamectl set-hostname worker1
```

### Step 8: Initialize Kubernetes on Master Node
```bash
kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=10.0.10.21

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Step 9: Deploy Pod Network to Cluster
```bash
# You should now deploy a pod network to the cluster.
# Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
#  https://kubernetes.io/docs/concepts/cluster-administration/addons/
sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
```

### Step 10: Join Worker Node to Cluster
```bash
# Then you can join any number of worker nodes by running the following on each as root:
kubeadm join 10.0.10.21:6443 --token 0r4hhi.tsdtgzvcy0wtjbvv \
    --discovery-token-ca-cert-hash sha256:2385ad1bc116e6c232c016e42e4fba23100b9c3102d23403ffaf175070c64445
```

<br>

## Verify
```bash
# Master
$ kubectl get nodes
NAME      STATUS   ROLES    AGE    VERSION
master    Ready    master   6m4s   v1.19.1
worker1   Ready    <none>   55s    v1.19.1

$ kubectl get pods --all-namespaces
```
