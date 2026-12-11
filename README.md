> 🏠 **Home:** [git.digtvbg.com/ivangotoy/homelab-k8s](https://git.digtvbg.com/ivangotoy/homelab-k8s)\
> 🔄 **Mirror:** [github.com/ivangotoy/homelab-k8s](https://github.com/ivangotoy/homelab-k8s) (read-only)

# homelab-k8s

4-node bare-metal Kubernetes cluster running on Intel N100 mini-PCs with CachyOS.
Production-grade tooling: Calico CNI, Linkerd service mesh, cert-manager, MetalLB,
NFS storage, Trivy security scanning, and automated node reboots via kured.

---

## Cluster

| Node | Role | CPU | RAM | Storage |
|---|---|---|---|---|
| kube-controller | Control plane | Intel N100 | 16GB | 236GB NVMe (btrfs) |
| node-01 | Worker | Intel N100 | 16GB | 236GB NVMe (btrfs) |
| node-02 | Worker | Intel N100 | 16GB | 236GB NVMe (btrfs) |
| node-03 | Worker | Intel N100 | 16GB | 236GB NVMe (btrfs) |

- **OS:** CachyOS (Arch-based)
- **Kernel:** CachyOS server kernel (LTO)
- **Kubernetes:** 1.37.x
- **Container runtime:** containerd 2.4.x

---

## Storage

NFS server hosted on OpenWrt router with a 10TB USB HDD.
Persistent volumes are provisioned dynamically by `csi-driver-nfs`
(CSI-compliant NFS driver, default StorageClass).

---

## Helm Releases

| Release | Namespace | Chart | Chart version |
|---|---|---|---|
| calico | tigera-operator | tigera-operator | v3.33.1 |
| cert-manager | cert-manager | cert-manager | v1.21.3 |
| csi-driver-nfs | kube-system | csi-driver-nfs | 4.13.6 |
| envoy-gateway | envoy-gateway-system | gateway-helm | v1.10.0 |
| kubewall | kubewall-system | kubewall | 0.0.23 |
| kured | kured | kured | 6.1.0 |
| linkerd-control-plane | linkerd | linkerd-control-plane | 2026.12.1 (edge-26.12.1) |
| metallb | metallb-system | metallb | 0.16.2 |
| metrics-server | kube-system | metrics-server | 3.14.0 |
| trivy-operator | trivy-system | trivy-operator | 0.38.1 |

---

## Key Components

### Networking
- **CNI:** Calico v3.33.1 (via Tigera operator) — BGP-capable, NetworkPolicy enforcement
- **Service mesh:** Linkerd edge-26.12.1 — mTLS, traffic policy
- **Load balancer:** MetalLB v0.16.2 — bare-metal LB via L2/BGP
- **Ingress:** Envoy Gateway v1.10.0 (Gateway API)

### Storage
- **CSI NFS driver** — dynamic PVC provisioning from OpenWrt/NFS (default StorageClass)

### Security
- **cert-manager** v1.21.3 — automated TLS certificate lifecycle
- **Trivy operator** — continuous vulnerability scanning of workloads

### Operations
- **kured** — watches `/var/run/reboot-required` sentinel, drains and reboots nodes
  one at a time automatically after kernel/package updates
- **metrics-server** — resource metrics for HPA and `kubectl top`
- **kubewall** — lightweight Kubernetes dashboard

---

## Automated Node Reboots

kured runs as a DaemonSet on all nodes. When a node requires a reboot
(kernel update, package update), a sentinel file is created at
`/var/run/reboot-required`. kured detects this, cordons and drains the node,
reboots it, and waits for it to rejoin before moving to the next node.

Sentinel creation is handled by custom pacman hooks + needrestart integration
on CachyOS nodes.

---

## Node Management

Nodes are managed via Ansible — see
[ansible-playbooks](https://git.digtvbg.com/ivangotoy/ansible-playbooks):

- [`kubernetes-nodes-update-v2.yml`](https://git.digtvbg.com/ivangotoy/ansible-playbooks/src/branch/main/playbooks/kubernetes-nodes-update-v2.yml) — rolling package upgrades via `paru`, one node at a time: drain, upgrade, reboot when needed, uncordon
- [`cluster-perf-tuning.yml`](https://git.digtvbg.com/ivangotoy/ansible-playbooks/src/branch/main/playbooks/cluster-perf-tuning.yml) — performance tuning: CPU governor, THP, network buffers, containerd config
- [`refresh-mirrors.yml`](https://git.digtvbg.com/ivangotoy/ansible-playbooks/src/branch/main/playbooks/refresh-mirrors.yml) — mirror refresh via `cachyos-rate-mirrors`, then mirrors ranked by measured download speed
