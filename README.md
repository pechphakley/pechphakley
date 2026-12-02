<!-- ============================================================
  HOW TO USE
  1. Create a PUBLIC repo named exactly: pechphakley  (same as your username)
  2. Put this file in it as README.md
  3. Search for "TODO" and replace each one with your real links/numbers
  ============================================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0e7490,100:22d3ee&height=200&section=header&text=Pech%20Phakley&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=DevOps%20%C2%B7%20Cloud%20%C2%B7%20AI-Powered%20Software%20Engineering&descSize=18&descAlignY=60" alt="Pech Phakley banner" />

<a href="https://github.com/pechphakley">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=800&color=22D3EE&center=true&vCenter=true&width=700&lines=Build+software.+Automate+infrastructure.;Terraform+%E2%86%92+Ansible+%E2%86%92+Jenkins+%E2%86%92+Docker;Shipping+AI+inside+the+delivery+pipeline.;Phnom+Penh%2C+Cambodia+%F0%9F%87%B0%F0%9F%87%AD" alt="Typing animation" />
</a>

<br/>

![Location](https://img.shields.io/badge/Location-Cambodia-0e7490?style=for-the-badge&logo=googlemaps&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-DevOps%20%2F%20CI--CD-22d3ee?style=for-the-badge&logo=githubactions&logoColor=0f172a)
![Goal](https://img.shields.io/badge/Goal-AI--Powered%20Engineer-8b5cf6?style=for-the-badge&logo=openai&logoColor=white)

</div>

---

## 👋 About me

I'm an IT student in Cambodia building practical skills in **DevOps, cloud infrastructure, and full-stack development**.
My goal is to become an **AI-powered software engineer** who understands the fundamentals and builds reliable, automated systems.

```bash
$ whoami
pech-phakley

$ cat mission.txt
Understand the fundamentals. Automate repetitive work. Build reliable systems.

$ learn --build --automate
```

---

## ⭐ Flagship project: VocabMaster AI

> An English vocabulary learning platform, taken **end to end**: infrastructure, configuration, CI/CD, security scanning, monitoring, and an AI feature.

| | |
|---|---|
| **What it does** | Helps learners practice vocabulary, spelling, and writing sentences, with AI feedback |
| **Repo** | [`VocabMaster-AI`](https://github.com/pechphakley/TODO-repo-name) |
| **Live demo** | [TODO-demo-link](https://example.com) |
| **Pipeline status** | ![build](https://img.shields.io/badge/build-TODO-lightgrey?style=flat-square) |

### Architecture

```mermaid
flowchart LR
    Dev([👨‍💻 Developer]) -->|git push| GH[GitHub]
    GH --> J[Jenkins]
    J --> SQ[SonarQube<br/>Quality Gate]
    SQ --> TV[Trivy<br/>Image Scan]
    TV --> D[Docker Build]
    D --> DH[(Docker Hub)]

    subgraph Infra[Infrastructure as Code]
        TF[Terraform] --> GCP[Google Cloud VM + Network + LB]
        AN[Ansible] --> GCP
    end

    DH --> GCP
    GCP --> APP[VocabMaster AI<br/>Next.js + Spring Boot + PostgreSQL]
    APP --> MON[Prometheus + Grafana]
    APP --> AI[🤖 LLM Feedback API]
```

### Build status

- [x] Terraform provisions GCP VMs, networking, and HTTP load balancing
- [x] Ansible configures servers and installs Docker
- [x] Jenkins pipeline with SonarQube quality gate and Docker Hub push
- [ ] 🔄 Trivy image scanning in the pipeline
- [ ] 🔄 Prometheus + Grafana monitoring
- [ ] 🔄 AI feedback on learner sentences

<!-- TODO: add a screenshot of the app, the Jenkins pipeline, and the SonarQube quality gate -->

---

## 🤖 AI in my pipelines

AI is not just a tool I use. I'm building it into the delivery workflow.

| Idea | What it does | Status |
|---|---|---|
| **Build-failure summarizer** | Jenkins sends failed logs to an LLM and posts a plain-language summary | 🔄 Building |
| **Security finding explainer** | Turns SonarQube and Trivy reports into "what it means and how to fix it" | 📝 Planned |
| **AI pull-request reviewer** | Comments on PRs with risks and suggestions | 📝 Planned |
| **Claude Code skill / MCP server** | Automates my own repeated workflows | 📝 Planned |

---

## 🧰 Engineering projects

| Project | What I built | Stack |
|---|---|---|
| ☁️ **Cloud Infrastructure Automation** | Provisioned GCP VMs, networking, and HTTP load balancing (rebuilt from an AWS EC2 setup) | `Terraform` `GCP` |
| 🖥️ **Automated Server Configuration** | Inventory, playbooks, SSH automation, Docker installation | `Ansible` `Linux` |
| 🔐 **DevSecOps CI/CD Lab** | Pipeline with quality gates, Docker builds, and Docker Hub publishing | `Jenkins` `SonarQube` `Docker` |
| 📚 **VocabMaster AI** | English vocabulary learning web app | `Next.js` `Spring Boot` `PostgreSQL` |
| 📦 **Product Management System** | Full-stack app with REST APIs and tests | `Spring Boot` `Next.js` `PostgreSQL` |

<!-- TODO: link each project name to its repo -->

---

## 🛠️ Tech stack

**Infrastructure & Cloud**

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**CI/CD & Quality**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)

**Application Development**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**AI-assisted development**

![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

---

## 🗺️ Roadmap: Lab → Staging → Production

```mermaid
flowchart LR
    A["✅ Lab<br/>Terraform · Ansible<br/>Jenkins · SonarQube · Docker"] --> B["🔄 Staging<br/>Trivy · OWASP ZAP<br/>Monitoring"]
    B --> C["🎯 Production<br/>Kubernetes · Traefik<br/>Zero-downtime deploys"]
```

### 📖 Currently learning

- ☸️ Kubernetes and Traefik
- 🛡️ OWASP Dependency-Check, Trivy, and OWASP ZAP
- 🚀 Staging and production deployment workflows
- 🧠 System design and AI-assisted software engineering

---

<details>
<summary><b>📈 GitHub stats (click to expand)</b></summary>

<br/>

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=pechphakley&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f172a" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pechphakley&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f172a" alt="Top languages" />

</div>

</details>

<details>
<summary><b>🇰🇭 Khmer DevOps notes (click to expand)</b></summary>

<br/>

I want to make DevOps easier to learn in Khmer. Guides I'm planning to write:

- [ ] Terraform for beginners
- [ ] Ansible for beginners
- [ ] CI/CD with Jenkins
- [ ] Docker basics

<!-- TODO: link guides here as you publish them -->

</details>

---

## 🤝 Let's connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-pechphakley-181717?style=for-the-badge&logo=github)](https://github.com/pechphakley)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-TODO-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/TODO)
[![Telegram](https://img.shields.io/badge/Telegram-TODO-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/TODO)
[![Email](https://img.shields.io/badge/Email-TODO-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:TODO@example.com)

<br/>

*These are complementary lab workflows that I'm growing toward production-grade systems.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:0e7490,100:0f172a&height=100&section=footer" alt="footer" />

</div>
