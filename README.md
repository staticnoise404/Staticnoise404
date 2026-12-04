<!-- ===== HEADER ===== -->
<p align="center">
  <img src="assets/header.svg" alt="Rishi Raj Yadav, Azure Cloud and DevOps Engineer" width="100%"/>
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

<p align="center">
  <img src="assets/pipeline.svg" alt="Animated CI/CD pipeline: trigger, validate, security gate, plan, deploy to dev, approval, deploy to prod, operate" width="100%"/>
</p>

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
<td valign="top">

#### 🛡️ [Sentinel Grid](https://github.com/staticnoise404/sentinel-grid) &nbsp; ![In Progress](https://img.shields.io/badge/status-in_progress-f0ad4e?style=flat-square)
Secure Azure network infrastructure, automated with Terraform. The architecture uses **hub-spoke networking**, Linux and Windows VMs, **Azure Firewall**, **Private Endpoints**, **WAF**, monitoring and governance.

`Terraform` `Azure` `Hub-Spoke` `Azure Firewall` `Private Endpoints` `WAF`

<p align="center">
  <img src="assets/architecture.svg" alt="Sentinel Grid architecture: hub-spoke network with Application Gateway WAF, Azure Firewall, Bastion, private VMs, Private Endpoint to Key Vault, monitoring and policy" width="100%"/>
</p>

<p align="center">
  <img src="assets/terminal.svg" alt="Animated terminal: terraform init, security scan, plan and apply for Sentinel Grid" width="85%"/>
</p>

</td>
</tr>
<tr>
<td valign="top">

#### ♻️ [CloudPurge](https://github.com/staticnoise404/cloud-purge)
A local-only Azure resource cleanup simulation using synthetic inventory, conservative assessment rules, human approval, grace periods and an SQLite audit trail. **No Azure connection and no real deletion.**

`Python` `CLI` `SQLite` `Approval workflow` `Safety-first automation`

```mermaid
flowchart LR
    A(["Sample inventory"]) --> B["Assess"]
    B --> C{"Human review"}
    C -->|Approve| D["Grace period"]
    C -->|Reject| E["Record rejection"]
    D --> F["Re-check evidence"]
    E --> G["Local audit"]
    F --> G
    classDef input fill:#10243a,stroke:#58a6ff,color:#e6edf3,stroke-width:2px
    classDef decision fill:#302711,stroke:#d29922,color:#e6edf3,stroke-width:2px
    classDef audit fill:#102b20,stroke:#3fb950,color:#e6edf3,stroke-width:2px
    class A input
    class B,C,D,F decision
    class E,G audit
```

<p align="center"><strong>SIMULATION ONLY · NO AZURE CONNECTION · NO DELETE EXECUTOR</strong></p>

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
  <img src="assets/footer.svg" alt="" width="100%"/>
</p>
