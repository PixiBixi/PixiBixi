<div align="center">

# Hi, I'm Jeremy 👋 <sub>aka **PixiBixi**</sub>

### Senior Site Reliability / Platform Engineer

*GitOps everywhere, Kubernetes at scale, and a stubborn refusal to click buttons twice.*

<a href="https://jdelgado.fr"><img src="https://img.shields.io/badge/Portfolio-jdelgado.fr-0b0f19?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Portfolio"></a>
<a href="https://wiki.jdelgado.fr"><img src="https://img.shields.io/badge/Wiki-wiki.jdelgado.fr-2f6fed?style=for-the-badge&logo=materialformkdocs&logoColor=white" alt="Wiki"></a>
<a href="https://www.linkedin.com/in/je-delgado/"><img src="https://img.shields.io/badge/LinkedIn-Jeremy%20Delgado-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://twitter.com/Pixel__Art"><img src="https://img.shields.io/badge/Twitter-@PixiBixi-1d9bf0?style=for-the-badge&logo=x&logoColor=white" alt="Twitter"></a>

</div>

---

## 🧭 About

I keep large, boring, extremely reliable systems boring. Day to day that means Kubernetes fleets,
Terraform/Terragrunt modules, Prometheus/Thanos, and enough Go and Bash to remove the toil
before it becomes a runbook.

```yaml
role:      Senior SRE / Platform Engineer @ Equativ
based_in:  France 🇫🇷
focus:     [ kubernetes, gitops, observability, finops, automation ]
scale:     { servers: ~4500, clusters: ~30, qps: 2.5M, regions: 5 }
currently: writing kubectl plugins and Prometheus exporters in Go
fuel:      coffee, travel, and cooking way too much food
```

---

## 📊 Production, by the numbers

| | |
|---|---|
| 🖥️ **~4 500 servers** | OVH, LeaseWeb, AWS, managed as code |
| ☸️ **~30 Kubernetes clusters** | on-prem (Rancher, RKE2) + GKE / EKS |
| ⚡ **2.5M QPS** | worldwide adserving traffic, low latency |
| 🌍 **5 regions** | EU, NA, APAC |
| 📈 **Thanos** | long-term metrics across every cluster |

