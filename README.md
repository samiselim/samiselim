# Hi, I'm Sami 👋

### I take AI apps from prototype to reliable production.

DevOps engineer working across **AWS, Docker, Kubernetes, Terraform, CI/CD and n8n**. You built something that works on a laptop or in a notebook. I make it deployable, secure, observable and cheap to run, so you can put it in front of real users.

---

## 🛠️ What I can do for you

**1. Ship your app to production on AWS**
Containerize the app and its workers, write the Terraform for the whole environment (network, compute on ECS / EKS / EC2, database, queues, storage, DNS), and hand it over as code you own.

**2. CI/CD and DevSecOps pipelines**
GitHub Actions or Jenkins pipelines that test, scan (SonarCloud, Snyk, Trivy), build and deploy on every change: GitOps with Argo CD, keyless AWS access with OIDC, approval gates before anything risky.

**3. Automation and data workflows**
Scheduled pipelines (Airflow on Kubernetes), n8n workflows that connect your tools and AI services, and housekeeping jobs that keep cloud bills under control.

---

## 📌 Featured projects

| Project | What it shows |
|---|---|
| [**Jenkins + Argo CD delivery platform on EKS**](https://github.com/samiselim/jenkins-argocd-eks-delivery-platform) | Terraform-built AWS (VPC, EKS, ECR), Ansible-configured Jenkins, Trivy image scans, GitOps deploys with Argo CD |
| [**3-tier app DevSecOps pipeline on EKS**](https://github.com/samiselim/3tier-app-devsecops-pipeline-eks) | SonarCloud + Snyk before every build, images to ECR, Terraform EKS + Load Balancer Controller, OIDC to AWS |
| [**Weather data pipeline: Airflow on Kubernetes**](https://github.com/samiselim/weather-data-pipeline-airflow-kubernetes) | Airflow KubernetesPodOperator + MongoDB on a self-managed RKE2 cluster, platform deployed with Terraform + Helm |
| [**AWS automation toolkit**](https://github.com/samiselim/aws-automation-toolkit) | Keyless (OIDC) GitHub Actions for AWS: Terraform provisioning, Ansible config, S3 migration, cost cleanup |
| [**Media processing infra: AWS & GCP**](https://github.com/samiselim/media-processing-infra-aws-gcp-terraform) | Same queue-driven platform in Terraform on ECS Fargate/SQS/RDS and Cloud Run/Pub/Sub/Cloud SQL, workers scale to zero |
| [**Employee leave app: AWS, Terraform & CI/CD**](https://github.com/samiselim/employee-leave-app-aws-terraform-cicd) | Full-stack app on EC2 + RDS + Route 53, Trivy-gated builds, one-click deploys, end-to-end smoke test in CI |

Also: [Online exam portal: Jenkins → Terraform → EKS](https://github.com/samiselim/online-exam-portal-jenkins-eks)

---

## 🧰 Toolbox

**Cloud:** AWS (EKS, ECS Fargate, EC2, RDS, S3, SQS, CloudFront, IAM/OIDC) · GCP (Cloud Run, Pub/Sub, Cloud SQL)
**IaC & config:** Terraform · Pulumi · Ansible · Helm
**Containers:** Docker · Kubernetes (EKS, RKE2) · Argo CD
**CI/CD & security:** GitHub Actions · Jenkins · Trivy · Snyk · SonarCloud
**Automation & data:** n8n · Apache Airflow · Python · Bash

---

📫 **Contact:** [samiselim75@gmail.com · [https://www.linkedin.com/in/sami-abdelaziz-selim-/] 
