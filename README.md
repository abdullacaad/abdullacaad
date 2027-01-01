<div align="center">

<img src="assets/header.svg" width="100%" alt="Muhammad Abdullah Saad, DevOps, Cloud and Platform Engineering" />

<a href="https://abdullacaad.github.io/saad-devops/"><img src="https://img.shields.io/badge/Portfolio-111a2b-0e7490?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/abdullacaad"><img src="https://img.shields.io/badge/LinkedIn-111a2b-0e7490?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:mabdullahsaadofficial@gmail.com"><img src="https://img.shields.io/badge/Email-111a2b-0e7490?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://pulseops-production-8f9454b6.up.railway.app/docs"><img src="https://img.shields.io/badge/PulseOps-Live_Demo-0e7490?style=for-the-badge&logo=railway&logoColor=white" alt="PulseOps live demo" /></a>

<img src="https://komarev.com/ghpvc/?username=abdullacaad&label=Profile%20views&color=0e7490&style=flat-square" alt="Profile views" />
<img src="https://img.shields.io/github/followers/abdullacaad?label=Followers&style=flat-square&color=0e7490&logo=github" alt="GitHub followers" />

<a href="#about">About</a> &nbsp;|&nbsp; <a href="#projects">Projects</a> &nbsp;|&nbsp; <a href="#fyp">Final Year Project</a> &nbsp;|&nbsp; <a href="#stack">Stack</a> &nbsp;|&nbsp; <a href="#evidence">Evidence</a> &nbsp;|&nbsp; <a href="#activity">Activity</a> &nbsp;|&nbsp; <a href="#contact">Contact</a>

</div>

<br/>

<a id="about"></a>
<img src="assets/h-about.svg" width="100%" alt="About" />

Computer Engineering student at **UET Taxila (2023–2027)** building DevOps and cloud systems end to end: containerised services, CI/CD pipelines, Kubernetes/GitOps delivery, infrastructure as code, and monitoring that shows its evidence.

<img src="assets/pipeline.svg" width="100%" alt="Build, test, ship, monitor, improve" />

| Area | Details |
|---|---|
| Currently building | KubeGitOps, StreamForge, NetPulse AI and WABI |
| Engineering values | Tests, CI gates, health checks and honest limitations. Every flagship repo documents what is verified and what is not. |
| Working across | Docker, Kubernetes, Terraform, GitHub Actions, Prometheus and Grafana |
| Open to collaborate | DevOps tooling, GitOps platforms, observability and backend services |
| Ask me about | CI/CD design, Docker Compose stacks, Helm/Kustomize, Streamlit ops dashboards |

<details>
<summary><b>View profile as YAML</b></summary>
<br/>

```yaml
name: Muhammad Abdullah Saad
role: DevOps & Cloud Engineer (in the making)
education: BSc Computer Engineering, UET Taxila '27
focus: [CI/CD, Kubernetes, GitOps, Terraform, Observability]
currently_building: [KubeGitOps, StreamForge, NetPulse AI, WABI]
proof_over_promises: true
```

</details>

<a id="projects"></a>
<img src="assets/h-projects.svg" width="100%" alt="Featured Projects" />

<p align="center">Select a card to open the repository. Expand the panels below for details.</p>

<div align="center">

<a href="https://github.com/abdullacaad/kubegitops"><img src="assets/card-kubegitops.svg" width="49%" alt="KubeGitOps" /></a>
<a href="https://github.com/abdullacaad/streamforge"><img src="assets/card-streamforge.svg" width="49%" alt="StreamForge" /></a>
<a href="https://github.com/abdullacaad/netpulse-ai"><img src="assets/card-netpulse.svg" width="49%" alt="NetPulse AI" /></a>
<a href="https://github.com/abdullacaad/opsboard"><img src="assets/card-opsboard.svg" width="49%" alt="OpsBoard" /></a>
<a href="https://github.com/abdullacaad/pulseops"><img src="assets/card-pulseops.svg" width="49%" alt="PulseOps" /></a>
<a href="#fyp"><img src="assets/card-wabi.svg" width="49%" alt="WABI, final year project" /></a>

</div>

<details>
<summary><b>KubeGitOps: details and console screenshot</b></summary>
<br/>

Local GitOps platform: FastAPI API, worker, Nginx frontend and a Streamlit GitOps console, delivered with **Helm**, **Kustomize overlays (dev/staging/prod)** and **Argo CD** app-of-apps, monitored with Prometheus/Grafana/Alertmanager. GitHub Actions CI lints, tests, renders Helm/Kustomize, Trivy-scans and publishes four images to GHCR, with an image-tag promotion workflow. 20 tests passing, CI green. Live-cluster sync verification is documented as in progress in the repo.

