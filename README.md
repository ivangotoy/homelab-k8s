> 🏠 **Home:** [git.digtvbg.com/ivangotoy/homelab-k8s](https://git.digtvbg.com/ivangotoy/homelab-k8s)\
> 🔄 **Mirror:** [github.com/ivangotoy/homelab-k8s](https://github.com/ivangotoy/homelab-k8s) (read-only)

# homelab-k8s

_Last updated: 2026-12-11_

4-node bare-metal Kubernetes cluster running on Intel N100 mini-PCs with CachyOS.
Production-grade tooling: Calico CNI, Linkerd service mesh, cert-manager, MetalLB,
NFS storage, Trivy security scanning, rolling node updates via Ansible and kured
for sentinel-driven node reboots.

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

## Architecture

```mermaid
flowchart LR
  clients[LAN clients] --> lb[MetalLB L2 address]
  lb --> gw[Envoy Gateway]
  gw --> apps[Workloads, Linkerd mTLS mesh]
  apps --> pvc[PVCs via csi-driver-nfs]
  pvc --> nfs[(NFS share on OpenWrt router)]
  git[(Git repository)] --> argo[Argo CD]
  argo -->|sync, self-heal| k8s[Kubernetes API]
  vault[(Vault)] --> eso[External Secrets Operator]
  eso -->|Secrets| apps
```

---

## Storage

NFS server hosted on OpenWrt router with a 10TB USB HDD.
Persistent volumes are provisioned dynamically by `csi-driver-nfs`
(CSI-compliant NFS driver, default StorageClass).

---

## Helm Releases

All charts are deployed and kept in sync by Argo CD (see [GitOps](#gitops)).

| Release | Namespace | Chart | Chart version |
|---|---|---|---|
| argocd | argocd | argo-cd | 10.20.4 |
| calico | tigera-operator | tigera-operator (local copy) | 3.33.1-local.1 |
| cert-manager | cert-manager | cert-manager | v1.21.3 |
| csi-driver-nfs | kube-system | csi-driver-nfs | 4.13.6 |
| eg | envoy-gateway-system | gateway-helm | v1.10.0 |
| eg-crds | envoy-gateway-system | gateway-crds-helm | v1.10.0 |
| external-secrets | external-secrets | external-secrets | 2.15.0 |
| kubescape | kubescape | kubescape-operator | 1.42.0 |
| kubewall | kubewall-system | kubewall | 0.0.23 |
| kured | kured | kured | 6.1.0 |
| linkerd-control-plane | linkerd | linkerd-control-plane | 2026.12.1 (edge-26.12.1) |
| linkerd-crds | linkerd | linkerd-crds | 2026.12.1 (edge-26.12.1) |
| metallb | metallb-system | metallb | 0.16.2 |
| metrics-server | kube-system | metrics-server | 3.14.0 |
| trivy-operator | trivy-system | trivy-operator | 0.38.1 |
| vault | vault | vault | 0.35.0 |

---

## GitOps

Argo CD manages the platform with the app-of-apps pattern: one root Application
points at the private `local-infra` Git repository, which holds the child Applications: one Helm
chart per component, a separate CRD chart where upstream ships one, and plain-manifest apps for
component config, network and admission policies and kubernetes-mcp-server.

- Automated sync with self-heal: drift in the cluster is reverted to Git
- Pruning is off: removing a manifest from Git never deletes a live resource on its own
- Secrets never live in Git: External Secrets Operator pulls them from Vault

---

## Key Components

### Networking
- **CNI:** Calico v3.33.1 (via Tigera operator) — BGP-capable, NetworkPolicy enforcement
- **Service mesh:** Linkerd edge-26.12.1 — mTLS, traffic policy
- **Load balancer:** MetalLB v0.16.2 — bare-metal LB in L2 mode
- **Ingress:** Envoy Gateway v1.10.0 (Gateway API)

### Storage
- **CSI NFS driver** — dynamic PVC provisioning from OpenWrt/NFS (default StorageClass)

### Security
- **cert-manager** v1.21.3 — automated TLS certificate lifecycle
- **Trivy operator** — continuous vulnerability scanning of workloads
- **Kubescape** — configuration and vulnerability scanning against security frameworks
- **Vault** — secret store, 3 replicas with integrated Raft storage
- **External Secrets Operator** — syncs Vault secrets into Kubernetes Secrets
- **Calico network policies** and **admission policies** for Kubernetes CVE mitigations

### Operations
- **kured** — watches the `/var/lib/kured/reboot-required` sentinel, drains and reboots nodes
  one at a time when the sentinel appears on a node
- **metrics-server** — resource metrics for HPA and `kubectl top`
- **kubewall** — lightweight Kubernetes dashboard
- **kubernetes-mcp-server** — Model Context Protocol server that gives AI agents
  access to the cluster API

---

## Automated Node Reboots

kured runs as a DaemonSet on all nodes. When a node requires a reboot,
a sentinel file is created at
`/var/lib/kured/reboot-required`. kured detects this, cordons and drains the node,
reboots it, and waits for it to rejoin before moving to the next node.

The update playbook does not create this sentinel: it drains, upgrades and
reboots the nodes itself, one at a time (see [Node Management](#node-management)).
kured acts only on a sentinel placed on a node outside that playbook.

---

## Node Management

Nodes are managed via Ansible — see
[ansible-playbooks](https://git.digtvbg.com/ivangotoy/ansible-playbooks):

- [`kubernetes-nodes-update-v2.yml`](https://git.digtvbg.com/ivangotoy/ansible-playbooks/src/branch/main/playbooks/kubernetes-nodes-update-v2.yml) — rolling package upgrades via `paru`, one node at a time: drain, upgrade, reboot when needed, uncordon
- [`cluster-perf-tuning.yml`](https://git.digtvbg.com/ivangotoy/ansible-playbooks/src/branch/main/playbooks/cluster-perf-tuning.yml) — performance tuning: CPU governor, THP, network buffers, containerd config
- [`refresh-mirrors.yml`](https://git.digtvbg.com/ivangotoy/ansible-playbooks/src/branch/main/playbooks/refresh-mirrors.yml) — mirror refresh via `cachyos-rate-mirrors`, then mirrors ranked by measured download speed
