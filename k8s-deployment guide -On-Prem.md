# Building a Six-Node Kubernetes Homelab on Hyper-V with kubeadm, Flannel and MetalLB

*A hands-on walkthrough from Ubuntu virtual machines to a working Nginx LoadBalancer accessible from Windows.*

> **Lab scope:** This is a learning and CKA practice environment, not a production high-availability design. The versions and IP addresses below reflect the successfully tested lab on 21 December 2026. Check current upstream documentation before adapting the commands to another release.

## What we built

We created six Ubuntu 26.04.1 LTS virtual machines using Hyper-V, initialised a Kubernetes v1.37.4 control plane with `kubeadm`, joined five workers, configured Flannel networking, deployed five Nginx replicas and exposed them on the local network with MetalLB.

| VM hostname | IP address | Role |
| --- | --- | --- |
| `k8s-master101` | `192.168.1.101` | Control plane |
| `k8s-node101` | `192.168.1.102` | Worker |
| `k8s-node102` | `192.168.1.103` | Worker |
| `k8s-node103` | `192.168.1.104` | Worker |
| `k8s-node104` | `192.168.1.105` | Worker |
| `k8s-node105` | `192.168.1.106` | Worker |

**Networking:** Windows Hyper-V host `192.168.1.2` on the `External` virtual switch; node LAN `192.168.1.0/24`; Pod network `10.244.0.0/16`; MetalLB pool `192.168.1.200–192.168.1.254`; Nginx external address `192.168.1.200:80`.

**Architecture at a glance:**

```text
Windows host (192.168.1.2)
          |
   Hyper-V External switch / LAN
          |
 MetalLB VIP 192.168.1.200:80
          |
 nginx-service (LoadBalancer)
 ClusterIP 10.110.2.65:80
          |
  5 Nginx Pods on 5 workers
          |
 Flannel Pod network 10.244.0.0/16
```

## 1. Prepare the Hyper-V virtual machines

Create one Ubuntu VM for the control plane and five for workers. Our Hyper-V provisioning script copied an Ubuntu golden VHDX, attached a NoCloud cloud-init ISO, configured an SSH-key-only `devops` account and connected each VM to a switch named `External`.

Suggested lab resources: 4 vCPUs/8 GB RAM for the control plane and 2 vCPUs/4 GB RAM per worker, subject to your host capacity. Ensure all six machines have **unique hostnames, MAC addresses and VM identities**.
<img width="975" height="423" alt="image" src="https://github.com/user-attachments/assets/8319d67e-2960-4989-ad15-91303d8d3041" />


For each VM, verify:

```bash
hostname
hostname -I
cat /etc/os-release
ip route
```

> **Important:** Our cloud-init template used `manage_etc_hosts: true`. If manually maintaining `/etc/hosts`, set `manage_etc_hosts: false` in `/etc/cloud/cloud.cfg.d/99-hosts.cfg`. Also verify the real network interface name before applying static network settings. The Hyper-V switch and router must allow communication among all nodes.

On each VM, if local hostname resolution is needed, add the mappings (without duplicating existing lines):

```text
192.168.1.101 k8s-master101
192.168.1.102 k8s-node101
192.168.1.103 k8s-node102
192.168.1.104 k8s-node103
192.168.1.105 k8s-node104
192.168.1.106 k8s-node105
```

## 2. Prepare Linux on every node

Perform this section on **all six VMs**. We used swap-disabled kubelets for a straightforward kubeadm setup.

### Disable swap persistently

```bash
sudo swapoff -a
sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i '\|^/swap\.img[[:space:]]|s|^|#|' /etc/fstab
swapon --show
```

`swapon --show` should return nothing. If your swap entry is different, edit the appropriate line in `/etc/fstab` instead of assuming `/swap.img`.