![KubeGitOps console](https://raw.githubusercontent.com/abdullacaad/kubegitops/main/docs/screenshots/dashboard.png)

[Open repository](https://github.com/abdullacaad/kubegitops)

</details>
<details>
<summary><b>StreamForge: details</b></summary>
<br/>

FastAPI producer with payment, inventory and completion workers over **Redpanda/Kafka**, with idempotency, retry/backoff, a dead-letter queue with replay, Prometheus/Grafana, Kubernetes/Kustomize/Helm delivery and a Streamlit event-flow dashboard (simulated data, clearly labelled). 41 tests passing, CI green.

[Open repository](https://github.com/abdullacaad/streamforge)

</details>
<details>
<summary><b>NetPulse AI: details</b></summary>
<br/>

Monitoring and anomaly detection on a simulated 30-node ISP topology: latency/packet-loss collection into SQLite, tiered thresholds, and per-target median/MAD anomaly detection with persisted evidence. **105 tests; 5 of 7 MVP stages merged** via issues and pull requests. Root-cause diagnosis and dashboard completion are the open stages.

[Open repository](https://github.com/abdullacaad/netpulse-ai)

</details>
<details>
<summary><b>OpsBoard: details and console screenshot</b></summary>
<br/>

FastAPI backend with an interactive Streamlit console: service health, CPU/memory/request/error/latency charts, alert queue, deployment history and log viewer, shipped with Docker Compose and GitHub Actions CI/CD. 24 tests passing, CI/CD green.

![OpsBoard console](https://raw.githubusercontent.com/abdullacaad/opsboard/main/docs/screenshots/metrics-dark.png)

[Open repository](https://github.com/abdullacaad/opsboard)

</details>
<details>
<summary><b>PulseOps: details and live demo</b></summary>
<br/>

FastAPI service with `/health` and `/metrics`, JSON logging, non-root Docker, CI/CD to GHCR, Terraform (LocalStack) and Prometheus/Grafana. **Deployed live:** try the [Swagger docs](https://pulseops-production-8f9454b6.up.railway.app/docs).

[Open repository](https://github.com/abdullacaad/pulseops)

</details>
<details>
<summary><b>More projects (6)</b></summary>
<br/>

| Project | What it does | Tech |
|---|---|---|
| [Terraform AWS Infrastructure](https://github.com/abdullacaad/terraform-aws-infrastructure) | Reusable VPC/subnets/EC2/security-group modules + Ansible, $0 LocalStack demo (16 resources created/destroyed) | Terraform, AWS, Ansible |
| [Predictive Maintenance](https://github.com/abdullacaad/predictive-maintenance-power-transformers) | Power-transformer DGA fault prediction, 5 ML models compared, Streamlit console | Python, Streamlit, scikit-learn |
| [DevOps Capstone](https://github.com/abdullacaad/devops-capstone-project) | IBM capstone: TDD/BDD REST service, CI pipeline, 93% coverage | Python, GitHub Actions, Docker |
| [Delivery Pipeline](https://github.com/abdullacaad/delivery-pipeline) | Automated delivery with rollback demo | GitHub Actions, Docker, Trivy, GHCR |
| [DevSecOps Pipeline](https://github.com/abdullacaad/devsecops-pipeline) | CI security gates that block vulnerable code and containers | Gitleaks, Trivy, SonarQube |
| [Delivery Monitoring](https://github.com/abdullacaad/delivery-monitoring) | Metrics and alerting stack | Prometheus, Grafana, Alertmanager, Compose |

</details>

<a id="fyp"></a>
<img src="assets/h-fyp.svg" width="100%" alt="Final Year Project" />

**WABI: WhatsApp Business Intelligence for SMEs** (in progress). It analyses exported WhatsApp chats to classify intent and surface leads, missed follow-ups and unresolved complaints, with human-approved reply drafts that are never auto-sent.

| My role | Verified so far | Next milestone | Stack |
|---|---|---|---|
| Backend, database and NLP | Upload to parser to PostgreSQL, end to end | Intent-classification baseline | FastAPI, React, PostgreSQL, Docker |

<a id="stack"></a>
<img src="assets/h-stack.svg" width="100%" alt="Technical Stack" />

<details open>
<summary><b>DevOps and Cloud</b></summary>
<br/>

<img src="https://img.shields.io/badge/Docker-111a2b?style=for-the-badge&logo=docker&logoColor=22d3ee" alt="Docker" />
<img src="https://img.shields.io/badge/Kubernetes-111a2b?style=for-the-badge&logo=kubernetes&logoColor=22d3ee" alt="Kubernetes" />
<img src="https://img.shields.io/badge/Helm-111a2b?style=for-the-badge&logo=helm&logoColor=22d3ee" alt="Helm" />
<img src="https://img.shields.io/badge/Argo_CD-111a2b?style=for-the-badge&logo=argo&logoColor=22d3ee" alt="Argo CD" />
<img src="https://img.shields.io/badge/Terraform-111a2b?style=for-the-badge&logo=terraform&logoColor=22d3ee" alt="Terraform" />
<img src="https://img.shields.io/badge/Ansible-111a2b?style=for-the-badge&logo=ansible&logoColor=22d3ee" alt="Ansible" />
<img src="https://img.shields.io/badge/GitHub_Actions-111a2b?style=for-the-badge&logo=githubactions&logoColor=22d3ee" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Prometheus-111a2b?style=for-the-badge&logo=prometheus&logoColor=22d3ee" alt="Prometheus" />
<img src="https://img.shields.io/badge/Grafana-111a2b?style=for-the-badge&logo=grafana&logoColor=22d3ee" alt="Grafana" />
<img src="https://img.shields.io/badge/Linux-111a2b?style=for-the-badge&logo=linux&logoColor=22d3ee" alt="Linux" />
<img src="https://img.shields.io/badge/Nginx-111a2b?style=for-the-badge&logo=nginx&logoColor=22d3ee" alt="Nginx" />
<img src="https://img.shields.io/badge/Redpanda_/_Kafka-111a2b?style=for-the-badge&logo=apachekafka&logoColor=22d3ee" alt="Redpanda and Kafka" />

</details>
<details open>
<summary><b>Languages and Backend</b></summary>
<br/>

<img src="https://img.shields.io/badge/Python-111a2b?style=for-the-badge&logo=python&logoColor=22d3ee" alt="Python" />
<img src="https://img.shields.io/badge/FastAPI-111a2b?style=for-the-badge&logo=fastapi&logoColor=22d3ee" alt="FastAPI" />
<img src="https://img.shields.io/badge/Flask-111a2b?style=for-the-badge&logo=flask&logoColor=22d3ee" alt="Flask" />
<img src="https://img.shields.io/badge/C++-111a2b?style=for-the-badge&logo=cplusplus&logoColor=22d3ee" alt="C++" />
<img src="https://img.shields.io/badge/JavaScript-111a2b?style=for-the-badge&logo=javascript&logoColor=22d3ee" alt="JavaScript" />
<img src="https://img.shields.io/badge/PostgreSQL-111a2b?style=for-the-badge&logo=postgresql&logoColor=22d3ee" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/SQLite-111a2b?style=for-the-badge&logo=sqlite&logoColor=22d3ee" alt="SQLite" />
<img src="https://img.shields.io/badge/Streamlit-111a2b?style=for-the-badge&logo=streamlit&logoColor=22d3ee" alt="Streamlit" />
<img src="https://img.shields.io/badge/Git-111a2b?style=for-the-badge&logo=git&logoColor=22d3ee" alt="Git" />
<img src="https://img.shields.io/badge/Shell-111a2b?style=for-the-badge&logo=gnubash&logoColor=22d3ee" alt="Shell" />

</details>

<a id="evidence"></a>
<img src="assets/h-evidence.svg" width="100%" alt="Verified Evidence" />

| Evidence | Detail |
|---|---|
| Automated tests | NetPulse AI: 105, StreamForge: 41, OpsBoard: 24, KubeGitOps: 20. CI status is stated per repo. |
| Open-source work | 3 merged pull requests to [Pakistan-EarthWatch](https://github.com/rafay-os/Pakistan-EarthWatch) |
| Certifications | 13 Coursera certificates including IBM DevOps Capstone, Containers (Docker/Kubernetes/OpenShift), Linux and Git/GitHub, listed on [LinkedIn](https://www.linkedin.com/in/abdullacaad) |
| Live deployment | PulseOps with public health endpoint and Swagger docs |
| Leadership | Finance Secretary, AI&RD, UET Taxila. Management Team, SMART-AIM'26 (IEEE SPS Seasonal School). |

<a id="activity"></a>
<img src="assets/h-activity.svg" width="100%" alt="GitHub Activity" />

<details open>
<summary><b>Show GitHub statistics</b></summary>
<br/>

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=abdullacaad&theme=tokyonight" width="100%" alt="GitHub profile details" />
<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=abdullacaad&theme=tokyonight" alt="GitHub stats" />
<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=abdullacaad&theme=tokyonight" alt="Repositories per language" />
<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=abdullacaad&theme=tokyonight" alt="Most commit language" />
<img src="https://streak-stats.demolab.com?user=abdullacaad&theme=tokyonight&hide_border=true" alt="GitHub streak" />
<img src="https://github-readme-activity-graph.vercel.app/graph?username=abdullacaad&theme=tokyo-night&hide_border=true&area=true" width="100%" alt="Contribution activity graph" />

</div>

</details>

<a id="contact"></a>
<img src="assets/h-contact.svg" width="100%" alt="Contact" />

<div align="center">

<a href="https://abdullacaad.github.io/saad-devops/"><img src="https://img.shields.io/badge/Portfolio-111a2b-0e7490?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/abdullacaad"><img src="https://img.shields.io/badge/LinkedIn-111a2b-0e7490?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:mabdullahsaadofficial@gmail.com"><img src="https://img.shields.io/badge/Email-111a2b-0e7490?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://pulseops-production-8f9454b6.up.railway.app/docs"><img src="https://img.shields.io/badge/PulseOps-Live_Demo-0e7490?style=for-the-badge&logo=railway&logoColor=white" alt="PulseOps live demo" /></a>

<br/><br/>

<a href="#about">Back to top</a>

</div>
