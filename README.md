<div align="center">

# Eduardo Albuquerque Maia

**Linux Infrastructure · DevOps · Systems & Automation (Python / Docker)**

Juiz de Fora, MG — Brazil · Fluent English

[![Português](https://img.shields.io/badge/Idioma-Português_(BR)-009739?style=for-the-badge)](./README.pt-br.md)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eduardo-albuquerque-maia)

</div>

---

```yaml
# eduardo@cybersyn:~$ cat profile.yml
role: "IT Support & Infrastructure Technician → Linux Infrastructure / DevOps"
experience: "5+ years in root-cause troubleshooting, ERP systems, databases, and networks"
focus:
  - "Linux server administration, containerization (Docker Compose), and CI/CD"
  - "Process automation, internal tooling, and ETL pipelines in Python"
  - "Network security, private VPNs, DNS/reverse proxy, and Kubernetes labs"
currently_learning: "Kubernetes (LINUXtips) & Cloud Engineering (AWS)"
```

---

## Core Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Linux & Infrastructure** | ![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Pop!_OS](https://img.shields.io/badge/Pop!__OS-48B9C7?style=flat-square&logo=popos&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox_KVM-E57000?style=flat-square&logo=proxmox&logoColor=white) ![AWS](https://img.shields.io/badge/AWS_EC2_S3_Lambda-232F3E?style=flat-square&logo=amazonaws&logoColor=white) |
| **Containers & CI/CD** | ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git_SSH_Deploy_Keys-F05032?style=flat-square&logo=git&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes_(Learning)-326CE5?style=flat-square&logo=kubernetes&logoColor=white) |
| **Networking & Security** | ![WireGuard](https://img.shields.io/badge/WireGuard_/_NetBird-88171A?style=flat-square&logo=wireguard&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx_Proxy_Manager-009639?style=flat-square&logo=nginx&logoColor=white) ![AdGuard](https://img.shields.io/badge/AdGuard_Home-68BC71?style=flat-square&logo=adguard&logoColor=white) ![OpenWrt](https://img.shields.io/badge/OpenWrt-00B5E2?style=flat-square&logo=openwrt&logoColor=white) |
| **Automation & Data** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |

---

## Featured Architecture & Projects

> Most of my infrastructure and production automation repositories are **private** for security and operational reasons. Below are the main architectures I design, deploy, and maintain.

### 1. Cybersyn — Bare-Metal Linux Homelab `Private Repo`
24/7 Ubuntu Server running **17+ containerized services** under tight hardware constraints (8 GB RAM + NVIDIA GeForce 940MX GPU).
- **Networking & Access:** Private mesh VPN (`NetBird` / WireGuard), reverse proxy with TLS (`Nginx Proxy Manager`), internal `.lab` DNS and filtering (`AdGuard Home`), and custom dashboard (`Homer`).
- **Security & IaC Hygiene:** Whitelist `.gitignore` policy (zero `.env` or databases committed), least-privilege SSH Deploy Keys per repository (no global OAuth tokens on host), isolated sandbox environment (`~/sandbox/`) for testing, and selective bind mounts for AI containers.
- **Observability & Docs:** Real-time container logs (`Dozzle`), `journald` disk capping, and an automated Python/Bash inventory script running via `cron` to sync server state to Obsidian.

### 2. Catchau — Automated Job & Exam Intelligence Platform `Private Repo`
Full-stack **Python + FastAPI + SQLite (WAL)** aggregator with 17+ scrapers, two-tier LLM evaluation, PWA interface, and segmented alerts (Telegram / SMTP).
- **CI/CD Pipeline (GitHub Actions):** Automated linting (`ruff`), vulnerability auditing (`pip-audit`), and test suite (`pytest`) on every push.
- **Automated Self-Hosted Deployment:** Deploys directly to `cybersyn` via a self-hosted GitHub Actions Runner using a read-only SSH Deploy Key, automated pre-deploy database backups, container rebuild, and HTTP smoke tests.

### 3. [Sales Intelligence Automator](https://github.com/am-eduardo/sales-intelligence-automator) `Public Repo`
Python ETL and scraping automation built to extract CRM records, sanitize datasets, and generate structured spreadsheets for commercial intelligence and follow-up workflows.

### 4. Virtualization & Kubernetes Lab
Dedicated **Proxmox / KVM** lab environment provisioned for hands-on cluster administration, container orchestration, and cloud-native practice.

---

## Education & Community

- **B.S. in Systems Analysis and Development (ADS)** — Centro Universitário Uniamérica / Descomplica *(2024–2026)*
- **Descomplicando o Kubernetes** — LINUXtips *(+37h, in progress)*
- **AWS Academy Learner Lab** — Cloud Computing Practice *(EC2, S3, Lambda)*
- **DevOps Strategist Microcredential** *(2026)* · **DevOpsDays Juiz de Fora** *(2025)*

---

<div align="center">

Open to **Linux Infrastructure**, **DevOps**, and **Systems Analyst** opportunities.  
Feel free to reach out on **[LinkedIn](https://www.linkedin.com/in/eduardo-albuquerque-maia)**.

</div>
