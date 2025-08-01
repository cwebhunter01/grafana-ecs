 # 🚀 Deploy Grafana on AWS ECS Using Terraform (2025 Edition)

![Grafana ECS Architecture](./grafana-code.png)

Welcome to a fully automated infrastructure deployment of **Grafana** on **AWS ECS Fargate**, using **Terraform** for complete control, scalability, and reproducibility.

This project sets up a monitoring dashboard — not with manual clicks, but with code. 🧱

---

## 📊 What’s Inside?

- ✅ Terraform-based infrastructure
- ✅ Secure VPC with public subnet
- ✅ ECS Cluster running Fargate Task
- ✅ Grafana Docker container (public IP)
- ✅ IAM Execution Role
- ✅ Exposed port `3000` for Grafana access

---
## Pictoral Evidence

![Grafana dashboard](./grafana-dashboard.png)
![Grafana Login Page](./grafana-login-page.png)
![AWS-Grafana Page ](./aws-grafana-page.png)
## 🧠 Why This Matters

This project shows:
- How to run a containerized dashboard with zero server management
- How to automate infrastructure in a **repeatable** and **production-grade** way
- How DevOps principles (IaC + Observability) come alive in practice

---
## 📦 Setup

```bash
git clone https://github.com/your-username/grafana-on-ecs.git
cd grafana-on-ecs

terraform init
terraform apply
