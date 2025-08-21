- Create VMs
- Install Ubuntu
- Confirm netplan setup
# Network

- VLAN - Server
- Subnet - `10.0.0.0/24`
- node - `10.0.0.1x`
- haproxy   -  `10.0.0.20`
- master    - `10.0.0.2x`
- worker    - `10.0.0.3x`


```
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.11' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.12' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.13' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.20' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.21' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.22' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.23' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.31' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.32' 
ssh-keygen -f '/home/brian/.ssh/known_hosts' -R '10.0.0.33' 


```

```/etc/hosts
10.0.0.20 haproxy
10.0.0.21 master-1
10.0.0.22 master-2
10.0.0.23 master-3
10.0.0.31 worker-1
10.0.0.32 worker-2
10.0.0.33 worker-3   
```
## Certs
## Installing the client tools
- Client VM - haproxy
- We will need two tools on the client machine: the Cloud Flare SSL tool to generate the different certificates, and the Kubernetes client, kubectl, to manage the Kubernetes cluster.
### Installing cfssl
1. Download the binaries.
```
wget https://pkg.cfssl.org/R1.2/cfssl_linux-amd64
wget https://pkg.cfssl.org/R1.2/cfssljson_linux-amd64
```
2. Add the execution permission to the binaries.
```
chmod +x cfssl*
```
3. Move the binaries to /usr/local/bin.
```
sudo mv cfssl_linux-amd64 /usr/local/bin/cfssl
sudo mv cfssljson_linux-amd64 /usr/local/bin/cfssljson
```
4. Verify the installation.
```
cfssl version
```
### Installing kubectl
1. Download
```
curl -LO https://dl.k8s.io/release/v1.30.14/bin/linux/amd64/kubectl
```
2. Validate the binary (optional)
```
curl -sSL https://dl.k8s.io/release/v1.30.14/bin/linux/amd64/kubectl.sha256
```
- Validate binary against checksum
```
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```
3. Install kubectl
```
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```
4. Test to ensure the version you installed is up-to-date:
```
kubectl version --client
```

- https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-kubectl-binary-with-curl-on-linux
### Installing the HAProxy load balancer
1. Update the machine.
```
sudo apt-get update
sudo apt-get upgrade -y
```
2. Install HAProxy.
```
sudo apt-get install haproxy -y
```
3. Configure HAProxy to load balance the traffic between the three Kubernetes master nodes.
```/etc/haproxy/haproxy.cfg
global
        log /dev/log    local0
        log /dev/log    local1 notice
        chroot /var/lib/haproxy
        stats socket /run/haproxy/admin.sock mode 660 level admin
        stats timeout 30s
        user haproxy
        group haproxy
        daemon
        
        # Default SSL material locations
        ca-base /etc/ssl/certs
        crt-base /etc/ssl/private

        # See: https://ssl-config.mozilla.org/#server=haproxy&server-ver>
        ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA>
        ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256>
        ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets

defaults
        log     global
        mode    http
        option  httplog
        option  dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
        errorfile 400 /etc/haproxy/errors/400.http
        errorfile 403 /etc/haproxy/errors/403.http
        errorfile 408 /etc/haproxy/errors/408.http
        errorfile 500 /etc/haproxy/errors/500.http
        errorfile 502 /etc/haproxy/errors/502.http
        errorfile 503 /etc/haproxy/errors/503.http
        errorfile 504 /etc/haproxy/errors/504.http


frontend master-frontend
  bind *:6443
  mode tcp
  option tcplog
  default_backend master-backend


backend master-backend
  mode tcp
  option tcp-check
  balance roundrobin
  server master-1 10.0.0.21:6443 check fall 3 rise 2
  server master-2 10.0.0.22:6443 check fall 3 rise 2
  server master-3 10.0.0.23:6443 check fall 3 rise 2


```
4. Restart HAProxy.
```
sudo systemctl restart haproxy
```



