<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f172a,50:0e7490,100:22d3ee&height=240&section=header&text=Pech%20Phakley&fontSize=68&fontColor=ffffff&animation=twinkling&fontAlignY=40&desc=DevOps%20%C2%B7%20Cloud%20%C2%B7%20AI-Powered%20Software%20Engineering&descSize=18&descAlignY=62" alt="banner" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=2800&pause=700&color=22D3EE&center=true&vCenter=true&multiline=true&repeat=true&width=760&height=90&lines=%24+terraform+apply+%E2%86%92+infrastructure+ready+%E2%98%81%EF%B8%8F;%24+ansible-playbook+site.yml+%E2%86%92+servers+configured+%E2%9A%99%EF%B8%8F;%24+jenkins+build+%E2%86%92+scan+%E2%86%92+ship+%F0%9F%9A%80;%24+ai+--in-the-pipeline+%F0%9F%A4%96+%7C+Phnom+Penh%2C+Cambodia+%F0%9F%87%B0%F0%9F%87%AD" alt="typing animation" />

<br/>

<img src="https://img.shields.io/badge/Location-Cambodia%20🇰🇭-0e7490?style=for-the-badge&logo=googlemaps&logoColor=white" alt="location" />
<img src="https://img.shields.io/badge/Focus-DevOps%20%2F%20CI--CD-22d3ee?style=for-the-badge&logo=githubactions&logoColor=0f172a" alt="focus" />
<img src="https://img.shields.io/badge/Goal-AI--Powered%20Engineer-8b5cf6?style=for-the-badge&logo=openai&logoColor=white" alt="goal" />

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=pechphakley&label=Profile%20views&color=0e7490&style=for-the-badge" alt="views" />
<img src="https://img.shields.io/github/followers/pechphakley?style=for-the-badge&logo=github&color=22d3ee&labelColor=0f172a" alt="followers" />

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## 👋 About me

I'm an IT student in Cambodia building practical skills in **DevOps, cloud infrastructure, and full-stack development**.
My goal: become an **AI-powered software engineer** who understands the fundamentals and builds reliable, automated systems.

```bash
$ whoami
pech-phakley

$ cat mission.txt
Understand the fundamentals. Automate repetitive work. Build reliable systems.

$ ./learn.sh --build --automate --ship
▶ running...  ██████████████████░░  90%
```

<details open>
<summary><b>⚡ Quick facts (click to collapse)</b></summary>

<br/>

| | |
|---|---|
| 🎓 **Studying** | IT / Education in Cambodia |
| 🔭 **Working on** | VocabMaster AI + DevSecOps pipelines |
| 🌱 **Learning** | Kubernetes, Traefik, Trivy, OWASP ZAP |
| 💬 **Languages** | Khmer 🇰🇭 · English 🇬🇧 |
| ⚡ **Philosophy** | If you do it twice, automate it |

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## ⭐ Flagship project: VocabMaster AI

> An English vocabulary platform taken **end to end**: infrastructure, configuration, CI/CD, security scanning, monitoring, and an AI feature.

**What it does:** helps learners practice vocabulary, spelling, and writing sentences, with AI feedback.

<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />

### 🏗️ Architecture

```mermaid
flowchart LR
    Dev([👨‍💻 Developer]) -->|git push| GH[GitHub]
    GH --> J[Jenkins]
    J --> SQ[SonarQube<br/>Quality Gate]
    SQ --> TV[Trivy<br/>Image Scan]
    TV --> D[Docker Build]
    D --> DH[(Docker Hub)]

    subgraph Infra[Infrastructure as Code]
        TF[Terraform] --> GCP[GCP VM + Network + LB]
        AN[Ansible] --> GCP
    end

    DH --> GCP
    GCP --> APP[VocabMaster AI<br/>Next.js + Spring Boot + PostgreSQL]
    APP --> MON[Prometheus + Grafana]
    APP --> AI[🤖 LLM Feedback API]

    style Dev fill:#0e7490,color:#fff
    style APP fill:#22d3ee,color:#0f172a
    style AI fill:#8b5cf6,color:#fff
```

### 📊 Build progress

