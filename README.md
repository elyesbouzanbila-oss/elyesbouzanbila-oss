<div align="center">

<!-- Typing / animated headline -->
<a href="https://github.com/elyesbouzanbila-oss">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=2200&pause=600&color=2DD4BF&center=true&vCenter=true&width=760&lines=Hi%2C+I%27m+chief+%F0%9F%91%8B;DevOps+%26+Cloud+Infrastructure;Kubernetes+%C2%B7+GitOps+%C2%B7+Linux;Building+clusters+that+run+themselves" alt="Typing SVG" />
</a>

<br/>

<a href="https://github.com/elyesbouzanbila-oss/Homelab">
  <img src="https://img.shields.io/badge/Featured-Homelab%20Cluster-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Featured: Homelab" />
</a>
<a href="mailto:elyesbouzanbila@gmail.com">
  <img src="https://img.shields.io/badge/Contact-Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>

<!-- Wave banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0D1117,14B8A6&section=header&reversal=false&fontSize=0&fontColor=fff" width="100%" alt="wave" />

### Computer Engineering student · Higher Institute of Computer Science

I build and run infrastructure: virtual machines, Kubernetes clusters,
GitOps pipelines, and secrets management — then I document where
the lab setup falls short of production, and why.

</div>

---

## 🏠 Featured project — Homelab

<div align="center">

[**elyesbouzanbila-oss/Homelab**](https://github.com/elyesbouzanbila-oss/Homelab) — a real Kubernetes cluster built in five tiers on a single machine, in three weeks.

</div>

A Debian 13 host runs KVM virtual machines. On top of that sits a 4-node
k3s cluster. Everything after the host is managed from Git.

| Tier | What I built |
|---|---|
| **0 — Host** | Debian 13, KVM/libvirt, `br0` bridge, 4 cloud-init VMs on real LAN IPs, snapshots and autostart |
| **1 — GitOps** | 4-node k3s cluster + ArgoCD with self-heal. Change replicas in Git, ArgoCD applies it. Images built by GitHub Actions to `ghcr.io` |
| **2 — Secrets** | HashiCorp Vault on the host + External Secrets Operator in the cluster. Secrets live in Vault, not in Git. One `vault kv put` reaches the cluster in about a minute |
| **3 — Service mesh** | Linkerd mTLS (encrypted, authenticated pod-to-pod traffic) + Flagger canary with automatic rollback via the `linkerd-sm` adapter |
| **4 — Self-hosted AI** | GTX 1660 passed through to a GPU VM (VFIO). NVIDIA device plugin, Ollama and Open WebUI, scheduled by Kubernetes |

Each tier has a build log in `Docs/` — including the mistakes, left in on
purpose. Production gaps (manual Vault unseal, self-signed cert, single
GPU with no sharing) are listed in the open, not hidden.

`Configs/` holds the per-VM cloud-init. `Stacks/`, `argocd/` and `Demos/`
hold the Kubernetes, Helm and Kustomize manifests.

---

## 🛠 What I work with

<div align="center">

<img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,git,github,bash,python,vscode,terraform,ansible&theme=dark&perline=10" alt="Core tools" />

<br/><br/>

<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argocd&logoColor=white" alt="Argo CD" />
<img src="https://img.shields.io/badge/Vault-FFEC6E?style=for-the-badge&logo=hashicorpvault&logoColor=black" alt="HashiCorp Vault" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />

</div>

| Area | Tools |
|---|---|
| **Virtualization & hosts** | Debian Linux · KVM/libvirt · cloud-init · Bash automation |
| **Containers & orchestration** | Docker · Kubernetes (k3s) · Helm · Kustomize |
| **GitOps & CI/CD** | ArgoCD · GitHub Actions · GHCR container registry |
| **Secrets & security** | HashiCorp Vault · External Secrets Operator · Linkerd mTLS · Falco · RBAC |
| **Networking & observability** | Calico CNI (BGP, IPAM, NetworkPolicy) · Prometheus · Grafana |
| **Scripting** | Bash · Python |

---

## 🚀 Infrastructure projects

### 🏠 [Homelab](https://github.com/elyesbouzanbila-oss/Homelab) — Kubernetes homelab, five tiers
k3s cluster on KVM VMs, deployed by ArgoCD from Git. Vault + External
Secrets Operator for secrets, Linkerd mTLS with Flagger canary
rollbacks, and Ollama on a GPU-passthrough node. Full build logs,
including failures, in `Docs/`.

### ☸️ [C3-Dashboard](https://github.com/elyesbouzanbila-oss/C3-Dashboard) — Calico CNI diagnostics for Kubernetes
A purpose-built dashboard for Calico: policy coverage, IPAM, BGP
sessions, topology, live Falco threat stream, RBAC audit, and pod
connectivity tests. React + FastAPI, runs with Docker Compose or
deploys into a cluster with `kubectl apply -k k8s/`.

### 🌐 [netscan](https://github.com/elyesbouzanbila-oss/netscan) — Local network inventory scanner
Dependency-free IPv4 scanner for Windows. ICMP ping sweep + ARP cache,
so it finds hosts that block ping. CSV/JSON export, a `tkinter` GUI,
and a watch mode that diffs the inventory over time.

---

## 📊 GitHub stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=elyesbouzanbila-oss&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=elyesbouzanbila-oss&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=elyesbouzanbila-oss&theme=tokyonight&hide_border=true" alt="GitHub streak" />

<br/><br/>

<!-- Contribution snake — generated by GitHub Action in .github/workflows/snake.yml -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elyesbouzanbila-oss/elyesbouzanbila-oss/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/elyesbouzanbila-oss/elyesbouzanbila-oss/output/github-contribution-grid-snake.svg" />
  <img alt="Snake eating my contributions" src="https://raw.githubusercontent.com/elyesbouzanbila-oss/elyesbouzanbila-oss/output/github-contribution-grid-snake.svg" />
</picture>

</div>

---

## 🧪 Also build

Smaller application projects, mostly in Rust:

- [**AI-assistant**](https://github.com/elyesbouzanbila-oss/AI-assistant) — AI assistant in Rust
- [**media-Converter**](https://github.com/elyesbouzanbila-oss/media-Converter) — media file converter in Rust ★
- [**Fast-Track**](https://github.com/elyesbouzanbila-oss/Fast-Track) — web project in JavaScript

---

## 📫 Contact

<div align="center">

<a href="mailto:elyesbouzanbila@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-elyesbouzanbila@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
</a>
<a href="https://github.com/elyesbouzanbila-oss">
  <img src="https://img.shields.io/badge/GitHub-elyesbouzanbila--oss-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

<br/><br/>

<img src="https://visitcount.itsvg.in/api?id=elyesbouzanbila-oss&icon=0&color=14b8a6" alt="Profile views" />

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0D1117,14B8A6&section=footer&fontSize=0&fontColor=fff" width="100%" alt="" />