## Generating the TLS certificates
### Creating a certificate authority
1. Create the certificate authority configuration file.
- `mkdir cfssl-certs && cd cfssl-certs`
```ca-config.json
{
  "signing": {
    "default": {
      "expiry": "8760h"
    },
    "profiles": {
      "kubernetes": {
        "usages": ["signing", "key encipherment", "server auth", "client auth"],
        "expiry": "8760h"
      }
    }
  }
}
```
2. Create the certificate authority signing request configuration file.
```ca-csr.json
{
  "CN": "Kubernetes",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
  {
    "C": "IE",
    "L": "Cork",
    "O": "Kubernetes",
    "OU": "CA",
    "ST": "Cork Co."
  }
 ]
}
```
3. Generate the certificate authority certificate and private key.
```
cfssl gencert -initca ca-csr.json | cfssljson -bare ca
```
4. Verify that the ca-key. pem and the ca. pem were generated.
```
ls -la
```
### Creating the certificate for the Etcd cluster
1. Create the certificate signing request configuration file.
```kubernetes-csr.json
{
  "CN": "kubernetes",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
  {
    "C": "IE",
    "L": "Cork",
    "O": "Kubernetes",
    "OU": "Kubernetes",
    "ST": "Cork Co."
  }
 ]
}
```
2. Generate the certificate and private key.
```
cfssl gencert \
-ca=ca.pem \
-ca-key=ca-key.pem \
-config=ca-config.json \
-hostname=10.0.0.20,10.0.0.21,10.0.0.22,10.0.0.23,127.0.0.1,kubernetes.default \
-profile=kubernetes kubernetes-csr.json | \
cfssljson -bare kubernetes
```
3. Verify that the kubernetes-key. pem and the kubernetes. pem file were generated.
```
ls -la
```
4. Copy the certificate to each nodes.
```
scp ca.pem kubernetes.pem kubernetes-key.pem support@10.0.0.21:~ 
scp ca.pem kubernetes.pem kubernetes-key.pem support@10.0.0.22:~ 
scp ca.pem kubernetes.pem kubernetes-key.pem support@10.0.0.23:~ 
scp ca.pem kubernetes.pem kubernetes-key.pem support@10.0.0.31:~ 
scp ca.pem kubernetes.pem kubernetes-key.pem support@10.0.0.32:~ 
scp ca.pem kubernetes.pem kubernetes-key.pem support@10.0.0.33:~
```
## Preparing the nodes for kubeadm
### Preparing the 10.0.0.20/21/22/23/31/32/33 machine
#### Step 1: Update and Upgrade Ubuntu
```
sudo apt update && sudo apt upgrade -y
```
	
#### Step 2: Disable Swap
```
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```
	
#### Step 3:  Add Kernel parameters
```
sudo tee /etc/modules-load.d/containerd.conf <<EOF
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter 
```

-  Configure the critical kernel parameters for Kubernetes using the following:
```
sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
```

- Reload the changes:
```
sudo sysctl --system
```

#### Step 4:  Install Containerd Runtime 

```
sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
```    

- Enable the Docker repository:
```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/docker.gpg
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

- Update the package list and install containerd:
```
sudo apt update
sudo apt install -y containerd.io
```       

- Configure containerd to start using systemd as cgroup:
```
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null 2>&1

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
```

- Restart and enable the containerd service:
```
sudo systemctl restart containerd
sudo systemctl enable containerd
```
#### Step 5:  Install Kubernetes

- Add Apt Repository for Kubernetes (All Nodes)
```
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

- Install Kubectl, Kubeadm, and Kubelet
```
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

- **==NOTE!== At this point, skip to [[Multi-master K8S#Installing and configuring Etcd]] onward.**


#### Step 6:  Initialize Kubernetes Cluster with Kubeadm (Run on Master Node)
```
sudo kubeadm init
```

- Run the following commands on the master node to set up your kubeconfig:
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl get nodes
```
#### Step 7: Add Worker Nodes to the Cluster (Worker Nodes)
```
kubeadm join <worker-node-internal-ip>:6443 --token <your-token> --discovery-token-ca-cert-hash <your-hash> 
```