| Milestone | Progress | Status |
|---|---|---|
| Terraform → GCP VMs, networking, HTTP load balancer | ![](https://geps.dev/progress/100?dangerColor=22d3ee&warningColor=22d3ee&successColor=22d3ee) | ✅ Done |
| Ansible → server config + Docker install | ![](https://geps.dev/progress/100?dangerColor=22d3ee&warningColor=22d3ee&successColor=22d3ee) | ✅ Done |
| Jenkins → SonarQube gate + Docker Hub push | ![](https://geps.dev/progress/100?dangerColor=22d3ee&warningColor=22d3ee&successColor=22d3ee) | ✅ Done |
| Trivy image scanning in pipeline | ![](https://geps.dev/progress/45?dangerColor=8b5cf6&warningColor=8b5cf6&successColor=8b5cf6) | 🔄 In progress |
| Prometheus + Grafana monitoring | ![](https://geps.dev/progress/30?dangerColor=8b5cf6&warningColor=8b5cf6&successColor=8b5cf6) | 🔄 In progress |
| AI feedback on learner sentences | ![](https://geps.dev/progress/20?dangerColor=8b5cf6&warningColor=8b5cf6&successColor=8b5cf6) | 🔄 In progress |

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## 🤖 AI in my pipelines

AI is not just a tool I use. I'm building it into the delivery workflow.

<details>
<summary><b>🧠 Build-failure summarizer</b> · 🔄 Building</summary>

<br/>

Jenkins sends failed logs to an LLM and posts a plain-language summary, so a red build tells you *why* in seconds.

```mermaid
sequenceDiagram
    participant J as Jenkins
    participant L as LLM
    participant T as Team
    J->>J: Build fails ❌
    J->>L: Send failed log
    L-->>J: Plain-language summary
    J->>T: Post summary + suggested fix
```

</details>

<details>
<summary><b>🛡️ Security finding explainer</b> · 📝 Planned</summary>

<br/>

Turns SonarQube and Trivy reports into "what it means and how to fix it".

</details>

<details>
<summary><b>🔍 AI pull-request reviewer</b> · 📝 Planned</summary>

<br/>

Comments on pull requests with risks and suggestions before a human reviews.

</details>

<details>
<summary><b>🧩 Claude Code skill / MCP server</b> · 📝 Planned</summary>

<br/>

Automates my own repeated workflows.

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## 🧰 Engineering projects

<details>
<summary><b>☁️ Cloud Infrastructure Automation</b> &nbsp;·&nbsp; Terraform · GCP</summary>

<br/>

Provisioned GCP VMs, networking, and HTTP load balancing. Rebuilt from an earlier AWS EC2 setup.

</details>

<details>
<summary><b>🖥️ Automated Server Configuration</b> &nbsp;·&nbsp; Ansible · Linux</summary>

<br/>

Inventory, playbooks, SSH automation, and Docker installation.

</details>

<details>
<summary><b>🔐 DevSecOps CI/CD Lab</b> &nbsp;·&nbsp; Jenkins · SonarQube · Docker</summary>

<br/>

Pipeline with quality gates, Docker builds, and Docker Hub publishing.

</details>

<details>
<summary><b>📚 VocabMaster AI</b> &nbsp;·&nbsp; Next.js · Spring Boot · PostgreSQL</summary>

<br/>

English vocabulary learning web app with spelling, writing practice, and AI feedback.

</details>

<details>
<summary><b>📦 Product Management System</b> &nbsp;·&nbsp; Spring Boot · Next.js · PostgreSQL</summary>

<br/>

Full-stack app with REST APIs and tests.

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## 🛠️ Tech stack

<div align="center">

**☁️ Infrastructure & Cloud**

<img src="https://skillicons.dev/icons?i=terraform,ansible,gcp,aws,linux,nginx,cloudflare,bash&perline=8" alt="infra" />

**🔄 CI/CD & Quality**

<img src="https://skillicons.dev/icons?i=jenkins,docker,git,github,githubactions,kubernetes,prometheus,grafana&perline=8" alt="cicd" />

**💻 Application Development**

<img src="https://skillicons.dev/icons?i=java,spring,nextjs,react,redux,ts,tailwind,postgres&perline=8" alt="apps" />

**🤖 AI-assisted development**

<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude" />
<img src="https://img.shields.io/badge/Codex-412991?style=for-the-badge&logo=openai&logoColor=white" alt="Codex" />
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## 🗺️ Roadmap: Lab → Staging → Production

```mermaid
flowchart LR
    A["✅ Lab<br/>Terraform · Ansible<br/>Jenkins · SonarQube · Docker"] --> B["🔄 Staging<br/>Trivy · OWASP ZAP<br/>Monitoring"]
    B --> C["🎯 Production<br/>Kubernetes · Traefik<br/>Zero-downtime deploys"]

    style A fill:#0e7490,color:#fff
    style B fill:#8b5cf6,color:#fff
    style C fill:#22d3ee,color:#0f172a
```

### 📖 Currently learning

- [ ] ☸️ Kubernetes and Traefik
- [ ] 🛡️ OWASP Dependency-Check, Trivy, and OWASP ZAP
- [ ] 🚀 Staging and production deployment workflows
- [ ] 🧠 System design and AI-assisted software engineering

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## 📈 GitHub activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=pechphakley&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=22d3ee&icon_color=22d3ee" alt="stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pechphakley&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=22d3ee" alt="languages" />

<br/>

<img src="https://streak-stats.demolab.com/?user=pechphakley&theme=tokyonight&hide_border=true&background=0f172a&ring=22d3ee&fire=22d3ee&currStreakLabel=22d3ee" alt="streak" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=pechphakley&bg_color=0f172a&color=22d3ee&line=0e7490&point=ffffff&area=true&hide_border=true" alt="activity graph" width="100%" />

</div>

<details>
<summary><b>🏆 Trophies (click to expand)</b></summary>

<br/>

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=pechphakley&theme=onedark&no-frame=true&no-bg=true&margin-w=12&row=1&column=7" alt="trophies" />

</div>

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

## 🇰🇭 Khmer DevOps notes

<details>
<summary><b>Guides I'm planning to write (click to expand)</b></summary>

<br/>

I want to make DevOps easier to learn in Khmer:

- [ ] Terraform for beginners
- [ ] Ansible for beginners
- [ ] CI/CD with Jenkins
- [ ] Docker basics

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<div align="center">

```text
┌──────────────────────────────────────────────┐
│  "If you do it twice, automate it."          │
└──────────────────────────────────────────────┘
```

<sub>Complementary lab workflows that I'm growing toward production-grade systems.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:0e7490,100:0f172a&height=120&section=footer&animation=fadeIn" alt="footer" width="100%" />

</div>
