<div align="center">

![Upendra Eemani — DevOps Engineer](https://capsule-render.vercel.app/api?type=waving&color=0:0b1220,55:1d4ed8,100:0891b2&height=200&section=header&text=Upendra%20Eemani&fontSize=42&fontColor=ffffff&desc=DevOps%20Engineer%20%C2%B7%20AWS%20%C2%B7%20Kubernetes%20%C2%B7%20Terraform&descSize=17&descAlignY=62&animation=fadeIn)

**DevOps engineer in Hyderabad, India.** I build CI/CD pipelines, provision AWS with Terraform, and run containerised workloads on EKS.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Upendra%20Eemani-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/upendraeemani20/)
[![AWS Certified](https://img.shields.io/badge/AWS-Certified%20Developer%20%E2%80%93%20Associate-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://www.credly.com/badges/4581daac-40d3-428c-894f-e9da9a9b62a8)

</div>

---

## What I've built

**[MedInvo](https://github.com/MedInvo)** is a pharma inventory application I took from `docker compose` on my laptop to AWS EKS. It lives in four repos.

| Stage | What's in it |
|---|---|
| **Infrastructure** | Terraform modules for VPC, ECR, IAM, EKS, RDS and the AWS Load Balancer Controller |
| **CI** | GitHub Actions: tests, Trivy image scans, build and push to Amazon ECR |
| **CD** | Argo CD watching a separate GitOps repo of Helm charts, with External Secrets Operator pulling credentials from AWS Secrets Manager |
| **Runtime** | Two FastAPI microservices and a React frontend on EKS, with Datadog watching pod CPU, memory, restarts and traffic |

Repos: [infra](https://github.com/MedInvo/infra) · [gitops](https://github.com/MedInvo/gitops) · [backend](https://github.com/MedInvo/backend) · [frontend](https://github.com/MedInvo/frontend)

It runs as a development environment with operator-triggered Argo CD sync. The point of the project was to wire every stage myself and be able to explain how each one fails, not to claim production scale.

## Hands-on labs

**[External Secrets Operator lab](https://github.com/Upendra2024/ESO-External_Secret_Operator-lab)** — IRSA, a ClusterSecretStore and an ExternalSecret pulling a secret from AWS Secrets Manager into a running pod, with the IAM trust chain written out step by step.

## Stack

<p>
<img src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker,githubactions,linux,git,jenkins,python,postgres,react&theme=dark" alt="AWS, Terraform, Kubernetes, Docker, GitHub Actions, Linux, Git, Jenkins, Python, PostgreSQL, React" />
</p>

AWS (EKS, ECR, IAM, VPC, RDS, Secrets Manager) · Terraform · Kubernetes and Helm · Argo CD · GitHub Actions and Jenkins · Docker · Python and FastAPI · Datadog · Trivy

## Certifications

- **AWS Certified Developer – Associate** (Dec 2026)
- **GitHub Actions** (Oct 2026)
- **AWS Certified Cloud Practitioner** (Apr 2025)

## GitHub, live

| Stats | Languages |
|---|---|
| <img src="https://github-readme-stats.vercel.app/api?username=Upendra2024&show_icons=true&hide_border=true&theme=tokyonight&rank_icon=github&cache_seconds=1800" alt="GitHub statistics" /> | <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Upendra2024&layout=compact&hide_border=true&theme=tokyonight&cache_seconds=1800&exclude_repo=React-hooks,react-props-concepts,react-typescript-props,react-conditional-rendering-list-keys-indexs,Form-handling-react,Higher-Order-Component-HOC-in-React,https-requests-in-class-Components-and-methods,Async-Actions-Redux,react-redux-basics,Styled-components,contact-app-with-crud-react,cap-stone-cart,Ecommerce,uxfactory_regular,monster-search,Next-Js-dashboard,Responsive-Pedia-Cards-Banner,Pediasure-Webpage-with-Bootstrap,Redux-Crud-Todo-App,MUi_Crud_React,Add-Business-web-page,Angular-Crud,JS-Course,GH_actions_demo_01,GH_actions_events_02,GH_actions_actions_03,GH_actions_actions_adv_03,GH_actions_var_exp_contexts,GH_actions_functions_05,GH_actions_workflow_inputs-06,GH_actons_outputs-07,GH-actions-cache-08,GH-actions-artifacts-08,GH-actions-matrix_strategy_09,GH-actions-environments-10,GH-actions-custom_actions-01,GH-actions-custom_actions-02" alt="Most used languages" /> |

<img src="./profile/streak.svg" alt="Contribution streak" />

## Currently working on

- AWS Certified DevOps Engineer – Professional
- Deeper Terraform and Kubernetes work: reusable modules, cluster upgrades, and health checks that fail loudly

---

<div align="center">
<sub>Open to AWS DevOps, Cloud Engineer, SRE and Platform Engineering roles. Best reached on <a href="https://www.linkedin.com/in/upendraeemani20/">LinkedIn</a>.</sub>
</div>