- To generate worker node join cmd:
```
kubeadm token create --print-join-command
```

#### Step 8: Install Kubernetes Network Plugin (Master Node)
```
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml  
```      

#### Step 9: Verify the Cluster and Test (Master Node)

```
kubectl get pods -n kube-system
kubectl get nodes
```  

#### Additional workers
- To add additional worker nodes, run step 1 - 5, then step 8


## Installing and configuring Etcd
- https://dockerlabs.collabnix.com/kubernetes/beginners/Install-and-configure-a-multi-master-Kubernetes-cluster-with-kubeadm.html
- https://blog.devops.dev/setting-up-multi-master-and-multi-worker-kubernetes-with-haproxy-in-ubuntu-26f23ff5e0b5

### Installing and configuring etcd on all 3 master
1. Create a configuration directory for Etcd.
```
sudo mkdir /etc/etcd /var/lib/etcd
```
2. Move the certificates to the configuration directory.
```
sudo mv ~/ca.pem ~/kubernetes.pem ~/kubernetes-key.pem /etc/etcd
```
3. Download the etcd binaries.
```
wget https://github.com/etcd-io/etcd/releases/download/v3.6.0/etcd-v3.6.0-linux-amd64.tar.gz

# Extract the etcd archive.
tar xvzf etcd-v3.6.0-linux-amd64.tar.gz

# Move the etcd binaries to /usr/local/bin.
sudo mv etcd-v3.6.0-linux-amd64/etcd*  /usr/local/bin/
```
4. Create an etcd systemd unit file.
```/etc/systemd/system/etcd. service
[Unit]
Description=etcd key-value store
Documentation=https://github.com/etcd-io/etcd
After=network. target
Wants=network-online. target

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd \
  --name=etcd-<node-number> \
  --data-dir=/var/lib/etcd \
  --listen-peer-urls=https://10.0.0.<node>: 2380 \
  --listen-client-urls=https://10.0.0.<node>: 2379,https://127.0.0.1:2379 \
  --advertise-client-urls=https://10.0.0.<node>: 2379 \
  --initial-advertise-peer-urls=https://10.0.0.<node>: 2380 \
  --initial-cluster=etcd-1=https://10.0.0.21:2380, etcd-2=https://10.0.0.22:2380, etcd-3=https://10.0.0.23:2380 \
  --initial-cluster-state=new \
  --initial-cluster-token=etcd-cluster-1 \
  --client-cert-auth \
  --trusted-ca-file=/etc/etcd/ca. pem \
  --cert-file=/etc/etcd/kubernetes. pem \
  --key-file=/etc/etcd/kubernetes-key. pem \
  --peer-client-cert-auth \
  --peer-trusted-ca-file=/etc/etcd/ca. pem \
  --peer-cert-file=/etc/etcd/kubernetes. pem \
  --peer-key-file=/etc/etcd/kubernetes-key. pem
Restart=always
RestartSec=10 s
LimitNOFILE=40000

[Install]
WantedBy=multi-user. target
```
5. Reload the daemon configuration.
```
sudo systemctl daemon-reload

# Enable etcd to start at boot time.
sudo systemctl enable etcd

# Start etcd.
sudo systemctl start etcd
```
6. Verify that the cluster is up and running.
```
sudo etcdctl \
--endpoints=https://10.0.0.23:2379 \
--cacert=/etc/etcd/ca. pem \
--cert=/etc/etcd/kubernetes. pem \
--key=/etc/etcd/kubernetes-key. pem \
member list
```
7. Check cluster health
```
sudo etcdctl endpoint health --cluster \
--cacert=/etc/etcd/ca. pem \
--cert=/etc/etcd/kubernetes. pem \
--key=/etc/etcd/kubernetes-key. pem
```
## Initializing the master nodes
- https://kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta3/
- https://medium.com/@kosta709/kubernetes-by-kubeadm-config-yamls-94e2ee11244
### Initializing the 1 st Master node 10.0.0.21
```kubeadm-config. yaml 
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.0.0.21
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd. sock
---
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: ClusterConfiguration
kubernetesVersion: v 1.30.14
clusterName: kubernetes-ha-cluster
controlPlaneEndpoint: "10.0.0.20:6443"
etcd:
  external:
    endpoints:
      - https://10.0.0.21:2379
      - https://10.0.0.22:2379
      - https://10.0.0.23:2379
    caFile: /etc/etcd/ca. pem
    certFile: /etc/etcd/kubernetes. pem
    keyFile: /etc/etcd/kubernetes-key. pem
networking:
  podSubnet: 10.30.0.0/24
apiServer:
  # Additional SANs for the API server certificate
  certSANs:
  - "10.0.0.20"  # HAProxy IP
  - "10.0.0.21"  # master-1 IP
  - "10.0.0.22"  # master-2 IP
  - "10.0.0.23"  # master-3 IP
  - "kubernetes"
  - "kubernetes. default"
  - "kubernetes. default. svc"
  - "kubernetes. default. svc. cluster. local"

  extraArgs:
    apiserver-count: "3"
---
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: KubeletConfiguration
cgroupDriver: systemd
---
apiVersion: kubeproxy. config. k 8 s. io/v 1 alpha 1
kind: KubeProxyConfiguration
mode: "ipvs"
```

