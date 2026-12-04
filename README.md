<!-- ===== HEADER ===== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7B42BC,100:0078D4&height=190&section=header&text=Rishi%20Raj%20Yadav&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=DevOps%20%E2%80%A2%20Azure%20%E2%80%A2%20Terraform%20%E2%80%A2%20CI%2FCD&descAlignY=58&descSize=18"/>
</p>

<p align="center">
  <a href="https://github.com/staticnoise404">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=0078D4&center=true&vCenter=true&width=650&lines=%24+terraform+apply+-auto-approve+%F0%9F%9A%80;Turning+Azure+infrastructure+into+code;Pipelines+that+scan+before+they+ship+%F0%9F%94%90;If+it's+done+twice%2C+I+automate+it+%E2%9A%99%EF%B8%8F" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rishi-yadav-639802343"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:rajyadavbit@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=staticnoise404&style=for-the-badge&color=7B42BC&label=PROFILE+VIEWS"/>
</p>

---

### `$ whoami`

```yaml
name:        Rishi Raj Yadav
role:        DevOps Engineer
experience:  5 years
cloud:       Microsoft Azure
iac:         Terraform  # modules, remote state, multi-env
ci_cd:       Azure DevOps YAML pipelines, GitHub Actions
security:    [TFLint, tfsec, Trivy, Checkov]
currently:   building Sentinel-Grid, a hub-spoke Azure landing zone
open_to:     DevOps / Cloud Engineer roles
motto:       "If it's not in code, it doesn't exist."
```

---

### ⚙️ How I ship infrastructure

Every change I make to infrastructure goes through a pipeline like this one. Nothing gets to Azure without being linted, scanned and reviewed first.

```mermaid
flowchart LR
    A([👨‍💻 git push]) --> B[terraform init]
    B --> C[validate]
    C --> D[TFLint]
    D --> E[tfsec]
    E --> F[Trivy]
    F --> G[Checkov]
    G --> H[terraform plan]
    H --> I{✅ approval}
    I --> J([☁️ apply to Azure])

    style A fill:#24292e,color:#fff,stroke:#fff
    style D fill:#7B42BC,color:#fff
    style E fill:#7B42BC,color:#fff
    style F fill:#7B42BC,color:#fff
    style G fill:#7B42BC,color:#fff
    style I fill:#f0ad4e,color:#000
    style J fill:#0078D4,color:#fff
```

---

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=azure,terraform,githubactions,linux,ubuntu,bash,powershell,nginx,git,github,vscode&perline=11" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white"/>
  <img src="https://img.shields.io/badge/YAML_Pipelines-CB171E?style=flat-square&logo=yaml&logoColor=white"/>
  <img src="https://img.shields.io/badge/Checkov-5C4EE5?style=flat-square"/>
  <img src="https://img.shields.io/badge/tfsec-3B82F6?style=flat-square"/>
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white"/>
  <img src="https://img.shields.io/badge/TFLint-7B42BC?style=flat-square"/>
  <img src="https://img.shields.io/badge/App_Gateway-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
  <img src="https://img.shields.io/badge/Key_Vault-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
</p>

---

### 🏗️ Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### 🛡️ [Sentinel-Grid](https://github.com/staticnoise404/sentinel-grid)
A hub-spoke **Azure landing zone** built entirely in Terraform. It uses reusable modules, keeps remote state in Azure Blob, and has separate Dev and Prod environments, each deployed by a YAML pipeline.

`Terraform` `Azure` `Hub-Spoke` `Multi-env`

</td>
<td width="50%" valign="top">

#### 🔐 [terraform-secure-pipeline](https://github.com/staticnoise404/terraform-secure-pipeline)
A multi-stage YAML pipeline that runs **4 security scanners** before `plan`. Each stage can be switched on or off with a parameter.

`Azure DevOps` `Checkov` `Trivy` `tfsec`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌐 [azure-appgw-terraform](https://github.com/staticnoise404/azure-appgw-terraform)
Automates the setup of an **Azure Application Gateway**: listeners, backend pools, routing rules and health probes, all as code.

`Terraform` `App Gateway` `Networking`

</td>
<td width="50%" valign="top">

#### ⚖️ [nginx-load-balancer](https://github.com/staticnoise404/nginx-load-balancer)
A self-managed **Nginx load balancer** that spreads traffic across several backend VMs, with health checks and failover.

`Nginx` `Linux` `High Availability`

</td>
</tr>
</table>

---

### 📊 GitHub activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=staticnoise404&show_icons=true&hide_border=true&count_private=true&theme=tokyonight"/>
  <img height="170" src="https://streak-stats.demolab.com?user=staticnoise404&hide_border=true&theme=tokyonight"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=staticnoise404&theme=tokyo-night&hide_border=true&area=true"/>
</p>

<!-- Snake animation: needs the snake.yml workflow (see .github/workflows) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/staticnoise404/staticnoise404/output/github-contribution-grid-snake-dark.svg"/>
    <img alt="snake eating contributions" src="https://raw.githubusercontent.com/staticnoise404/staticnoise404/output/github-contribution-grid-snake.svg"/>
  </picture>
</p>

---

<details>
<summary><b>⚡ Fun facts</b> (click to expand)</summary>
<br>

- 🐧 My Linux lab runs on WSL on Windows
- 🔁 If I have to do something twice by hand, the third time it's a script
- 📚 I'm planning a DevOps learning site that takes people from beginner to advanced

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0078D4,100:7B42BC&height=110&section=footer"/>
</p>
