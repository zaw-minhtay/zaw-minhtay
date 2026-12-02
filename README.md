# Hi, I'm Zaw Min Htay 👋

Cloud & platform engineer in Tokyo with about 9 years in infrastructure, from large-scale
data center networking to AWS cloud platforms, Kubernetes, and CI/CD automation. I design
and build cloud platforms for financial, construction, and corporate clients across AWS, Azure, and IBM Cloud.

## What I do

| Area | Experience |
|---|---|
| ☁️ AWS platforms | ECS Fargate, EKS, ROSA / OpenShift, Aurora, private (closed-network) designs with VPC, PrivateLink, and Route 53 |
| 🏗️ Infrastructure as Code | Terraform for multi-environment (dev / stg / prd) platforms, CloudFormation |
| 🔄 CI/CD & GitOps | GitHub Actions, GitLab CI, Argo CD, CodePipeline / CodeBuild |
| 🔐 Supply-chain security | Container image signing and verification with Cosign + KMS |
| 🌐 Networking | Cisco ACI / SDN, BGP, IS-IS, VXLAN, Site-to-site VPN (Azure) |
| 📈 Reliability | High-availability design, monitoring and alert-noise reduction, DR |
| 🐍 Automation | Python, Bash |

## Highlights

- **Current:** designing and building a highly available Kubernetes platform on ROSA
  (multi-AZ) with GitOps deployments using GitHub Actions + Argo CD, for a financial-services
  client
- Designed and built the infrastructure for a bank's internal platform on a closed network:
  19 containers on ECS Fargate, Terraform across 3 environments, and a CI/CD pipeline with
  signed container images
- Operated a large-scale Cisco ACI data center network for a mobile carrier serving tens of
  millions of users, handling 200+ incidents and writing Python / Bash scripts to automate
  APIC configuration changes
- Migrated 50+ systems of an airline's private cloud, including top-SLA systems, without incident

## Currently

- 🔐 Studying for **AWS Certified Security – Specialty**

## Certifications

| Certification | Year |
|---|---|
| Microsoft Certified: Azure Administrator Associate (AZ-104) | 2026 |
| AWS Certified Advanced Networking – Specialty | 2026 |
| Certified Kubernetes Administrator (CKA) | 2024 |
| AWS Certified Solutions Architect – Professional | 2024 |
| Cisco Certified Specialist – Enterprise Core | 2023 |
| AWS Certified Solutions Architect – Associate | 2021 |
| AWS Certified Cloud Practitioner | 2021 |
| Cisco Certified Network Associate (Security) | 2020 |
| Cisco Certified Network Associate (Routing and Switching) | 2017 |

## Languages

Burmese (native) · Japanese (JLPT N1) · English (TOEIC L&R 785)

## Projects

Built in [cloud-infra-labs](https://github.com/zaw-minhtay/cloud-infra-labs), each with an architecture design and a step-by-step lab:

| Project | What it does | Tools |
|---|---|---|
| **GitOps Platform on EKS with Image Scanning and Signing**<br>[Lab](https://github.com/zaw-minhtay/cloud-infra-labs/tree/main/labs/kubernetes/01-eks-gitops-image-scanning-signing) · [Architecture](https://github.com/zaw-minhtay/cloud-infra-labs/tree/main/architectures/03-eks-gitops-image-scanning-signing) | Private EKS platform across 2 AZs, designed so that only images that pass a vulnerability scan are released, and only signed images can run. Argo CD deploys from a separate Git repo ([app](https://github.com/zaw-minhtay/sample-web-app) · [GitOps config](https://github.com/zaw-minhtay/eks-platform-gitops)). *In progress: code written, full AWS run still to come* | Terraform, EKS, Argo CD, OPA Gatekeeper, Ratify, Amazon Inspector, AWS Signer, GitHub Actions |
| **ECS Fargate Service behind an ALB with CodePipeline**<br>[Lab](https://github.com/zaw-minhtay/cloud-infra-labs/tree/main/labs/aws/01-ecs-fargate-alb-codepipeline) · [Architecture](https://github.com/zaw-minhtay/cloud-infra-labs/tree/main/architectures/02-ecs-fargate-alb-codepipeline) | Highly available Java API with one task in each of 2 AZs and Aurora MySQL. Tasks and database sit in private subnets with no internet route. Every push to main deploys through CodePipeline | Terraform, ECS Fargate, ALB, Aurora MySQL, CodePipeline, CodeBuild |
| **GitOps Pipeline with GitHub Actions and Argo CD on Local Kubernetes**<br>[Lab](https://github.com/zaw-minhtay/cloud-infra-labs/tree/main/labs/ci-cd/01-gitops-github-actions-argocd) · [Architecture](https://github.com/zaw-minhtay/cloud-infra-labs/tree/main/architectures/01-gitops-github-actions-argocd) | Every push is tested, built for arm64 and amd64, and deployed by Argo CD. Manual changes are reverted automatically (self-heal), and rollback is a `git revert` | GitHub Actions, GHCR, Argo CD, Kubernetes (kind), Kustomize |

Also: [az104-study-guide](https://github.com/zaw-minhtay/az104-study-guide), an interactive AZ-104 practice-question app with explanations.

## Outside work

✈️ Travelling · ⚽ Football
