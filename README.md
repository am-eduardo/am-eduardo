<div align="center">

# Eduardo Albuquerque Maia

**Infraestrutura Linux · DevOps · Sistemas & Automação (Python / Docker)**

Juiz de Fora, MG — Brasil · Inglês Fluente

[![English](https://img.shields.io/badge/Language-English-1F6FEB?style=for-the-badge)](./README.md)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eduardo-albuquerque-maia)

</div>

---

```yaml
# eduardo@cybersyn:~$ cat perfil.yml
atuacao: "Técnico de Suporte de TI → Infraestrutura Linux / DevOps"
experiencia: "5+ anos em troubleshooting de causa raiz, ERPs, bancos de dados e redes"
foco:
  - "Administração de servidores Linux, containers (Docker Compose) e CI/CD"
  - "Automação operacional, ferramentas internas e pipelines ETL em Python"
  - "Segurança de redes, VPN privada, DNS/proxy reverso e labs de Kubernetes"
estudando_agora: "Kubernetes (LINUXtips) & Engenharia em Nuvem (AWS)"
```

---

## Stack Técnica Principal

| Área | Tecnologias & Práticas |
| :--- | :--- |
| **Linux & Infraestrutura** | ![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Pop!_OS](https://img.shields.io/badge/Pop!__OS-48B9C7?style=flat-square&logo=popos&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox_KVM-E57000?style=flat-square&logo=proxmox&logoColor=white) ![AWS](https://img.shields.io/badge/AWS_EC2_S3_Lambda-232F3E?style=flat-square&logo=amazonaws&logoColor=white) |
| **Containers & CI/CD** | ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git_SSH_Deploy_Keys-F05032?style=flat-square&logo=git&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes_(Em_formação)-326CE5?style=flat-square&logo=kubernetes&logoColor=white) |
| **Redes & Segurança** | ![WireGuard](https://img.shields.io/badge/WireGuard_/_NetBird-88171A?style=flat-square&logo=wireguard&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx_Proxy_Manager-009639?style=flat-square&logo=nginx&logoColor=white) ![AdGuard](https://img.shields.io/badge/AdGuard_Home-68BC71?style=flat-square&logo=adguard&logoColor=white) ![OpenWrt](https://img.shields.io/badge/OpenWrt-00B5E2?style=flat-square&logo=openwrt&logoColor=white) |
| **Automação & Dados** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |

---

## Projetos & Arquiteturas em Destaque

> Grande parte dos meus repositórios de infraestrutura e produção é **privada** por motivos de segurança. Abaixo estão as principais arquiteturas que projeto, implanto e mantenho.

### 1. Cybersyn — Homelab Linux Bare-Metal `Repositório Privado`
Servidor Ubuntu rodando 24/7 com **17+ serviços conteinerizados** sob recursos restritos (8 GB de RAM + GPU NVIDIA GeForce 940MX).
- **Redes & Acesso:** VPN privada em malha (`NetBird` / WireGuard), proxy reverso com TLS (`Nginx Proxy Manager`), DNS local `.lab` com filtragem (`AdGuard Home`) e dashboard customizado (`Homer`).
- **Segurança & Higiene de Infra:** Política de `.gitignore` em lista branca (zero `.env` ou bancos versionados), Deploy Keys SSH com menor privilégio por repositório (sem token OAuth global no servidor), ambiente `~/sandbox/` isolado para testes e bind mounts seletivos para containers de IA.
- **Observabilidade & Documentação:** Logs em tempo real (`Dozzle`), limite de disco no `journald` e inventário automático em Python/Bash via `cron` sincronizado com Obsidian.

### 2. Catchau — Plataforma Automatizada de Vagas e Concursos `Repositório Privado`
Aplicação **Python + FastAPI + SQLite (WAL)** com 17+ scrapers, avaliação em duas camadas via IA, interface web (PWA) e alertas segmentados (Telegram / SMTP).
- **Esteira CI/CD (GitHub Actions):** Lint estático (`ruff`), auditoria de vulnerabilidades (`pip-audit`) e suíte de testes (`pytest`) a cada push.
- **Deploy Automatizado Self-Hosted:** Entrega contínua direto no `cybersyn` via GitHub Actions Runner próprio com Deploy Key SSH somente leitura, backup automático pré-deploy do banco, rebuild do container e smoke test HTTP.

### 3. [Sales Intelligence Automator](https://github.com/am-eduardo/sales-intelligence-automator) `Repositório Público`
Pipeline em Python (ETL e scraping) desenvolvido para extrair dados de CRM, higienizar registros e gerar planilhas estruturadas para inteligência comercial e follow-up de vendas.

### 4. Laboratório de Virtualização & Kubernetes
Ambiente virtualizado em **Proxmox / KVM** dedicado a estudos práticos de administração de clusters, orquestração de containers e práticas cloud-native.

---

## Formação & Comunidade

- **Análise e Desenvolvimento de Sistemas (ADS)** — Centro Universitário Uniamérica / Descomplica *(2024–2026)*
- **Descomplicando o Kubernetes** — LINUXtips *(+37h, em andamento)*
- **AWS Academy Learner Lab** — Práticas de Computação em Nuvem *(EC2, S3, Lambda)*
- **Microcredencial DevOps Strategist** *(2026)* · **DevOpsDays Juiz de Fora** *(2025)*

---

<div align="center">

Aberto a oportunidades em **Infraestrutura Linux**, **DevOps** e **Análise de Sistemas**.  
Vamos conversar pelo **[LinkedIn](https://www.linkedin.com/in/eduardo-albuquerque-maia)**.

</div>