---

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### ☸️ [kubectl-klens](https://github.com/PixiBixi/kubectl-klens)
Read-only cluster inspection as a kubectl plugin. One dispatcher, ~25 shortcuts,
shipped through my own [krew index](https://github.com/PixiBixi/krew-index).

`Go` ![stars](https://img.shields.io/github/stars/PixiBixi/kubectl-klens?style=flat&label=%E2%98%85&color=2f6fed)

</td>
<td width="50%" valign="top">

### 🏗️ [kubearch](https://github.com/PixiBixi/kubearch)
Prometheus exporter reporting the CPU architectures every running image supports.
Reads OCI manifests only, never pulls a layer. Built for arm64 migrations.

`Go` ![stars](https://img.shields.io/github/stars/PixiBixi/kubearch?style=flat&label=%E2%98%85&color=2f6fed)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌐 [gopen](https://github.com/PixiBixi/gopen)
Open the current git repo in the browser at the right branch, file and line.
GitHub, GitLab, Bitbucket, Azure DevOps, Gitea. Zero dependencies.

`Go` ![stars](https://img.shields.io/github/stars/PixiBixi/gopen?style=flat&label=%E2%98%85&color=2f6fed)

</td>
<td width="50%" valign="top">

### 📚 [wiki.jdelgado.fr](https://wiki.jdelgado.fr)
My public knowledge base: Kubernetes, Terraform, observability, incident notes.
MkDocs Material, deployed on every push.

`Markdown` ![stars](https://img.shields.io/github/stars/PixiBixi/pixibixi.github.io?style=flat&label=%E2%98%85&color=2f6fed)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🃏 [uno-multiplayer](https://github.com/PixiBixi/uno-multiplayer)
Server-authoritative online UNO for 2 to 4 players. Cheating is structurally
impossible: opponents' cards never cross the wire. [Play it](https://uno.jdelgado.fr).

`TypeScript` ![stars](https://img.shields.io/github/stars/PixiBixi/uno-multiplayer?style=flat&label=%E2%98%85&color=2f6fed)

</td>
<td width="50%" valign="top">

### 📰 [freshrss-summary](https://github.com/PixiBixi/freshrss-summary)
Scores and ranks unread FreshRSS articles by topic relevance (SRE, K8s, Terraform).
FastAPI + SQLite, packaged with Helm.

`Python` ![stars](https://img.shields.io/github/stars/PixiBixi/freshrss-summary?style=flat&label=%E2%98%85&color=2f6fed)

</td>
</tr>
</table>

<details>
<summary><b>🧰 More things I maintain</b></summary>

<br>

| Project | What it does | Lang |
|---|---|---|
| [dotfiles](https://github.com/PixiBixi/dotfiles) | Full macOS setup, automated from scratch | Shell |
| [prometheus-rules](https://github.com/PixiBixi/prometheus-rules) | Alerting rules for common exporters | YAML |
| [nginx-ensite](https://github.com/PixiBixi/nginx-ensite) | `a2ensite` / `a2dissite` equivalents for nginx | Shell |
| [krew-index](https://github.com/PixiBixi/krew-index) | My custom krew index for kubectl plugins | - |
| [homebrew-tap](https://github.com/PixiBixi/homebrew-tap) | Homebrew tap for my CLI tools | Ruby |
| [tcp_rtt_exporter](https://github.com/PixiBixi/tcp_rtt_exporter) | TCP round-trip time as Prometheus metrics | Python |
| [dockerfiles](https://github.com/PixiBixi/dockerfiles) | Container images I actually run | Dockerfile |

</details>

---

## 🛠️ Toolbox

**Cloud & Infra**

![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![OVH](https://img.shields.io/badge/OVHcloud-123F6D?style=flat-square&logo=ovh&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Terragrunt](https://img.shields.io/badge/Terragrunt-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)

**Kubernetes & GitOps**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Rancher](https://img.shields.io/badge/Rancher-0075A8?style=flat-square&logo=rancher&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Thanos](https://img.shields.io/badge/Thanos-6D4AFF?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=grafana&logoColor=white)
![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=flat-square&logo=prometheus&logoColor=white)

**Code & Data**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-106DA9?style=flat-square&logo=haproxy&logoColor=white)
![Varnish](https://img.shields.io/badge/Varnish-CE302B?style=flat-square&logo=varnish&logoColor=white)

---

## 💼 Experience

**Site Reliability Engineer** · Equativ · *Oct 2022 → present*

- Run ~4 500 servers across OVH, LeaseWeb and AWS in 5 regions, entirely through GitOps
- Operate ~30 on-prem Kubernetes clusters (Rancher, RKE2, ArgoCD) plus GKE and EKS
- Keep 2.5M QPS of adserving traffic fast and available, with Prometheus/Thanos and Grafana OnCall
- Own GCP infrastructure as code: GKE, CloudSQL, GCS, Cloud DNS, via Terraform and Terragrunt
- Built secret management on HashiCorp Vault for credentials and sensitive config

**FinOps & Azure**

- Cloud spend analysis and rightsizing, budgets enforced with engineering and finance
- Provisioning and cost tracking automated with Terraform and Ansible

---

<div align="center">

## 📈 GitHub

![Followers](https://img.shields.io/github/followers/PixiBixi?style=for-the-badge&logo=github&logoColor=white&label=Followers&color=0b0f19)
![Stars](https://img.shields.io/github/stars/PixiBixi?affiliations=OWNER&style=for-the-badge&logo=github&logoColor=white&label=Total%20stars&color=2f6fed)
![Go](https://img.shields.io/badge/Mostly-Go%20%C2%B7%20Python%20%C2%B7%20Shell-00ADD8?style=for-the-badge&logo=go&logoColor=white)

</div>

---

## ✈️ Off duty

🌏 **Travel** for the places I have not broken yet · 🍳 **Cooking**, with the recipes published at
[cuisine.jdelgado.fr](https://cuisine.jdelgado.fr/) · 🎮 building silly multiplayer games on weekends

<div align="center">
<br>
<i>Reproducible, observable, and cheap. Pick three.</i>
</div>
