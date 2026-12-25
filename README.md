<div align="center">
 
<img src="assets/banner.svg" alt="Fatima Haneef, DevOps and Cloud Engineer" width="100%">
 
<br>
 
[**Email**](mailto:fatimahaneef19@gmail.com) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/fatimahaneef-tech/) &nbsp;·&nbsp; [**Portfolio**](https://fatimahaneef-tech.netlify.app) &nbsp;·&nbsp; [**WhatsApp**](https://wa.me/923099053959)
 
<br>
 
<img src="assets/terminal.svg" alt="Terminal: kubectl rollout status deployment/fatima-haneef, successfully rolled out" width="100%">
 
</div>
 
<br>
 
## Snapshot
 
DevOps and cloud engineer with two years of hands-on production experience. I run containerized workloads on Kubernetes, ship infrastructure as code, and build the pipelines and observability that let teams release often without losing sleep. Mostly AWS, with Azure and GCP in the toolkit.
 
| **2 years** | **3 clouds** | **7 apps** | **−20%** | **−60%** |
|:---:|:---:|:---:|:---:|:---:|
| production DevOps | AWS · Azure · GCP | migrated, zero data loss | monthly AWS spend | manual deployment effort |
 
<br>
 
## Stack
 
| | |
|:--|:--|
| **Cloud** | `AWS` &nbsp;`EKS` `EC2` `VPC` `IAM` `ALB` `Route 53` `RDS` `S3` `ECR` &nbsp;·&nbsp; `Azure` `AKS` &nbsp;·&nbsp; `GCP` `GKE` |
| **Containers & Kubernetes** | `Docker` `Kubernetes` `Helm` `Karpenter` `KEDA` `HPA` `Argo Rollouts` `Kyverno` `NetworkPolicies` |
| **Infrastructure as Code** | `Terraform` `Ansible` `CloudFormation` |
| **CI/CD & GitOps** | `GitHub Actions` `GitLab CI` `Jenkins` `Azure DevOps` `Argo CD` |
| **Observability** | `Prometheus` `Grafana` `ELK` `CloudWatch` `Azure Monitor` `GCP Cloud Monitoring` `SLO monitoring` |
| **Security** | `Trivy` `SBOM` `Cosign` `mTLS` `PKI` `IAM` `Kubernetes RBAC` `Secrets management` `Least privilege` |
| **Languages & Systems** | `Python` `Bash` `Linux` `Nginx` `systemd` `Git` |
| **Practices** | `Platform Engineering` `GitOps` `DevSecOps` `FinOps` `SRE` `Incident response` `Root cause analysis` `Runbooks` `Zero-downtime releases` `Canary` `Blue-green` |
 
<br>
 
## Experience
 
**DevOps / Cloud Engineer** · CodingCops &nbsp;·&nbsp; *Apr 2026 to present*
 
- Run containerized microservices on AWS EKS with EC2, ALB, Auto Scaling and RDS, built for availability and scale.
- Provision AWS with Terraform (VPCs, subnets, IAM, security groups, load balancers) so every environment is repeatable.
- Own CI/CD in GitHub Actions and Jenkins: build, test, push to ECR, deploy to EKS. **Cut manual deployment effort by 60%.**
- Package applications as Helm charts, with Deployments, Services, Ingress, HPA, ConfigMaps and Secrets.
- Built Prometheus, Grafana and CloudWatch monitoring and alerting, which shortened time to detect production incidents.
- **Lowered monthly AWS spend by 20%** by right-sizing EC2, tuning auto scaling and removing idle resources and unattached volumes.
- Troubleshoot CrashLoopBackOff pods, failed rollouts, and network and DNS problems. Enforce least privilege with IAM roles, RBAC and security groups.
 
**Junior DevOps Engineer** · DevOps Studio PVT LTD &nbsp;·&nbsp; *Nov 2024 to Mar 2026*
 
- Kept multi-cloud Linux servers on AWS, Azure and GCP available and secure through patching, tuning and log analysis.
- Containerized legacy applications with Docker and moved them from standalone VMs to managed Kubernetes (EKS, AKS, GKE).
- Automated provisioning with Terraform and Ansible, **reducing environment setup from hours to minutes.**
- Built Jenkins and GitLab CI/CD pipelines from commit to tested image to deployment.
- Ran root cause analysis on production incidents and wrote runbooks so they don't repeat.
- Worked with developers on zero-downtime releases using rolling updates and blue-green deployments.
- Wrote Python and Bash automation for backups, log rotation and health checks.
 
**DevOps & Cloud Infrastructure Intern** · Cyberapt &nbsp;·&nbsp; *Jan 2025 to Mar 2025*
 
- **Migrated 7 production full-stack applications** from shared cPanel hosting to AWS EC2 with zero data loss.
- Hardened Nginx as a reverse proxy for every migrated application.
- Fixed a post-migration outage by tracing Nginx error logs back to an expired image-rendering plugin, without a rollback.
- Containerized open-source repositories to give an ML team reproducible datasets for LLM training.
 
<br>
 
## Selected work
 
| Project | What it is | Built with |
|:--|:--|:--|
| [**skyforge**](https://github.com/fatimahaneef-tech/skyforge-kubernetes-production-platform) | Production-grade EKS platform: GitOps delivery, secure image supply chain (Trivy, SBOM, Cosign, Kyverno), automated canary releases, three-layer autoscaling, SLO monitoring and zero-trust networking. | `Terraform` `Argo CD` `Argo Rollouts` `HPA` `KEDA` `Karpenter` `Prometheus` `Grafana` |
| [**certflow**](https://github.com/fatimahaneef-tech/certflow) | Internal PKI and certificate lifecycle platform: two-tier certificate authority, mTLS enforced on port 8443, and certificate expiry monitoring. | `step-ca` `Nginx` `Prometheus` `Python` |
| [**aws-eks-gitops-platform**](https://github.com/fatimahaneef-tech/aws-eks-gitops-platform) | Production-style EKS infrastructure provisioned with Terraform and delivered through Argo CD. | `Terraform` `EKS` `Argo CD` |
| [**aws-devops-terraform-flask-pipeline**](https://github.com/fatimahaneef-tech/aws-devops-terraform-flask-pipeline) | Flask application deployed on AWS with infrastructure managed in Terraform. | `Python` `Terraform` `AWS` |
| [**containerized-rest-api**](https://github.com/fatimahaneef-tech/containerized-rest-api) | Task management API with health checks, input validation and persistent storage. | `Node.js` `PostgreSQL` `Docker Compose` |
 
<br>
 
## How I work
 
```text
What failed?  →  Where?  →  Why?  →  How do I prove it?  →  Fix  →  How does it not happen again?
```
 
- A rollback is a decision, not a diagnosis.
- A release isn't done until the next failure would be caught by a check, an alert or a runbook.
- The best compliment a pipeline can get is that nobody talks about it.
 
<br>
 
## Writing
 
I write about the production lessons behind the tooling.
 
- Kubernetes autoscaling: why HPA, VPA and Karpenter should each own one axis and never fight over the same signal.
- Why a 502 during a "zero-downtime" release is rarely a Kubernetes bug, and what readiness probes have to do with it.
 
[Read on LinkedIn](https://www.linkedin.com/in/fatimahaneef-tech/recent-activity/all/)
 
<br>
 
## Training & education
 
- **CKA preparation course**, KodeKloud (Mumshad Mannambeth): cluster setup, workloads, networking, storage, security and troubleshooting.
- **AWS DevOps: Advanced Testing & CI/CD Automation Practices**, AWS Training & Certification.
- **AWS Cloud Practitioner Essentials**, AWS Training & Certification.
- **BS Computer Science**, Air University, 2021 to 2025.
 
<br>
 
## Let's talk
 
| | |
|:--|:--|
| **Email** | [fatimahaneef19@gmail.com](mailto:fatimahaneef19@gmail.com) |
| **WhatsApp** | [+92 309 9053959](https://wa.me/923099053959) |
| **LinkedIn** | [linkedin.com/in/fatimahaneef-tech](https://www.linkedin.com/in/fatimahaneef-tech/) |
| **Portfolio** | [fatimahaneef-tech.netlify.app](https://fatimahaneef-tech.netlify.app) |
| **Location** | Multan, Pakistan |
 
<br>
 
<div align="center">
<sub>Built with Markdown and two SVGs. No pods were harmed.</sub>
</div>
 