### Load kernel modules

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
cat <<'MODULES' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
MODULES
lsmod | grep -E 'overlay|br_netfilter'
```

### Enable packet forwarding and bridge filtering

```bash
cat <<'SYSCTL' | sudo tee /etc/sysctl.d/99-kubernetes.conf
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
SYSCTL
sudo sysctl --system
sysctl net.ipv4.ip_forward
sysctl net.bridge.bridge-nf-call-iptables
```

Both settings returned `1` in our lab. This prepares the Linux networking stack for Pod traffic.

## 3. Install and configure containerd on every node

Kubernetes uses a Container Runtime Interface (CRI) runtime. We selected containerd rather than Docker Engine. Our Ubuntu repository installed **containerd 2.2.2**.

```bash
sudo apt-get update
sudo apt-get install -y containerd
containerd --version
systemctl is-active containerd
```

Generate the containerd v2 configuration and enable systemd cgroups:

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo cp /etc/containerd/config.toml /etc/containerd/config.toml.bak
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
```

Verify:

```bash
grep -n 'SystemdCgroup' /etc/containerd/config.toml
systemctl is-active containerd
sudo ctr plugins ls | grep cri
```

We confirmed `SystemdCgroup = true`, an `active` service and healthy CRI image, runtime and gRPC plugins. **Do not blindly overwrite an existing customised containerd configuration**; inspect and back it up first.

## 4. Install Kubernetes packages

We pinned the cluster to **v1.37.4** using the Kubernetes v1.37 APT repository. Do this on every node, but `kubectl` is only necessary on an administration machine (we installed it on the master).

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
apt-cache policy kubeadm kubelet kubectl
```

On the **control plane**:

```bash
sudo apt-get install -y kubeadm=1.37.4-1.1 kubelet=1.37.4-1.1 kubectl=1.37.4-1.1
sudo apt-mark hold kubeadm kubelet kubectl
```

On each **worker**:

```bash
sudo apt-get install -y kubeadm=1.37.4-1.1 kubelet=1.37.4-1.1
sudo apt-mark hold kubeadm kubelet
```

Verify with `kubeadm version -o short` and `kubelet --version`. Before joining a cluster, kubelet may be inactive or restarting because bootstrap configuration has not yet been generated.

## 5. Initialise the control plane

Run this section **only on `k8s-master101`**. Before initialising, ensure TCP 6443 is not already occupied, containerd is active, swap is off and the Pod CIDR does not overlap your LAN or VPN.

Pre-pull control-plane images:

```bash
sudo kubeadm config images list --kubernetes-version v1.37.4
sudo kubeadm config images pull --kubernetes-version v1.37.4 \
  --cri-socket unix:///run/containerd/containerd.sock
```

Initialise:

```bash
sudo kubeadm init \
  --kubernetes-version=v1.37.4 \
  --apiserver-advertise-address=192.168.1.101 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

The command completed with `Your Kubernetes control-plane has initialized successfully!` and generated a worker join command. **Never publish a live join token or administrator kubeconfig.** If a token is exposed, revoke it and generate a new one.
<img width="975" height="414" alt="image" src="https://github.com/user-attachments/assets/a1f1f470-56f1-4edc-a127-c922cf71c966" />


Configure `kubectl` for the `devops` user:

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
chmod 600 "$HOME/.kube/config"
kubectl cluster-info
kubectl get nodes -o wide
```

Initially, our control plane was `NotReady` because the Pod network was not installed yet.
<img width="975" height="173" alt="image" src="https://github.com/user-attachments/assets/108c1d09-3329-47bc-9c4a-ab1694555628" />


## 6. Install Flannel Pod networking

We chose Flannel's VXLAN backend with `10.244.0.0/16`, matching the CIDR passed to `kubeadm init`. Review the current release manifest and compatibility before applying it.

```bash
curl -fL https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml -o kube-flannel.yml
grep -A 5 'net-conf.json' kube-flannel.yml
kubectl apply -f kube-flannel.yml
kubectl get pods -n kube-flannel -o wide
kubectl get nodes -o wide
```

After Flannel started, the master became `Ready` and both CoreDNS Pods became `Running`.

## 7. Join five worker nodes

Repeat Sections 2–4 on each worker and verify that it can reach the API server:

```bash
curl -k --connect-timeout 3 https://192.168.1.101:6443/readyz
```

In our lab, the response was `ok`. The `-k` flag is used here only for this connectivity check; the actual kubeadm join verifies the cluster CA hash.

On the **master**, generate a fresh command:

```bash
sudo kubeadm token create --print-join-command
```

On each **worker**, run the generated command with sudo:

```bash
sudo kubeadm join 192.168.1.101:6443 \
  --token <REDACTED-TOKEN> \
  --discovery-token-ca-cert-hash sha256:<REDACTED-HASH>
