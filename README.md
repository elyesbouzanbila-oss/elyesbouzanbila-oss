<div align="center">

<img src="./assets/avatar-pixel.svg" width="140" alt="chief pixel art avatar" />

<br/>

<img alt="chief — DevOps, Cloud Infrastructure &amp; Systems" src="./assets/hero-dark.svg?v=2" width="100%" />

<br/>

<a href="https://github.com/elyesbouzanbila-oss/Homelab">
  <img src="https://img.shields.io/badge/Homelab-k3s%20%C2%B7%205%20Tiers-b07c30?style=for-the-badge&labelColor=0f172a&logo=kubernetes&logoColor=dea84e" alt="Homelab" />
</a>
&nbsp;
<a href="https://github.com/elyesbouzanbila-oss/C3-Dashboard">
  <img src="https://img.shields.io/badge/Pharos-Calico%20CNI-1e2942?style=for-the-badge&labelColor=0f172a&logo=linux&logoColor=dea84e" alt="Pharos" />
</a>
&nbsp;
<a href="mailto:elyesbouzanbila@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-b07c30?style=for-the-badge&labelColor=0f172a&logo=gmail&logoColor=f0c46e" alt="Email" />
</a>
&nbsp;
<a href="https://github.com/elyesbouzanbila-oss?tab=repositories">
  <img src="https://img.shields.io/badge/Repos-6%20Project-1e2942?style=for-the-badge&labelColor=0f172a&logo=github&logoColor=dea84e" alt="Repositories" />
</a>

</div>

<br/>

> I build and run infrastructure end to end — KVM hosts, Kubernetes clusters, GitOps pipelines, secrets management, and service meshes — then document where the lab setup falls short of production, and why.

---

### `01` &nbsp;Featured — [Homelab](https://github.com/elyesbouzanbila-oss/Homelab)

A five-tier Kubernetes cluster built from a bare **Debian 13** host in three weeks (`2026-12-02 → 2026-12-10`). Everything above the hypervisor is reconciled from Git.

<img alt="Homelab 5-tier Kubernetes architecture diagram" src="./assets/architecture-dark.svg?v=2" width="100%" />

<details>
<summary><b>Inspect tier-by-tier build log &amp; known production gaps</b></summary>
<br/>

| Tier | Stack &amp; Implementation | Notes |
|---|---|---|
| **0 · Host** | Debian 13 (16 GB RAM), KVM/libvirt, `br0` bridge, cloud-init VMs on static LAN IPs | Snapshots and autostart configured; originally 3 VMs, expanded to 4 in Tier 4 |
| **1 · GitOps** | k3s `v1.37.3` + ArgoCD syncing `master` (`selfHeal` &amp; `prune`), Kustomize `base/` + `overlays/{dev,prod}` | FastAPI sample app (`web`/`api`) built by GitHub Actions → `ghcr.io` |
| **2 · Secrets** | HashiCorp Vault `2.2.2` on the host (TLS, file storage) + External Secrets Operator | Separate `dev`/`prod` roles; one `vault kv put` reaches pods in ~1 min |
| **3 · Service Mesh** | Linkerd `edge-26.12.1` (mTLS, Viz) + Flagger `1.45.0` canary via `linkerd-smi` adaptor | Automated rollback on failed canary checks |
| **4 · Self-hosted AI** | GTX 1660 (6 GB VRAM) VFIO-passed to `vm-gpu` (`.104`), NVIDIA device plugin, Ollama + Open WebUI | Exposed at `ai.local`, WebUI secret sourced from Vault/ESO, Linkerd injected |

**Documented lab shortcuts:** single-node Vault with file storage and manual unseal · self-signed cert pinned to host IP · no automatic pod restart on secret rotation · single GPU cannot run dual Ollama pods for canary deploys. Every build log in `Docs/` keeps the mistakes in on purpose.

</details>

---

