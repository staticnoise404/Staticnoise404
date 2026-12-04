<!-- ===== HEADER ===== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7B42BC,100:0078D4&height=190&section=header&text=Rishi%20Raj%20Yadav&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Azure%20Cloud%20%26%20DevOps%20Engineer&descAlignY=58&descSize=18"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=0078D4&center=true&vCenter=true&width=650&lines=%24+terraform+apply+%F0%9F%9A%80;Azure+infrastructure+as+code;Secure+by+design+%F0%9F%94%90;Validate+before+you+deploy+%E2%9C%85;If+it's+done+twice%2C+I+automate+it+%E2%9A%99%EF%B8%8F" alt="Typing SVG"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rishi-yadav-639802343"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:rajyadavbit@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://github.com/staticnoise404"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=staticnoise404&style=for-the-badge&color=7B42BC&label=PROFILE+VIEWS"/>
</p>

---

### `$ whoami`

```yaml
name:        Rishi Raj Yadav
role:        Azure Cloud & DevOps Engineer
cloud:       Microsoft Azure
iac:         Terraform
ci_cd:       Azure DevOps YAML pipelines
focus:       [secure networking, private connectivity, governance, automation]
currently:   building Sentinel Grid, secure Azure infrastructure automation
open_to:     Azure Cloud / DevOps Engineer roles
motto:       "If it's not in code, it doesn't exist."
```

### 🚀 About me

- ☁️ I build and manage **Microsoft Azure** cloud infrastructure
- 🏗️ I write infrastructure as code in **Terraform**: modular, repeatable and version-controlled
- ⚙️ I build CI/CD with **Azure DevOps YAML pipelines** that validate every change before it's deployed
- 🔐 I design for security: private connectivity, network segmentation, identity and governance
- 🖥️ I work across Linux and Windows servers, Azure networking and infrastructure automation

---

### ⚙️ How I ship infrastructure

Every change is code-reviewed, tested, scanned and approved before it touches Azure. The pipeline does the work; I just open a pull request.

➡️ **See the real workflows:** [`terraform.yml`](https://github.com/staticnoise404/sentinel-grid/blob/main/.github/workflows/terraform.yml) · [`drift.yml`](https://github.com/staticnoise404/sentinel-grid/blob/main/.github/workflows/drift.yml)

```mermaid
flowchart LR
    subgraph T["⚡ Trigger"]
        direction TB
        PR([🔀 Pull request])
        PUSH([👨‍💻 Push to main])
    end

    subgraph CI["🧪 Build & validate"]
        direction TB
        INIT["terraform init<br/><sub>🔒 remote state · Azure Blob</sub>"]
        FMT["terraform fmt<br/>+ validate"]
        INIT --> FMT
    end

    subgraph SEC["🔐 Security gate · parallel"]
        direction TB
        TFLINT[TFLint]
        TFSEC[tfsec]
        TRIVY[Trivy]
        CHECKOV[Checkov]
    end

    subgraph PL["📋 Plan"]
        direction TB
        PLAN["terraform plan<br/><sub>saved as artifact</sub>"]
        PRC["💬 plan posted<br/>to the PR"]
        PLAN --> PRC
    end

    subgraph CD["🚀 Deploy"]
        direction TB
        DEV["☁️ Apply → Dev<br/><sub>automatic</sub>"]
        GATE{"✅ Approval"}
        PROD["☁️ Apply → Prod<br/><sub>same saved plan</sub>"]
        DEV --> GATE --> PROD
    end

    subgraph OPS["📈 Operate"]
        direction TB
        MON["Azure Monitor<br/>+ Log Analytics"]
        CRON(["⏰ Nightly"])
        DRIFT["🔍 Drift detection"]
        ALERT["🔔 GitHub issue<br/><sub>auto-opened</sub>"]
        CRON --> DRIFT --> ALERT
    end

    KV[("🔑 Key Vault")]

    T ==> CI ==> SEC ==> PL ==> CD ==> OPS
    KV -. secrets at runtime .-> CD

    classDef trigger fill:#24292e,color:#fff,stroke:#fff
    classDef sec fill:#7B42BC,color:#fff,stroke:#5a2d91
    classDef deploy fill:#0078D4,color:#fff,stroke:#005a9e
    classDef gate fill:#f0ad4e,color:#000,stroke:#c98a2e
    classDef ops fill:#2ea043,color:#fff,stroke:#1f7a30
    class PR,PUSH,CRON trigger
    class TFLINT,TFSEC,TRIVY,CHECKOV sec
    class DEV,PROD deploy
    class GATE gate
    class MON,DRIFT,ALERT ops
```

| Stage | What's automated |
|---|---|
| ⚡ **Trigger** | Pull requests and pushes start the pipeline, and a nightly run checks for drift |
| 🧪 **CI** | Formatting, syntax and provider checks run on every commit, with state locked in Azure Blob |
| 🔐 **Security gate** | Four scanners run in parallel; the build fails on any high-severity finding |
| 📋 **Plan** | The plan is saved and reused at apply time, so what's reviewed is exactly what's deployed |
| 🚀 **Deploy** | Dev deploys automatically; Prod deploys only after a manual approval |
| 🔑 **Secrets** | Pulled from Key Vault at runtime and never stored in code |
| 📈 **Operate** | Monitoring after the deploy, plus a nightly drift check that opens a GitHub issue when someone changes something by hand in the portal |

---

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=azure,terraform,linux,ubuntu,windows,bash,powershell,git,github,vscode&perline=10" />
</p>

| Area | Technologies |
|---|---|
| **Cloud** | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) |
| **Infrastructure as code** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) |
| **CI/CD** | ![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white) ![YAML](https://img.shields.io/badge/YAML_Pipelines-CB171E?style=flat-square&logo=yaml&logoColor=white) |
| **Azure networking** | VNets · Subnets · NSGs · VNet Peering · Private Endpoints |
| **Azure security** | Key Vault · Managed Identity · Azure Firewall · Azure Policy · Bastion |
| **Compute & infrastructure** | Linux VMs · Windows VMs · Application Gateway · Load Balancer |
| **Monitoring** | Azure Monitor · Log Analytics |
| **Operating systems** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white) |
| **Scripting & version control** | ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

