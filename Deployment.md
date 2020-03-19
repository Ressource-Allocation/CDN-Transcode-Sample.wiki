These are the steps we did to deploy our instance of the CDN. They are all taken from the original project's documentation.

## Requirements

We are using an **Ubuntu Server 18.04** virtual machine with **8 cpu** cores and **8GB** of RAM, with no graphics card.
We are executing these commands from a sudo-authorized user named _media_ created by running these commands with the **root user**.

```shell
adduser media
  [indicate password and user info]
adduser media sudo
```

## Setup CDN environment

### 0. Clone the repository

We did it from our home directory (`/home/media`).

```shell
git clone git@github.com:Ressource-Allocation/CDN-Transcode-Sample.git
```

### 1. Install the third-party dependency Libraries and tools

```shell
cd ~/CDN-Transcode-Sample
sudo -E ./script/install_dependency.sh
```

### 2. Build

This may take a while.

```shell
cd ~/CDN-Transcode-Sample
mkdir build && cd build
cmake ..
make
```

## Deploy

### 0. Setup Kubernetes master node

Be careful as the last command takes **the current user name**, which is not necessarily _media_.

```shell
cd ~/CDN-Transcode-Sample
sudo -E ./script/Kubernetes_setup_master.sh
sudo sed -i '/- kube-apiserver/a\\    - --service-node-port-range=1-65535' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo chown media:media /home/media/.kube/
```

### 1. Start the service

Our configuration can be found [here](https://github.com/Ressource-Allocation/CDN-Transcode-Sample/wiki/Deployment-configuration).

```shell
cd ~/CDN-Transcode-Sample/build
sudo make start_kubernetes
```

### 2. Stop the service

```shell
cd ~/CDN-Transcode-Sample/build
sudo make stop_kubernetes
```