### `02` &nbsp;Selected Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/elyesbouzanbila-oss/C3-Dashboard"><b>Pharos (C3-Dashboard)</b></a> &nbsp;
      <a href="https://github.com/elyesbouzanbila-oss/C3-Dashboard/actions/workflows/ci.yml">
        <img src="https://github.com/elyesbouzanbila-oss/C3-Dashboard/actions/workflows/ci.yml/badge.svg?branch=main" alt="Pharos CI" align="absmiddle" />
      </a>
      <br/><br/>
      <i>Your Calico cluster, finally answering questions.</i> Kubernetes CNI diagnostics dashboard covering policy coverage, IPAM, BGP sessions, topology, live Falco threats, RBAC audits, pod connectivity tests, and an AI assistant that reads live cluster state.
      <br/><br/>
      <code>TypeScript</code> <code>React</code> <code>FastAPI</code> <code>Calico</code> <code>Falco</code> <code>k8s</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/elyesbouzanbila-oss/netscan"><b>netscan</b></a>
      <br/><br/>
      Dependency-free local IPv4 inventory scanner for Windows. Pairs a concurrent ICMP ping sweep with ARP cache inspection so it catches hosts that drop ping, with CSV/JSON export, a <code>tkinter</code> GUI, and a watch mode that diffs inventory over time.
      <br/><br/>
      <code>Python</code> <code>ICMP</code> <code>ARP</code> <code>Networking</code> <code>Windows</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/elyesbouzanbila-oss/AI-assistant"><b>Alfred (AI-assistant)</b></a>
      <br/><br/>
      Floating island AI assistant for Windows that actually operates your PC — opens/closes apps, focuses windows, types, clicks, reads the screen, and manages files. ~15 MB native installer with no Node process at runtime.
      <br/><br/>
      <code>Rust</code> <code>Tauri 2</code> <code>React</code> <code>TypeScript</code> <code>Windows</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/elyesbouzanbila-oss/media-Converter"><b>docconvert (media-Converter)</b></a> &nbsp;★ 1
      <br/><br/>
      Document and media file converter built in Rust for Windows (<code>0.1.0-alpha.6</code>, dual-licensed <code>MIT OR Apache-2.0</code>), with companion Python and PowerShell tooling.
      <br/><br/>
      <code>Rust</code> <code>Python</code> <code>PowerShell</code> <code>CLI</code>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/elyesbouzanbila-oss/Fast-Track"><b>FastTrack</b></a> — Local navigation and multimodal routing app for Tunisia. Computes car, walking, bus, metro, and train routes with road snapping, nearby transit stops, and a fullscreen interactive map.
      <br/>
      <code>JavaScript</code> <code>PLpgSQL</code> <code>CSS</code> <code>HTML</code> <code>Routing</code>
    </td>
  </tr>
</table>

---

### `03` &nbsp;Stack &amp; Tooling

<div align="center">

<img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,git,githubactions,rust,python,ts,react,fastapi,bash,postgres&amp;theme=dark&amp;perline=12" alt="Core stack icons" />

</div>

<br/>

| Domain | Tools |
|---|---|
| **Virtualization &amp; hosts** | Debian 13 · KVM / libvirt · cloud-init · VFIO GPU passthrough · Bash |
| **Containers &amp; orchestration** | k3s · Docker · Helm · Kustomize · Traefik |
| **GitOps &amp; CI/CD** | ArgoCD · GitHub Actions · GHCR |
| **Security &amp; secrets** | HashiCorp Vault · External Secrets Operator · Linkerd mTLS · Flagger · Falco · RBAC |
| **Networking &amp; observability** | Calico CNI (BGP, IPAM, NetworkPolicy) · Prometheus · Grafana |
| **Application engineering** | Rust (Tauri 2) · Python (FastAPI) · TypeScript (React) · PostgreSQL / PLpgSQL |

---

### `04` &nbsp;Codebase &amp; Activity

<img alt="Language breakdown across project repositories" src="./assets/languages-dark.svg?v=3" width="100%" />

<br/>

<div align="center">

<img alt="GitHub contribution streak" src="https://github-readme-streak-stats.herokuapp.com/?user=elyesbouzanbila-oss&hide_border=true&background=0F172A&stroke=2A3A5C&ring=DEA84E&fire=DEA84E&currStreakNum=F4F7FB&sideNums=E6EDF3&currStreakLabel=DEA84E&sideLabels=9AA8C2&dates=75849F" />

<br/>

<!-- Generated daily by .github/workflows/snake.yml into the `output` branch -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elyesbouzanbila-oss/elyesbouzanbila-oss/output/github-contribution-grid-snake-dark.svg?v=2" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/elyesbouzanbila-oss/elyesbouzanbila-oss/output/github-contribution-grid-snake.svg?v=2" />
  <img alt="Contribution graph snake animation" src="https://raw.githubusercontent.com/elyesbouzanbila-oss/elyesbouzanbila-oss/output/github-contribution-grid-snake-dark.svg?v=2" width="100%" />
</picture>

</div>

---

<div align="center">
  <sub>
    Built by <b>chief</b> · <a href="mailto:elyesbouzanbila@gmail.com">elyesbouzanbila@gmail.com</a> · <a href="https://github.com/elyesbouzanbila-oss">github.com/elyesbouzanbila-oss</a>
  </sub>
</div>