### 🏗️ Featured projects

<table>
<tr>
<td colspan="2" valign="top">

#### 🛡️ [Sentinel Grid](https://github.com/staticnoise404/sentinel-grid) &nbsp; ![In Progress](https://img.shields.io/badge/status-in_progress-f0ad4e?style=flat-square)
Secure Azure network infrastructure, automated with Terraform. The architecture uses **hub-spoke networking**, Linux and Windows VMs, **Azure Firewall**, **Private Endpoints**, **WAF**, monitoring and governance.

`Terraform` `Azure` `Hub-Spoke` `Azure Firewall` `Private Endpoints` `WAF`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📦 [Terraform RG Addition](https://github.com/staticnoise404/terraform-RG-addition) &nbsp; ![Complete](https://img.shields.io/badge/status-complete-2ea043?style=flat-square)
Provisions Azure Resource Groups with Terraform, using variables so the setup can be reused across environments.

`Terraform` `Azure` `Resource Groups`

</td>
<td width="50%" valign="top">

#### 🔁 [CI/CD Pipeline](https://github.com/staticnoise404/CICD_pipeline_Practice_22) &nbsp; ![Complete](https://img.shields.io/badge/status-complete-2ea043?style=flat-square)
An automated CI/CD pipeline for Terraform that runs init, validate and plan on every change before it reaches Azure.

`Terraform` `CI/CD` `YAML`

</td>
</tr>
</table>

---

### 🧭 Engineering approach

| | |
|---|---|
| 🏗️ **Infrastructure as code** | Every resource is defined in Terraform, so it can be rebuilt the same way every time |
| 🔐 **Security first** | Network controls, managed identities and private connectivity from day one |
| ⚙️ **Automation** | No repeated manual work: if it's done twice, it gets automated |
| ✅ **Controlled deployments** | Validate, scan and plan before anything is applied |
| 📝 **Documentation** | Architecture and design decisions are written down in each repo |

---

### 📊 GitHub activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=staticnoise404&show_icons=true&hide_border=true&count_private=true&theme=tokyonight"/>
  <img height="170" src="https://streak-stats.demolab.com?user=staticnoise404&hide_border=true&theme=tokyonight"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=staticnoise404&theme=tokyo-night&hide_border=true&area=true"/>
</p>

<!-- Snake animation: needs .github/workflows/snake.yml in this repo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/staticnoise404/staticnoise404/output/github-contribution-grid-snake-dark.svg"/>
    <img alt="snake eating contributions" src="https://raw.githubusercontent.com/staticnoise404/staticnoise404/output/github-contribution-grid-snake.svg"/>
  </picture>
</p>

<p align="center"><i>Building secure cloud infrastructure · Automating with code · Learning by engineering</i></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0078D4,100:7B42BC&height=110&section=footer"/>
</p>
