<div align="center">

<img src="./assets/hero-pixel.svg" width="100%" alt="chief — DevOps, Cloud Infrastructure &amp; Systems" />

</div>

## homelab

Five-tier Kubernetes cluster built from a bare **Debian 13** host in three weeks (`2026-12-02 → 2026-12-10`). Everything above the hypervisor is reconciled from Git.

<img src="./assets/architecture-pixel.svg" width="100%" alt="Homelab 5-tier Kubernetes architecture" />

<details>
<summary>tier build log and known gaps</summary>

| tier | stack | note |
|---|---|---|
| **0 · host** | Debian 13 · KVM/libvirt · br0 · cloud-init | 16 GB RAM, static LAN IPs; 4 VMs by Tier 4 |
| **1 · gitops** | k3s 1.37.3 · ArgoCD (`selfHeal`, `prune`) · Kustomize | FastAPI demo built by GitHub Actions → ghcr.io |
| **2 · secrets** | Vault 2.2.2 on host · External Secrets Operator | dev/prod roles; `vault kv put` reaches pods in ~1 min |
| **3 · mesh** | Linkerd edge-26.12.1 · Flagger 1.45.0 | mTLS, Viz, canary with auto rollback |
| **4 · ai** | GTX 1660 VFIO → vm-gpu · Ollama · Open WebUI | `ai.local`; secret from Vault/ESO |

**Known gaps:** single-node Vault with file storage and manual unseal · self-signed cert pinned to host IP · no automatic pod restart on secret rotation · one GPU cannot run dual Ollama pods for canary deploys. Build logs keep the mistakes in on purpose.

</details>

## projects

| repo | what it does | stack |
|---|---|---|
| **[Pharos](https://github.com/elyesbouzanbila-oss/C3-Dashboard)** | Calico CNI diagnostics: policy coverage, IPAM, BGP, topology, live Falco threats, RBAC audits, AI assistant | TypeScript · React · FastAPI |
| **[netscan](https://github.com/elyesbouzanbila-oss/netscan)** | IPv4 inventory scanner for Windows: ICMP sweep, ARP cache, CSV/JSON, tkinter GUI, watch mode | Python |
| **[Alfred](https://github.com/elyesbouzanbila-oss/AI-assistant)** | Floating-island AI assistant for Windows: opens apps, types, clicks, reads the screen, manages files | Rust · Tauri 2 · React |
| **[docconvert](https://github.com/elyesbouzanbila-oss/media-Converter)** | Document and media file converter for Windows (`0.1.0-alpha.6`, MIT OR Apache-2.0) | Rust · Python · PowerShell |
| **[FastTrack](https://github.com/elyesbouzanbila-oss/Fast-Track)** | Navigation and multimodal routing for Tunisia: car, walk, bus, metro, train, fullscreen map | JavaScript · PLpgSQL |

## stack

<img src="./assets/stack-pixel.svg" width="100%" alt="Stack: k3s, Docker, Helm, Kustomize, Traefik, ArgoCD, GitHub Actions, GHCR, Vault, External Secrets Operator, Linkerd mTLS, Flagger, Falco, Calico, RBAC, Rust, Tauri 2, Python, FastAPI, TypeScript, React, PostgreSQL, Bash" />

## activity

<div align="center">

<img alt="Contribution graph snake animation" src="https://raw.githubusercontent.com/elyesbouzanbila-oss/elyesbouzanbila-oss/output/github-contribution-grid-snake-dark.svg?v=2" width="100%" />

</div>

---

<div align="center">
  <sub>
    chief · <a href="mailto:elyesbouzanbila@gmail.com">elyesbouzanbila@gmail.com</a> · <a href="https://github.com/elyesbouzanbila-oss?tab=repositories">6 project repos</a>
  </sub>
</div>
