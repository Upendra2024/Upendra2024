<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:05070d,55:4a0d0d,100:9b1c1c&height=230&section=header&text=UPENDRA%20EEMANI&fontSize=52&fontColor=ffc93c&desc=DevOps%20Engineer%20%C2%B7%20AWS%20%C2%B7%20Kubernetes%20%C2%B7%20Terraform&descSize=18&descAlignY=66&animation=fadeIn" alt="Upendra Eemani, DevOps engineer" />

<p>
  <img src="https://static.wikia.nocookie.net/marvelcinematicuniverse/images/9/9d/Iron_Man_Infobox.jpg/revision/latest/scale-to-width-down/300" height="150" alt="Iron Man" />
  <img src="https://static.wikia.nocookie.net/marvelcinematicuniverse/images/b/b7/Steve_Rogers_Infobox.jpg/revision/latest/scale-to-width-down/300" height="150" alt="Captain America" />
  <img src="https://static.wikia.nocookie.net/marvelcinematicuniverse/images/2/2b/Thor_Infobox.jpg/revision/latest/scale-to-width-down/300" height="150" alt="Thor" />
  <img src="https://static.wikia.nocookie.net/marvelcinematicuniverse/images/2/29/Hulk_Infobox.jpg/revision/latest/scale-to-width-down/300" height="150" alt="Hulk" />
  <img src="https://static.wikia.nocookie.net/marvelcinematicuniverse/images/7/72/Natasha_Romanoff_Infobox.jpg/revision/latest/scale-to-width-down/300" height="150" alt="Black Widow" />
  <img src="https://static.wikia.nocookie.net/marvelcinematicuniverse/images/5/5b/Hawkeye_Infobox.jpg/revision/latest/scale-to-width-down/300" height="150" alt="Hawkeye" />
</p>

### I take the pieces a team already has, and assemble them into something that ships.

**DevOps engineer in Hyderabad.** Pipelines, infrastructure as code, and the alarms that tell you the truth at 2am.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Upendra%20Eemani-05070d?style=for-the-badge&logo=linkedin&logoColor=ffc93c)](https://www.linkedin.com/in/upendraeemani20/)
[![AWS Certified](https://img.shields.io/badge/AWS%20Certified-Developer%20%E2%80%93%20Associate-9b1c1c?style=for-the-badge&logo=amazonaws&logoColor=ffc93c)](https://www.credly.com/badges/4581daac-40d3-428c-894f-e9da9a9b62a8)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070d,50:9b1c1c,100:ffc93c&height=5" alt="" />

## What I've built

**[MedInvo](https://github.com/MedInvo)** is a pharma inventory application I took from `docker compose` on my laptop to AWS EKS. Four repos, one build, and each stage has to assemble cleanly before the next one counts.

| Stage | What's in it |
|:--|:--|
| **Infrastructure** | Terraform modules for VPC, ECR, IAM, EKS, RDS and the AWS Load Balancer Controller |
| **CI** | GitHub Actions: tests, Trivy image scans, build and push to Amazon ECR |
| **CD** | Argo CD watching a separate GitOps repo of Helm charts, with External Secrets Operator pulling credentials from AWS Secrets Manager |
| **Runtime** | Two FastAPI microservices and a React frontend on EKS, with Datadog watching pod CPU, memory, restarts and traffic |

[`infra`](https://github.com/MedInvo/infra) · [`gitops`](https://github.com/MedInvo/gitops) · [`backend`](https://github.com/MedInvo/backend) · [`frontend`](https://github.com/MedInvo/frontend)

It runs as a development environment with operator-triggered Argo CD sync. The point was to wire every stage myself and be able to explain how each one fails, not to claim production scale.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070d,50:9b1c1c,100:ffc93c&height=5" alt="" />

## Hands-on labs

**[External Secrets Operator lab](https://github.com/Upendra2024/ESO-External_Secret_Operator-lab)** — IRSA, a ClusterSecretStore and an ExternalSecret pulling a secret from AWS Secrets Manager into a running pod, with the IAM trust chain written out step by step.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070d,50:9b1c1c,100:ffc93c&height=5" alt="" />

## Stack

<p>
<img src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker,githubactions,linux,git,jenkins,python,postgres,react" alt="AWS, Terraform, Kubernetes, Docker, GitHub Actions, Linux, Git, Jenkins, Python, PostgreSQL, React" />
</p>

AWS (EKS, ECR, IAM, VPC, RDS, Secrets Manager) · Terraform · Kubernetes and Helm · Argo CD · GitHub Actions and Jenkins · Docker · Python and FastAPI · Datadog · Trivy

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070d,50:9b1c1c,100:ffc93c&height=5" alt="" />

## Certifications

- **AWS Certified Developer – Associate** (Dec 2026)
- **GitHub Actions** (Oct 2026)
- **AWS Certified Cloud Practitioner** (Apr 2025)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070d,50:9b1c1c,100:ffc93c&height=5" alt="" />

## GitHub, live

| Stats | Languages |
|:--|:--|
| <img src="https://github-readme-stats.vercel.app/api?username=Upendra2024&show_icons=true&hide_border=true&theme=tokyonight&rank_icon=github&cache_seconds=1800" alt="GitHub statistics" /> | <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Upendra2024&layout=compact&hide_border=true&theme=tokyonight&cache_seconds=1800&exclude_repo=React-hooks,react-props-concepts,react-typescript-props,react-conditional-rendering-list-keys-indexs,Form-handling-react,Higher-Order-Component-HOC-in-React,https-requests-in-class-Components-and-methods,Async-Actions-Redux,react-redux-basics,Styled-components,contact-app-with-crud-react,cap-stone-cart,Ecommerce,uxfactory_regular,monster-search,Next-Js-dashboard,Responsive-Pedia-Cards-Banner,Pediasure-Webpage-with-Bootstrap,Redux-Crud-Todo-App,MUi_Crud_React,Add-Business-web-page,Angular-Crud,JS-Course,GH_actions_demo_01,GH_actions_events_02,GH_actions_actions_03,GH_actions_actions_adv_03,GH_actions_var_exp_contexts,GH_actions_functions_05,GH_actions_workflow_inputs-06,GH_actons_outputs-07,GH-actions-cache-08,GH-actions-artifacts-08,GH-actions-matrix_strategy_09,GH-actions-environments-10,GH-actions-custom_actions-01,GH-actions-custom_actions-02" alt="Most used languages" /> |

<img src="./profile/streak.svg" alt="Contribution streak" />

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070d,50:9b1c1c,100:ffc93c&height=5" alt="" />

## Currently working on

- AWS Certified DevOps Engineer – Professional
- Deeper Terraform and Kubernetes work: reusable modules, cluster upgrades, and health checks that fail loudly

---

<div align="center">

**Assemble. Automate. Observe.**

<sub>Open to AWS DevOps, Cloud Engineer, SRE and Platform Engineering roles. Best reached on <a href="https://www.linkedin.com/in/upendraeemani20/">LinkedIn</a>.</sub>

</div>