- Run
```
sudo kubeadm init --config=kubeadm-config. yaml --upload-certs
```
### Initializing 2 nd and 3 rd Master nodes
- On `master-1`:
```
sudo scp -r /etc/kubernetes/pki support@10.0.0.22 :~
sudo scp -r /etc/kubernetes/pki support@10.0.0.23 :~
```
- On `master-2` and `master-3`:
```
rm ~/pki/apiserver.*
sudo mv ~/pki /etc/kubernetes/
```
- Join `master-2` and `master-3` to the cluster:
```template-of-command
#You can now join any number of the control-plane node running the following command on each as root:


sudo kubeadm join <ip_machine_haproxy>: 6443 --token <your-token>--discovery-token-ca-cert-hash sha 256:<hash> --control-plane --certificate-key <cert-key>
```

```actual-command
sudo kubeadm join 10.0.0.20:6443 --token <token>    --discovery-token-ca-cert-hash sha 256:<hash> --control-plane --certificate-key <cert-key>
```

 - Run the following commands on the master nodes to set up your kubeconfig:
```
mkdir -p $HOME/. kube
sudo cp -i /etc/kubernetes/admin. conf $HOME/. kube/config
sudo chown $(id -u):$(id -g) $HOME/. kube/config

kubectl get nodes
```

- To generate worker node join cmd and run on worker nodes:
```
kubeadm token create --print-join-command
```
## Configuring kubectl on the client machine
- Copy `master-1's /etc/kubernetes/admin. conf` to `haproxy's /etc/kubernetes/` directory. (I had to create the kubernetes dir in `haproxy`)
```
sudo mkdir /etc/kubernetes/ # On haproxy node

sudo scp -r /etc/kubernetes/admin. conf  support@10.0.0.20 :~ # On master-1

sudo mv admin. conf /etc/kubernetes # On haproxy node
```

- On `haproxy` run:
```
mkdir -p $HOME/. kube
sudo cp -i /etc/kubernetes/admin. conf $HOME/. kube/config
sudo chown $(id -u):$(id -g) $HOME/. kube/config
```
- Confirm the haproxy client machine can access the Kubernetes API:
```
kubectl cluster-info
kubectl get nodes
```

## Install Kubernetes Network Plugin (Client Node)
```
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml  
```      

### Verify the Cluster and Test (Client Node)

```
kubectl get pods -n kube-system
kubectl get nodes
```

## Posible issues
### Reboot fix
- Run on all nodes;
-  Check service is `"_Active: active (running)_"` -
```systemctl status kubelet``` 
-  Disable swap:
```
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```
- Perform post kubeadm init steps
```
mkdir -p $HOME/. kube
sudo cp -i /etc/kubernetes/admin. conf $HOME/. kube/config
sudo chown $(id -u):$(id -g) $HOME/. kube/config
```
- Check kubelet status
```
systemctl status kubelet

kubectl get nodes
```






