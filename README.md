# 🔄 CI/CD Pipeline

Self-hosted CI/CD pipeline using GitLab CE and GitHub Actions
for automated testing and deployment of applications to the home lab.

## 🖥️ Infrastructure

| Role | Device | Specs |
|---|---|---|
| Server | ASUS ROG Strix | Intel i7 · 16GB RAM · 256GB SSD + 1TB HDD |
| Workstation | ASUS Professional | AMD Ryzen 9 · 32GB RAM |

## 🛠️ Stack

- **CI/CD:** GitLab CE + GitHub Actions
- **Containerization:** Docker
- **Orchestration:** K3s (Kubernetes)
- **Version Control:** Git + GitHub
- **Notifications:** Email / Webhook alerts on pipeline failure

## ✅ Roadmap

- [ ] GitLab CE self-hosted installation
- [ ] GitLab Runner configuration
- [ ] First pipeline — build and test a Python app
- [ ] Docker image build and push to registry
- [ ] Automatic deployment to K3s on push
- [ ] Pipeline failure notifications
- [ ] GitHub Actions integration for public repositories
- [ ] Staging vs production environment separation

## 📐 Architecture

*Diagram coming soon*

## 📚 Documentation

Each step is documented as it is completed.
Pipeline configuration files and scripts are included in this repository.