```
<img width="975" height="404" alt="image" src="https://github.com/user-attachments/assets/56d550d4-1c08-4163-a712-2f66a223ca17" />

Use the actual freshly generated values, not the placeholders. We joined nodes one at a time and checked:

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-flannel -o wide
kubectl get pods -n kube-system -o wide
```
<img width="1571" height="653" alt="image" src="https://github.com/user-attachments/assets/73d7bdfc-2c99-4291-9ff7-ad50ceac9f66" />


**Observed result:** all six nodes `Ready`, six Flannel Pods `1/1 Running`, six kube-proxy Pods running and two CoreDNS Pods running.

## 8. Deploy a five-replica Nginx application

On the master:

```bash
kubectl create namespace cka-practice
kubectl create deployment nginx --image=nginx:stable --replicas=5 -n cka-practice
kubectl rollout status deployment/nginx -n cka-practice
kubectl get pods -n cka-practice -o wide
```

The rollout succeeded. In this particular run, the scheduler placed one Nginx Pod on each of the five workers; this distribution is **not guaranteed** merely by setting five replicas.

Expose Nginx internally:

```bash
kubectl expose deployment nginx --name=nginx-service \
  --port=80 --target-port=80 --type=ClusterIP -n cka-practice
kubectl get svc -n cka-practice
kubectl get endpointslices -n cka-practice \
  -l kubernetes.io/service-name=nginx-service
```


The Service received ClusterIP `10.97.126.185` and five backend endpoints. The master returned `HTTP/1.1 200 OK` when tested with:

```bash
curl -I http://10.97.126.185
```
<img width="1319" height="825" alt="image" src="https://github.com/user-attachments/assets/248e1da0-97a9-4fb0-ac43-721ac0c4fa2a" />


We also verified DNS from a temporary Pod:

```bash
kubectl run curl-test --image=curlimages/curl --restart=Never \
  -n cka-practice --command -- sleep 3600
kubectl wait --for=condition=Ready pod/curl-test -n cka-practice --timeout=120s
kubectl exec -n cka-practice curl-test -- curl -I http://nginx-service
kubectl delete pod curl-test -n cka-practice
```

That DNS-based HTTP request also returned `200 OK`.

## 9. Expose Nginx to the Windows host with MetalLB

A ClusterIP is normally reachable only inside the cluster. On this on-premises Hyper-V setup, we installed **MetalLB v0.16.2 in Layer 2 mode** to advertise a dedicated LAN address for a Kubernetes `LoadBalancer` Service.

> **IP safety:** The range `192.168.1.200–192.168.1.254` must be explicitly excluded from router DHCP and reserved for MetalLB. Verify no devices or other services use those addresses. `192.168.1.255` is the broadcast address and is excluded. The lab's successful test does not itself prove that every address in the pool is conflict-free.

Install MetalLB:

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.2/config/manifests/metallb-native.yaml
kubectl rollout status daemonset/speaker -n metallb-system --timeout=180s
kubectl get pods -n metallb-system -o wide
```
<img width="1371" height="885" alt="image" src="https://github.com/user-attachments/assets/0fbd6690-f981-4f41-97a2-e3e2ae8a1932" />


All six speakers and the controller eventually reported `1/1 Running`. Brief initial `memberlist` Secret mount warnings cleared during startup.

Create `metallb-pool.yaml`:

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: homelab-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.1.200-192.168.1.254
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: homelab-l2
  namespace: metallb-system
spec:
  ipAddressPools:
    - homelab-pool
```

Apply and verify:

