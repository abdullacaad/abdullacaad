# Muhammad Abdullah Saad

Computer Engineering student at **UET Taxila** (2023–2027) building DevOps and
cloud systems: containerised services, CI/CD pipelines, Kubernetes/GitOps
delivery, and monitoring that shows its evidence.

[Portfolio](https://abdullacaad.github.io/saad-devops) ·
[LinkedIn](https://www.linkedin.com/in/abdullacaad) ·
[Email](mailto:mabdullahsaadofficial@gmail.com)

## Featured projects

### [KubeGitOps](https://github.com/abdullacaad/kubegitops)
Local GitOps platform: FastAPI API, worker, Nginx frontend and Streamlit
dashboard delivered with Helm, Kustomize overlays (dev/staging/prod) and
Argo CD, monitored with Prometheus/Grafana. GitHub Actions CI lints, tests,
renders Helm/Kustomize, Trivy-scans and publishes four images to GHCR.
Live-cluster verification in progress — limitations are documented in the repo.

![KubeGitOps dashboard](https://raw.githubusercontent.com/abdullacaad/kubegitops/main/docs/screenshots/dashboard.png)

### [NetPulse AI](https://github.com/abdullacaad/netpulse-ai)
ISP network monitoring on a simulated 30-node topology: latency/packet-loss
collection into SQLite, tiered thresholds, and per-target median/MAD anomaly
detection with persisted evidence. 105 tests; 5 of 7 MVP stages merged via
issues and pull requests. Root-cause diagnosis and dashboard completion are
the open stages.

### [OpsBoard](https://github.com/abdullacaad/opsboard)
DevOps operations dashboard (FastAPI + Streamlit console, Docker Compose,
GitHub Actions) with real host metrics via psutil and clearly-labelled
simulated traffic.

![OpsBoard console](https://raw.githubusercontent.com/abdullacaad/opsboard/main/docs/screenshots/metrics-dark.png)

## More projects

| Project | What it does | Tech |
|---|---|---|
| [PulseOps](https://github.com/abdullacaad/pulseops) | Cloud-native service with CI/CD to GHCR, Terraform (LocalStack), Prometheus/Grafana | FastAPI, Docker, GitHub Actions, Terraform |
| [Terraform AWS Infrastructure](https://github.com/abdullacaad/terraform-aws-infrastructure) | Reusable VPC/subnets/EC2/security-groups modules, Ansible, $0 LocalStack demo | Terraform, AWS, Ansible |
| [Predictive Maintenance](https://github.com/abdullacaad/predictive-maintenance-power-transformers) | Transformer DGA fault prediction, 5 models compared | Python, Streamlit, scikit-learn |
| [Delivery Pipeline](https://github.com/abdullacaad/delivery-pipeline) | Automated delivery with rollback demo | GitHub Actions, Docker, Trivy, GHCR |
| [DevSecOps Pipeline](https://github.com/abdullacaad/devsecops-pipeline) | CI gates that block vulnerable code/containers | Gitleaks, Trivy, SonarQube |
| [Delivery Monitoring](https://github.com/abdullacaad/delivery-monitoring) | Metrics/alerting stack | Prometheus, Grafana, Alertmanager, Compose |

## Final year project — WABI (in progress, private repo)
WhatsApp Business Intelligence for SMEs: analyses exported WhatsApp chats for
leads, missed follow-ups and complaints, with human-approved reply drafts.
My role: backend, database and NLP. Foundation verified end to end
(upload → parser → PostgreSQL); intent-classification baseline next.
Stack: FastAPI, React, PostgreSQL, Docker.

## Tech stack
- **Languages:** Python, C++, JavaScript, HTML/CSS, Shell
- **DevOps/Cloud:** Docker, Kubernetes, Helm, Kustomize, Argo CD, Terraform,
  GitHub Actions, Prometheus, Grafana, Linux
- **Backend/Data:** FastAPI, Flask, PostgreSQL, SQLite, Streamlit

## Evidence
- 13 Coursera certificates incl. IBM DevOps Capstone, Containers
  (Docker/Kubernetes/OpenShift), Linux, Git/GitHub — listed on LinkedIn
- 3 merged pull requests to [Pakistan-EarthWatch](https://github.com/rafay-os/Pakistan-EarthWatch)
- NetPulse AI: 105 tests across simulator, storage, monitoring, anomaly detection
- KubeGitOps: CI green on main (lint, tests, Helm/Kustomize render, Trivy gate)

## Currently
- Closing the KubeGitOps loop on a local kind cluster
- NetPulse AI root-cause diagnosis (stage 6)
- WABI intent-classification baseline

## Contact
[LinkedIn](https://www.linkedin.com/in/abdullacaad) ·
[Portfolio](https://abdullacaad.github.io/saad-devops) ·
mabdullahsaadofficial@gmail.com