https://stackoverflow.com/questions/55555987/my-kubernetes-cluster-is-down-after-reboot/55556384

### Permission issue
- Workaround;
	1. Export KUBECONFIG as root:
```
sudo -i
export KUBECONFIG=/etc/kubernetes/admin. conf
kubectl cluster-info
```

	2.  Use root permissions:
```
sudo kubectl --kubeconfig=/etc/kubernetes/admin. conf cluster-info
```

	3.  For regular user (recommended):
```
# Create .kube directory in your home
mkdir -p $HOME/. kube

# Copy admin. conf to your user's .kube directory
sudo cp /etc/kubernetes/admin. conf $HOME/. kube/config

# Change ownership to your user
sudo chown $(id -u):$(id -g) $HOME/. kube/config

# Set proper permissions
chmod 600 $HOME/. kube/config

# Now test kubectl
kubectl cluster-info
```
### Deploying the overlay network

```
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml  
```

### Delete node
```
# First, drain the node (move all pods to other nodes)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data --force

# Check node status
kubectl get nodes

# Remove the node from cluster
kubectl delete node <node-name>

# Verify removal
kubectl get nodes
```

```
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data --force
kubectl drain worker-2 --ignore-daemonsets --delete-emptydir-data --force
kubectl drain worker-3 --ignore-daemonsets --delete-emptydir-data --force
kubectl get nodes
kubectl delete node worker-1
kubectl delete node worker-2
kubectl delete node worker-3

```

### Print join command
```
kubeadm token create --print-join-command
```

### Reset worker node 
```
# Reset kubeadm on the node itself
sudo kubeadm reset -f

# Clean up remaining files
sudo rm -rf /etc/kubernetes/
sudo rm -rf /var/lib/kubelet/
sudo rm -rf /var/lib/etcd/
sudo rm -rf /etc/cni/net. d/
sudo rm -rf /opt/cni/bin/

# Remove containers
sudo crictl rm $(sudo crictl ps -aq) 2>/dev/null || true
sudo crictl rmi $(sudo crictl images -q) 2>/dev/null || true

# Reset iptables
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X

# Stop and disable services
sudo systemctl stop kubelet
sudo systemctl disable kubelet
sudo systemctl stop containerd
sudo systemctl disable containerd
```

```
systemctl status kubelet
systemctl enable kubelet
systemctl start kubelet
systemctl status kubelet

systemctl status containerd
systemctl enable containerd
systemctl start containerd
systemctl status containerd

```
# etcd
## Documentation
### Background
- https://medium.com/@mughal.asim/high-availability-for-the-kubernetes-control-plane-beyond-node-counts-and-quorum-8af35cdc92b7
- https://kubeops.net/blog/achieving-high-availability-in-kubernetes-clusters
- https://mvallim.github.io/kubernetes-under-the-hood/documentation/kube-masters-and-workers.html
### Setup
- https://superuser.openinfra.org/articles/a-guide-to-kubernetes-etcd-all-you-need-to-know-to-set-up-etcd-clusters/
- https://dockerlabs.collabnix.com/kubernetes/beginners/Install-and-configure-a-multi-master-Kubernetes-cluster-with-kubeadm.html
- https://faun.pub/configuring-ha-kubernetes-cluster-on-bare-metal-servers-with-kubeadm-1-2-1e79f0f7857b
- https://etcd.io/docs/v3.6/

# Kubernetes with Haproxy

