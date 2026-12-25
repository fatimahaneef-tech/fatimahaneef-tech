<div align="center">
 
<img src="banner.svg" alt="Fatima Haneef, DevOps and Cloud Engineer" width="100%">
 
<br>
 
[**Email**](mailto:fatimahaneef19@gmail.com) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/fatimahaneef-tech/) &nbsp;·&nbsp; [**Portfolio**](https://fatimahaneef-tech.netlify.app) &nbsp;·&nbsp; [**WhatsApp**](https://wa.me/923099053959)
 
<br>
 
<img src="terminal.svg" alt="Terminal: kubectl rollout status deployment/fatima-haneef, successfully rolled out" width="100%">
 
</div>
 
<br>
 
## Snapshot
 
DevOps and cloud engineer with two years of hands-on production experience. I run containerized workloads on Kubernetes, ship infrastructure as code, and build the pipelines and observability that let teams release often without losing sleep. Mostly AWS, with Azure and GCP in the toolkit.
 
The short version of how I work: **make the system observable, make releases reversible, make the repeat work disappear.**
 
| **2 years** | **3 clouds** | **7 apps** | **−20%** | **−60%** |
|:---:|:---:|:---:|:---:|:---:|
| production DevOps | AWS · Azure · GCP | migrated, zero data loss | monthly AWS spend | manual deployment effort |
 
<br>
 
## What I can take off your plate
 
| When your team needs | I bring | Proof |
|:--|:--|:--|
| **Pipelines you can trust** | CI/CD that builds, tests, scans, pushes and deploys without anyone babysitting it | GitHub Actions, Jenkins and GitLab CI pipelines to EKS. Manual deployment effort down 60%. |
| **Infrastructure that is repeatable** | Terraform for VPCs, IAM, load balancers and clusters, so environments match every time | Environment setup cut from hours to minutes |
| **Kubernetes that behaves in production** | Deployments, probes, autoscaling, Helm, RBAC and network policy done properly | EKS, AKS and GKE workloads. Three-layer autoscaling in skyforge. |
| **A cloud bill that makes sense** | Right-sizing, autoscaling tuned to real load, and cleanup of idle resources | Monthly AWS spend down 20% |
| **Releases that don't cause incidents** | Rolling, blue-green and canary releases with health checks that mean something | Zero-downtime releases with developers |
| **Eyes on everything** | Metrics, logs, dashboards and alerts that point at the cause, not just the symptom | Prometheus, Grafana, ELK and CloudWatch |
| **Calm during an incident** | A repeatable way to find the root cause, then a runbook so it stays fixed | RCA and runbooks across multiple production incidents |
| **Infrastructure for AI teams** | Reproducible containerized environments for ML and LLM work | Containerized repos for an ML team's LLM training |
 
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
 
## How a release travels through my platforms
 
This is the delivery path that [skyforge](https://github.com/fatimahaneef-tech/skyforge-kubernetes-production-platform) is built around. The goal is that a bad release is stopped by metrics and policy, not by users.
 
```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#111A2E','primaryTextColor':'#F3EEE2','primaryBorderColor':'#C9A96E','lineColor':'#C9A96E','secondaryColor':'#0F1730','tertiaryColor':'#0F1730','fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'14px'}}}%%
flowchart LR
    A[Git push] --> B[GitHub Actions<br/>build and test]
    B --> C[Trivy scan<br/>SBOM and Cosign]
    C --> D[(Amazon ECR)]
    D --> E[Argo CD<br/>GitOps sync]
    E --> F[Argo Rollouts<br/>canary on EKS]
    F --> G{Prometheus<br/>SLO check}
    G -->|healthy| H[Promote to 100%]
    G -->|degraded| I[Hold or roll back]
```
 
<br>
 
## Case files
 
Short write-ups of problems I've worked through, in the order I think about them: symptom, cause, fix, lesson.
 
### 1. The migration that broke after cutover
 
| | |
|:--|:--|
| **Context** | Moving 7 production full-stack apps from shared cPanel hosting to AWS EC2 (Cyberapt). |
| **Symptom** | After cutover, one app failed in production. |
| **Tempting move** | Roll back and try again later. |
| **What I did instead** | Followed the Nginx error logs down from the web layer into the application layer. |
| **Root cause** | An expired image-rendering plugin. Not the server, not the migration. |
| **Result** | Fixed forward with no rollback. All 7 apps migrated with zero data loss. Every app got a functional test checklist before handoff. |
| **Lesson** | A rollback is a decision, not a diagnosis. It only hides a cause. |
 
### 2. Two autoscalers fighting over one signal
 
Pod autoscaling goes wrong when two controllers read the same metric. If VPA shrinks a Pod's CPU request, HPA sees a higher utilization percentage and adds more Pods, and the loop feeds itself.
 
My rule: every autoscaler owns exactly one axis.
 
```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#111A2E','primaryTextColor':'#F3EEE2','primaryBorderColor':'#C9A96E','lineColor':'#C9A96E','secondaryColor':'#0F1730','tertiaryColor':'#0F1730','fontFamily':'ui-monospace, SFMono-Regular, Menlo, monospace','fontSize':'14px'}}}%%
flowchart LR
    subgraph P1[Axis 1: replicas]
        A[HPA / KEDA<br/>scales on RPS or queue lag]
    end
    subgraph P2[Axis 2: pod shape]
        B[VPA<br/>recommend only]
    end
    subgraph P3[Axis 3: nodes]
        C[Karpenter<br/>reacts to pending Pods]
    end
    A --> B --> C
```
 
- **HPA or KEDA** scales replicas on business throughput (requests per second, queue depth), not on CPU alone.
- **VPA** stays in recommendation mode and informs sizing audits instead of rewriting live Pods.
- **Karpenter** provisions and consolidates nodes based on pending Pods.
 
### 3. The 502 during a "zero-downtime" release
 
A 502 in the middle of a rolling update is rarely a Kubernetes bug. It's usually one of two gaps:
 
- **On the way in:** a Pod is `Running` but not ready, and traffic reaches it anyway. The fix is a readiness probe that checks the app can actually serve a request, not just that the port is open.
- **On the way out:** a terminating Pod still receives requests for a moment. The fix is a short `preStop` delay plus graceful `SIGTERM` handling.
 
Zero downtime needs a clean entry and a clean exit.
 
### 4. Cutting the AWS bill without cutting reliability
 
Cloud cost work is mostly unglamorous. At CodingCops it came down to four steps, in this order:
 
1. **See it.** Find where the spend really sits.
2. **Right-size it.** Match EC2 sizes to real usage.
3. **Scale it.** Tune auto scaling so capacity follows demand.
4. **Clean it.** Remove idle resources and unattached volumes.
 
Result: monthly AWS spend down 20%.
 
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
- Manage backups and storage across S3 and Azure Blob Storage with versioning, lifecycle rules and scripted transfers.
 
**Junior DevOps Engineer** · DevOps Studio PVT LTD &nbsp;·&nbsp; *Nov 2024 to Mar 2026*
 
- Kept multi-cloud Linux servers on AWS, Azure and GCP available and secure through patching, tuning and log analysis.
- Containerized legacy applications with Docker and moved them from standalone VMs to managed Kubernetes (EKS, AKS, GKE).
- Automated provisioning with Terraform and Ansible, **reducing environment setup from hours to minutes.**
- Built Jenkins and GitLab CI/CD pipelines from commit to tested image to deployment.
- Built dashboards across ELK, CloudWatch, Azure Monitor and GCP Cloud Monitoring for alerting and faster troubleshooting.
- Configured Nginx reverse proxy, ALB, Route 53 and SSL/TLS for secure, highly available web applications.
- Ran root cause analysis on production incidents (resource exhaustion, misconfigured deployments, failed pipelines) and wrote runbooks so they don't repeat.
- Worked with developers on zero-downtime releases using rolling updates and blue-green deployments.
- Wrote Python and Bash automation for backups, log rotation, health checks and routine maintenance.
 
**DevOps & Cloud Infrastructure Intern** · Cyberapt &nbsp;·&nbsp; *Jan 2025 to Mar 2025*
 
- **Migrated 7 production full-stack applications** from shared cPanel hosting to AWS EC2 with zero data loss, covering planning, provisioning, testing and post-migration checks.
- Set up EC2 servers from scratch: runtime dependencies, strict file permissions, and secure transfer of application files and databases.
- Hardened Nginx as a reverse proxy and web server for every migrated application.
- Fixed a post-migration outage by tracing Nginx error logs back to an expired image-rendering plugin, without a rollback.
- Wrote and ran functional test checklists for each application before handoff.
- Containerized open-source repositories to give an ML team reproducible datasets for LLM training.
 
<br>
 
## Selected work
 
| Project | What it is | Built with |
|:--|:--|:--|
| [**skyforge**](https://github.com/fatimahaneef-tech/skyforge-kubernetes-production-platform) | Production-grade EKS platform: GitOps delivery, secure image supply chain, automated canary releases, three-layer autoscaling, SLO monitoring and zero-trust networking. | `Terraform` `Argo CD` `Argo Rollouts` `HPA` `KEDA` `Karpenter` `Prometheus` `Grafana` |
| [**certflow**](https://github.com/fatimahaneef-tech/certflow) | Internal PKI and certificate lifecycle platform: two-tier certificate authority, mTLS enforced on port 8443, and certificate expiry monitoring. | `step-ca` `Nginx` `Prometheus` `Python` |
| [**aws-eks-gitops-platform**](https://github.com/fatimahaneef-tech/aws-eks-gitops-platform) | Production-style EKS infrastructure provisioned with Terraform and delivered through Argo CD. | `Terraform` `EKS` `Argo CD` |
| [**aws-devops-terraform-flask-pipeline**](https://github.com/fatimahaneef-tech/aws-devops-terraform-flask-pipeline) | Flask application deployed on AWS with infrastructure managed in Terraform. | `Python` `Terraform` `AWS` |
| [**containerized-rest-api**](https://github.com/fatimahaneef-tech/containerized-rest-api) | Task management API with health checks, input validation and persistent storage. | `Node.js` `PostgreSQL` `Docker Compose` |
 
### Inside skyforge
 
| Layer | What it handles | Tools |
|:--|:--|:--|
| **Provision** | VPC, EKS cluster and supporting AWS infrastructure as code | `Terraform` |
| **Deliver** | Git-driven deployment and progressive canary releases | `GitHub Actions` `Argo CD` `Argo Rollouts` |
| **Secure** | Scanned, signed images and admission policy | `Trivy` `SBOM` `Cosign` `Kyverno` |
| **Scale** | Three layers: replicas, event-driven scaling and nodes | `HPA` `KEDA` `Karpenter` |
| **Observe** | Service level objectives, metrics and dashboards | `Prometheus` `Grafana` |
| **Isolate** | Zero-trust traffic rules between workloads | `NetworkPolicies` |
 
<br>
 
## Field notes
 
The checklists I actually keep open.
 
<details>
<summary><b>First ten minutes of a Kubernetes incident</b></summary>
 
<br>
 
```bash
# What is unhealthy right now?
kubectl get pods -A | grep -v Running
 
# What changed recently?
kubectl get events -A --sort-by=.lastTimestamp | tail -30
kubectl rollout history deployment/<name>
 
# Why is this Pod failing?
kubectl describe pod <pod>
kubectl logs <pod> --previous
 
# Is it a capacity problem?
kubectl top nodes
kubectl top pods -A --sort-by=memory | head
 
# Roll back only after you know why
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>
```
 
</details>
 
<details>
<summary><b>Zero-downtime release checklist</b></summary>
 
<br>
 
- Readiness probe checks that the app can serve a real request, not just that the port is open
- Liveness probe is separate from readiness and doesn't depend on downstream services
- `preStop` delay and graceful `SIGTERM` handling so terminating Pods drain cleanly
- `maxUnavailable` and `maxSurge` set deliberately for the rolling update
- PodDisruptionBudget in place for anything that must stay up
- Resource requests and limits set, so autoscaling has something real to act on
- A rollback path that has been tested, not assumed
 
</details>
 
<details>
<summary><b>Pipeline hygiene checklist</b></summary>
 
<br>
 
- Build, test and scan on every push, and fail the build on real findings
- Images are tagged immutably, signed, and shipped with an SBOM
- Secrets never live in the repository or the image
- Deploys are driven from Git, so the repo is the source of truth
- Every deploy has a health check and an owner who gets the alert
 
</details>
 
<br>
 
## Principles
 
```text
What failed?  →  Where?  →  Why?  →  How do I prove it?  →  Fix  →  How does it not happen again?
```
 
- A rollback is a decision, not a diagnosis.
- A release isn't done until the next failure would be caught by a check, an alert or a runbook.
- If I do something twice by hand, the third time it becomes a script.
- Every autoscaler owns one axis, and no two controllers read the same signal.
- Least privilege by default. Access is easy to grant later and hard to take back.
- The best compliment a pipeline can get is that nobody talks about it.
 
<br>
 
## Writing
 
I write about the production lessons behind the tooling.
 
- **Kubernetes autoscaling:** why HPA, VPA and Karpenter should each own one axis and never fight over the same signal.
- **Zero-downtime releases:** why a 502 during a rollout is rarely a Kubernetes bug, and what readiness probes have to do with it.
 
[Read on LinkedIn](https://www.linkedin.com/in/fatimahaneef-tech/recent-activity/all/)
 
<br>
 
## Currently sharpening
 
- Kubernetes networking and CKA preparation
- Cost-aware autoscaling with Karpenter
- Observability and SLO-driven releases
- Supply-chain security for container images
 
<br>
 
## Training & education
 
- **CKA preparation course**, KodeKloud (Mumshad Mannambeth): cluster setup, workloads, networking, storage, security and troubleshooting.
- **AWS DevOps: Advanced Testing & CI/CD Automation Practices**, AWS Training & Certification.
- **AWS Cloud Practitioner Essentials**, AWS Training & Certification.
- **BS Computer Science**, Air University, 2021 to 2025.
 
<br>
 
## Recruiter FAQ
 
<details>
<summary><b>Can you own pipelines and infrastructure end to end?</b></summary>
 
<br>
 
Yes. That's the job I've been doing: Terraform for the infrastructure, CI/CD for the path to production, monitoring for the feedback loop, and runbooks for the day something goes wrong.
 
</details>
 
<details>
<summary><b>What do you do when production breaks?</b></summary>
 
<br>
 
Find out what changed, read the logs, prove the cause, fix it, then write it down so the same problem doesn't come back. I only roll back when I understand why.
 
</details>
 
<details>
<summary><b>What kind of work do you enjoy most?</b></summary>
 
<br>
 
Platform work: making deployments safe and boring so developers can ship faster, and making the cloud bill smaller while I'm at it.
 
</details>
 
<details>
<summary><b>What's your favourite kind of deployment?</b></summary>
 
<br>
 
The boring kind.
 
</details>
 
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
 