```bash
kubectl apply -f metallb-pool.yaml
kubectl get ipaddresspools -n metallb-system
kubectl get l2advertisements -n metallb-system
```
<img width="1242" height="331" alt="image" src="https://github.com/user-attachments/assets/aadc744c-546a-4654-870e-1c99fa8016c3" />


Change the existing Nginx Service without allocating NodePorts:

```bash
kubectl patch svc nginx-service -n cka-practice \
  -p '{"spec":{"type":"LoadBalancer","allocateLoadBalancerNodePorts":false}}'
kubectl get svc nginx-service -n cka-practice
```
<img width="1115" height="142" alt="image" src="https://github.com/user-attachments/assets/33d0a5cd-49ab-4be6-b919-b881e739a77f" />

**Observed:** `nginx-service` became type `LoadBalancer`, retained ClusterIP `10.97.126.185`, and received external IP `192.168.1.200` on TCP port 80.

### Validate from Windows PowerShell

```powershell
Test-NetConnection 192.168.1.200 -Port 80
curl.exe -I http://192.168.1.200
```
<img width="801" height="502" alt="image" src="https://github.com/user-attachments/assets/d4aeb6be-8545-4b00-bed4-23d5c42e7aeb" />

The host used `vEthernet (External)` with source address `192.168.1.2`. The test reported `TcpTestSucceeded : True` and Nginx returned `HTTP/1.1 200 OK` (nginx/1.30.9). The browser URL is **http://192.168.1.200**.

<img width="1114" height="383" alt="image" src="https://github.com/user-attachments/assets/74b8a567-04ad-4001-b483-9d63c6f2bd28" />


### Why this works

MetalLB Layer 2 mode announces the external Service IP using ARP on the local network. A selected speaker node receives traffic for that virtual IP, and Kubernetes Service routing sends it to an Nginx backend Pod. Flannel provides the cross-node Pod network. No router internet port forwarding was configured, and the external IP is **LAN-accessible**, not a public internet endpoint.

## 10. Troubleshooting and operational notes

| Symptom | Check |
| --- | --- |
| Node `NotReady` | `kubectl describe node <node>`; kubelet logs, CNI and containerd |
| CoreDNS Pending after `kubeadm init` | Confirm CNI installed and node Ready |
| MetalLB speakers not Ready | `kubectl get pods -n metallb-system`; `kubectl get events -n metallb-system --sort-by=.lastTimestamp` |
| Service external IP Pending | IPAddressPool, L2Advertisement, controller logs, address availability |
| External IP assigned but unreachable | DHCP conflicts, ARP, Hyper-V external switch, network isolation, firewalls |
| HTTP fails but TCP connects | Service selector, EndpointSlices, Nginx Pods and container logs |

Useful checks:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get svc nginx-service -n cka-practice
kubectl get endpointslices -n cka-practice -l kubernetes.io/service-name=nginx-service
kubectl get servicel2statuses -n metallb-system
```
<img width="1624" height="963" alt="image" src="https://github.com/user-attachments/assets/ede5a288-e5e4-470a-9fe3-e8177df9849a" />

This is a **single-control-plane** learning cluster. A control-plane outage can interrupt administration; production designs should consider HA control planes, security controls, backups, monitoring, upgrade planning and suitable storage.

## What this lab taught me

- A Kubernetes node needs a CRI-compatible runtime; Docker Engine is not mandatory when containerd is installed.
- `kubeadm init` bootstraps the control plane, but a CNI is still required for Pod networking.
- Worker nodes join using a short-lived bootstrap token and CA discovery hash.
- A ClusterIP is for internal service discovery; MetalLB can provide LAN-facing LoadBalancer IPs on a self-managed cluster.
- `Ready` nodes and running Pods are useful checks, but end-to-end HTTP testing verifies the actual application path.

## Official references

- [Kubernetes: Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Kubernetes: Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Kubernetes: Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes: Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [MetalLB: Installation](https://metallb.io/installation/)
- [MetalLB: Configuration](https://metallb.io/configuration/)

*Published from a verified hands-on homelab session. Adapt version numbers, CIDRs, firewall settings and reserved IP pools to your own environment.*
