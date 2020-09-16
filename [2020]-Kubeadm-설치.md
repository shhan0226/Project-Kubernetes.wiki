## 개요
본 프로젝트는 kubeadm을 통해 두개의 가상머신에 Kubernetes를 설치하는 것을 목적으로 한다.

#### 설치 방법은 다음의 사이트를 참고하였다.
- [Kubernetes 공식 사이트](https://kubernetes.io/docs/home/)
- [Installing Kubernetes with deployment tools](https://kubernetes.io/docs/setup/production-environment/tools/)
- [How to Install Kubernetes on Ubuntu 18.04](https://phoenixnap.com/kb/install-kubernetes-on-ubuntu)
- [kubeadm을 사용하여 kubernetes 설치하기 (ubuntu 18.04)](https://medium.com/@dirty49374/kubeadm%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-kubernetes-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0-ubuntu-18-04-61710f0b4db8)
- [How to install Kubernetes on Ubuntu 18.04 Bionic Beaver Linux](https://linuxconfig.org/how-to-install-kubernetes-on-ubuntu-18-04-bionic-beaver-linux)

***
<br>

## Set up Base
```bash
apt update & apt dist-upgrade
apt-get install curl
apt-get update && apt-get install -y apt-transport-https ca-certificate

# 스왑 설정 끄기
swapoff -a

vi /etc/fstab
>
# 스왑관련 부분 주석 처리
```


***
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

***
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


***
<br>

## Kubernetes Deployment
### Step 6: Begin Kubernetes Deployment


### Step 7: Assign Unique Hostname for Each Server Node


### Step 8: Initialize Kubernetes on Master Node


### Step 9: Deploy Pod Network to Cluster

### Step 10: Join Worker Node to Cluster

