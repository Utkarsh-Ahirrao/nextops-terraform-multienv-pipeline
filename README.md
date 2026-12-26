# 🏗️ NextOps Infrastructure: Multi-Environment Terraform Pipeline

> Provision Azure infrastructure for **DEV**, **QA** and **PROD** from a single reusable **Azure DevOps multi-stage pipeline**, with a choice to **plan** or **apply**.

![Terraform](https://img.shields.io/badge/Terraform-1.17.2-7B42BC)
![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4)
![Azure DevOps](https://img.shields.io/badge/CI%2FCD-Azure%20Pipelines-0078D7)

---

## ✨ Highlights

- 🌍 **One pipeline, three environments:** DEV, QA and PROD
- 🎛️ **Run-time selection** of environment and action
- 🛡️ **Safe defaults:** QA and `plan` are preselected
- 🗂️ **Isolated state:** a separate state file per environment
- ☁️ **Remote backend** on Azure Blob Storage
- 🔐 **Secure authentication** through an Azure DevOps service connection
- ✋ **Controlled execution:** runs are started manually
- 📌 **Pinned Terraform version** for consistency

---

## 🗺️ Pipeline Flow

```mermaid
flowchart TD
    A[▶️ Run pipeline] --> B[🎛️ Select Environment and Stage]
    B --> C[🧰 Install Terraform]
    C --> D[🔌 terraform init]
    D --> E[✅ terraform validate]
    E --> F[📋 terraform plan]
    F --> G{Stage = apply?}
    G -- No --> H[🏁 Finish with the plan]
    G -- Yes --> I[🔌 terraform init]
    I --> J[🚀 terraform apply]
    J --> K[☁️ Azure resources ready]
```

---

## 📚 Basic Concepts

### 🏗️ Infrastructure as Code (IaC)
Cloud resources are described in code instead of being created by hand. This makes setups repeatable, reviewable and version controlled.

### 🟣 Terraform
An IaC tool that reads `.tf` files and creates or updates cloud resources to match them.

| Command | What it does |
|---|---|
| `init` | Prepares the folder: downloads providers and connects to the backend |
| `validate` | Checks that the configuration is syntactically valid and consistent |
| `plan` | Previews what will be added, changed or destroyed |
| `apply` | Makes the changes in Azure |

### 🗃️ State File
Terraform records what it manages in a **state file**. Here it is stored remotely in **Azure Blob Storage**, so it is kept outside the build agent and can be shared safely.

| Environment | State file |
|---|---|
| DEV | `nextops-dev.tfstate` |
| QA | `nextops-qa.tfstate` |
| PROD | `nextops-prod.tfstate` |

### 🔁 Azure DevOps Multi-Stage Pipeline
| Term | Meaning |
|---|---|
| **Stage** | A major phase, such as Plan or Apply |
| **Job** | A set of steps that runs on one agent |
| **Task / Step** | A single action, such as `terraform init` |
| **Agent pool** | The machines that run the jobs (`JamesBond007`) |

### 🔐 Service Connection
A secured identity that lets Azure DevOps work with your Azure subscription, so no credentials are written in the code. This pipeline uses `UtServiceConnection`.

---

## 🎛️ Parameters

| Parameter | Options | Default |
|---|---|---|
| `Environment` | DEV, QA, PROD | QA |
| `Stage` | plan, apply | plan |

## 🧩 Variables

| Variable | Purpose |
|---|---|
| `directoryPath` | Points to the folder of the selected environment |
| `serviceConnection` | Name of the Azure service connection |
| `stateFile` | Builds the state file name using `lower()` |

---

## 🔍 How It Works

### ⚙️ Triggers
`trigger: none` and `pr: none` mean infrastructure changes run only when someone chooses to start them.

### 1️⃣ Plan Stage (always runs)
1. **TerraformInstaller** installs version `1.17.2`
2. **init** connects to the remote backend
3. **validate** checks the code
4. **plan** shows the upcoming changes

### 2️⃣ Apply Stage (runs on request)
```yaml
condition: and(succeeded(), eq('${{ parameters.Stage }}', 'apply'))
```
Apply runs only when the plan stage **succeeds** and you select **apply**. It initializes the backend again, because each job starts its own Terraform session, and then applies the configuration.

---

## 📁 Expected Structure

```text
.
├── Environment/
│   ├── DEV/
│   ├── QA/
│   └── PROD/
└── azure-pipelines.yml
```

---

## ▶️ How to Run

1. Create an **Azure Resource Manager** service connection named `UtServiceConnection`
2. Create the **Storage Account** and **Blob container** for the Terraform state
3. Install the **Terraform extension** in your Azure DevOps organization
4. Create a pipeline from `azure-pipelines.yml`
5. Click **Run pipeline**, choose the **Environment** and **Stage**, and run 🚀

---

## 🧠 Skills Demonstrated

`Terraform` · `Microsoft Azure` · `Azure DevOps` · `YAML Pipelines` · `Infrastructure as Code` · `Remote State Management` · `Multi-Environment Deployment`
