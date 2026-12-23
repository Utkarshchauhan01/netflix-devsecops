# 🎬 Netflix Clone: End-to-End DevSecOps on AWS

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20EKS-orange) ![Jenkins](https://img.shields.io/badge/CI-Jenkins-red) ![ArgoCD](https://img.shields.io/badge/CD-Argo%20CD-blue) ![Docker](https://img.shields.io/badge/Container-Docker-2496ED) ![Security](https://img.shields.io/badge/Security-SonarQube%20%7C%20Trivy%20%7C%20OWASP-green)

A React + TypeScript Netflix clone (TMDB API), built, scanned, containerised, deployed and monitored on AWS.

## 📌 Architecture

```mermaid
flowchart LR
    Dev[Developer] --> GH[GitHub]
    GH --> J[Jenkins]
    J --> S[SonarQube]
    J --> O[OWASP + Trivy]
    J --> DH[Docker Hub]
    DH --> C[EC2 container :8081]
    GH --> A[Argo CD]
    A --> K[Amazon EKS :30007]
    DH --> K
    P[Prometheus] --> J
    P --> K
    G[Grafana] --> P
```

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| App | React, TypeScript, Vite |
| Cloud | AWS EC2, EKS (ap-south-1) |
| CI/CD | Jenkins, Argo CD |
| Containers | Docker, Docker Hub, Kubernetes |
| Security | SonarQube, OWASP Dependency-Check, Trivy |
| Monitoring | Prometheus, Node Exporter, Grafana |

## 🚀 Phase 1: Run with Docker

Launch an Ubuntu EC2 instance (t2.large, 25 GB), then:

```bash
sudo apt update && sudo apt install -y docker.io git
sudo usermod -aG docker $USER && newgrp docker
git clone https://github.com/Utkarshchauhan01/netflix-devsecops.git
cd netflix-devsecops
docker build --build-arg TMDB_V3_API_KEY=<your-key> -t netflix .
docker run -d --name netflix -p 8081:80 netflix
```

Get a free API key from [TMDB](https://www.themoviedb.org/) → Settings → API. Open `http://<ec2-ip>:8081`.

## 🔐 Phase 2: Security Scans

```bash
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
trivy fs .
trivy image netflix
```

## ⚙️ Phase 3: Jenkins CI/CD

The full pipeline is in [`Jenkinsfile`](Jenkinsfile).

**Plugins:** Eclipse Temurin, NodeJS, SonarQube Scanner, OWASP Dependency-Check, Docker Pipeline

**Tools:** `jdk17`, `node16`, `sonar-scanner`, `DP-Check`

**Credentials:** `Sonar-token`, `docker`, `nvd-api-key`, `tmdb-api-key`

| # | Stage | Purpose |
|---|---|---|
| 1 | Clean and checkout | Fresh copy of the code |
| 2 | SonarQube and quality gate | Code quality report |
| 3 | Install dependencies | `npm install` |
| 4 | OWASP and Trivy FS | Dependency and file scan |
| 5 | Docker build and push | Publish image to Docker Hub |
| 6 | Trivy image | Image vulnerability report |
| 7 | Deploy | Replace the running container |

Scan stages currently report findings; they do not block the build.

## ☸️ Phase 4: EKS and Argo CD

1. Create an EKS cluster with 2 × t3.medium nodes.
2. Install Argo CD and expose `argocd-server`.
3. Create an app: this repo, path `Kubernetes`, automatic sync.
4. Open port 30007 and visit `http://<node-ip>:30007`.

## 📊 Phase 5: Monitoring

A separate server runs Prometheus (9090) and Grafana (3000).

- Targets: Node Exporter (9100), Jenkins (`/prometheus`), EKS nodes
- Dashboards: `1860` (Node Exporter), `9964` (Jenkins)

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Argo CD app Degraded | Single node hit its pod limit | Scaled node group to 2 |
| Port 8081 already allocated | Old unnamed container | Named container, removed before deploy |
| Prometheus target timeout | Port 9100 blocked | Security group rule for the Prometheus IP |
| Docker permission denied | Jenkins not in `docker` group | `sudo usermod -aG docker jenkins` and restart |

## 🧹 Cleanup

Delete the Argo CD load balancer, node group, EKS cluster, EC2 instances and Elastic IPs.

## 🙏 Credit

Based on [N4si/DevSecOps-Project](https://github.com/N4si/DevSecOps-Project). My changes: Node 20 in the Dockerfile, my own Docker Hub image, and the fixes above.

**Author:** [Utkarsh](https://github.com/Utkarshchauhan01)