## Docs
### Background
- https://rafay.co/ai-and-cloud-native-blog/etcd-kubernetes-what-you-should-know/
- https://rafay.co/ai-and-cloud-native-blog/all-things-kubernetes-application-secrets-part-1/
- https://medium.com/@lubomir-tobek/kubernetes-multi-master-node-cluster-f2081e504983
### Setup
- https://medium.com/@lubomir-tobek/kubernetes-multi-master-node-cluster-f2081e504983
- https://github.com/hub-kubernetes/kubeadm-multi-master-setup
- https://devopscube.com/setup-kubernetes-cluster-kubeadm/
- https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/
- https://navyadevops.hashnode.dev/kubernetes-multi-master-setup-with-loadbalancer-on-ubuntu
- https://blog.devops.dev/setting-up-multi-master-and-multi-worker-kubernetes-with-haproxy-in-ubuntu-26f23ff5e0b5
- [Multi Master Kubernetes Cluster set up with Kubeadm and HAproxy](https://www.youtube.com/watch?v=6Gwg80eEuQk) [Github](https://github.com/frankisinfotech/k8s-HA-Multi-Master-Node)
- 


```
cfssl gencert \
-ca=ca. pem \
-ca-key=ca-key. pem \
-config=ca-config. json \
-hostname=10.0.0.20,10.0.0.21,10.0.0.22,10.0.0.23,127.0.0.1, kubernetes. default \
-profile=kubernetes kubernetes-csr. json | \
cfssljson -bare kubernetes
```


```
scp ca. pem kubernetes. pem kubernetes-key. pem support@10.0.0.21 :~ 
scp ca. pem kubernetes. pem kubernetes-key. pem support@10.0.0.22 :~ 
scp ca. pem kubernetes. pem kubernetes-key. pem support@10.0.0.23 :~ 
scp ca. pem kubernetes. pem kubernetes-key. pem support@10.0.0.31 :~ 
scp ca. pem kubernetes. pem kubernetes-key. pem support@10.0.0.32 :~ 
scp ca. pem kubernetes. pem kubernetes-key. pem support@10.0.0.33 :~
```



```
wget https://github.com/etcd-io/etcd/releases/download/v3.6.0/etcd-v3.6.0-linux-amd64.tar.gz

tar xvzf etcd-v 3.6.0-linux-amd 64. tar. gz

sudo mv etcd-v 3.6.0-linux-amd 64/etcd*  /usr/local/bin/
```

```
[Unit]
Description=etcd
Documentation=https://github.com/coreos


[Service]
ExecStart=/usr/local/bin/etcd \
  --name 10.10.10.90 \
  --cert-file=/etc/etcd/kubernetes. pem \
  --key-file=/etc/etcd/kubernetes-key. pem \
  --peer-cert-file=/etc/etcd/kubernetes. pem \
  --peer-key-file=/etc/etcd/kubernetes-key. pem \
  --trusted-ca-file=/etc/etcd/ca. pem \
  --peer-trusted-ca-file=/etc/etcd/ca. pem \
  --peer-client-cert-auth \
  --client-cert-auth \
  --initial-advertise-peer-urls https://10.0.0.20:2380 \
  --listen-peer-urls https://10.0.0.20:2380 \
  --listen-client-urls https://10.0.0.20:2379,http://127.0.0.1:2379 \
  --advertise-client-urls https://10.0.0.20:2379 \
  --initial-cluster-token etcd-cluster-0 \
  --initial-cluster 10.0.0.20=https://10.10.10.90:2380,10.0.0.21=https://10.0.0.21:2380,10.0.0.22=https://10.0.0.22:2380, 10.0.0.23=https://10.0.0.23:2380 \
  --initial-cluster-state new \
  --data-dir=/var/lib/etcd
Restart=on-failure
RestartSec=5



[Install]
WantedBy=multi-user. target
```


```
sudo tee /etc/kubernetes/kubeadm-config. yaml <<EOF
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.0.0.21
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd. sock
---
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: ClusterConfiguration
kubernetesVersion: v 1.30.14
controlPlaneEndpoint: "10.0.0.20:6443"
networking:
  serviceSubnet: "10.96.0.0/12"
  podSubnet: "192.168.0.0/16"
  dnsDomain: "cluster. local"
apiServer:
  certSANs:
  - "10.0.0.20"
  - "10.0.0.21"
  - "10.0.0.22"
  - "10.0.0.23"
etcd:
  local:
    dataDir: "/var/lib/etcd"
---
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: KubeletConfiguration
cgroupDriver: systemd
---
apiVersion: kubeproxy. config. k 8 s. io/v 1 alpha 1
kind: KubeProxyConfiguration
mode: "ipvs"
EOF
```

```
$ vim config. yaml
apiVersion: kubeadm. k 8 s. io/v 1 alpha 3
kind: ClusterConfiguration
kubernetesVersion: stable
apiServerCertSANs:
- 10.10.10.93
controlPlaneEndpoint: "10.10.10.93:6443"
etcd:
  external:
    endpoints:
    - https://10.10.10.90:2379
    - https://10.10.10.91:2379
    - https://10.10.10.92:2379
    caFile: /etc/etcd/ca. pem
    certFile: /etc/etcd/kubernetes. pem
    keyFile: /etc/etcd/kubernetes-key. pem
networking:
  podSubnet: 10.30.0.0/24
apiServerExtraArgs:
  apiserver-count: "3"
```


```
[Unit]
Description=etcd key-value store
Documentation=https://github.com/etcd-io/etcd
After=network. target
Wants=network-online. target

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd \
  --name=etcd 3 \
  --data-dir=/var/lib/etcd \
  --listen-peer-urls=https://10.0.0.23:2380 \
  --listen-client-urls=https://10.0.0.23:2379,https://127.0.0.1:2379 \
  --advertise-client-urls=https://10.0.0.23:2379 \
  --initial-advertise-peer-urls=https://10.0.0.23:2380 \
  --initial-cluster=etcd 1=https://10.0.0.21:2380, etcd 2=https://10.0.0.22:2380, etcd 3=https://10.0.0.23:2380 \
  --initial-cluster-state=new \
  --initial-cluster-token=etcd-cluster-1 \
  --client-cert-auth \
  --trusted-ca-file=/etc/etcd/ca. pem \
  --cert-file=/etc/etcd/kubernetes. pem \
  --key-file=/etc/etcd/kubernetes-key. pem \
  --peer-client-cert-auth \
  --peer-trusted-ca-file=/etc/etcd/ca. pem \
  --peer-cert-file=/etc/etcd/kubernetes. pem \
  --peer-key-file=/etc/etcd/kubernetes-key. pem
Restart=always
RestartSec=10 s
LimitNOFILE=40000

[Install]
WantedBy=multi-user. target

```

```
sudo etcdctl \
--endpoints=https://10.0.0.23:2379 \
--cacert=/etc/etcd/ca. pem \
--cert=/etc/etcd/kubernetes. pem \
--key=/etc/etcd/kubernetes-key. pem \
member list
  



--insecure-skip-tls-verify=true
```


```
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.0.0.21
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd. sock
---
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: ClusterConfiguration
kubernetesVersion: v 1.30.14
clusterName: kubernetes-ha-cluster
controlPlaneEndpoint: "10.0.0.20:6443"
etcd:
  external:
    endpoints:
      - https://10.0.0.21:2379
      - https://10.0.0.22:2379
	  - https://10.0.0.23:2379
    caFile: /etc/etcd/ca. pem
    certFile: /etc/etcd/kubernetes. pem
    keyFile: /etc/etcd/kubernetes-key. pem
networking:
  podSubnet: 10.30.0.0/24
apiServer:
  # Additional SANs for the API server certificate
  certSANs:
  - "10.0.0.20"  # HAProxy IP
  - "10.0.0.21"  # master-1 IP
  - "10.0.0.22"  # master-2 IP
  - "10.0.0.23"  # master-3 IP
  - "kubernetes"
  - "kubernetes. default"
  - "kubernetes. default. svc"
  - "kubernetes. default. svc. cluster. local"

  extraArgs:
    apiserver-count: "3"
---
apiVersion: kubeadm. k 8 s. io/v 1 beta 3
kind: KubeletConfiguration
cgroupDriver: systemd
---
apiVersion: kubeproxy. config. k 8 s. io/v 1 alpha 1
kind: KubeProxyConfiguration
mode: "ipvs"
```
