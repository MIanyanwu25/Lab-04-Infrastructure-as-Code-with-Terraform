# Lab 04: Infrastructure as Code with Terraform

**Author:** Jhante Charles
**Estimated Time:** 45 minutes
**Difficulty:** Intermediate
**Cloud Platform:** Microsoft Azure
**Tooling:** Terraform, Azure Cloud Shell (no local installation required)
**Walkthrough Video:** [Watch the Loom walkthrough](INSERT_LOOM_LINK)

---

## Overview

Up to this point in my training I built everything in Azure by clicking through the portal. In this lab I stopped. Instead of telling Azure how to build something one step at a time, I wrote a plain text file that describes what I want and let Terraform build it.

I deployed a Resource Group, a Virtual Network and a Subnet with four commands. Then I added a Network Security Group to the running environment and watched Terraform change only the new piece without touching anything that already existed. Finally I tore the whole environment down with a single command.

This is Infrastructure as Code (IaC), and it is how Azure environments are managed at scale in production.

## What This Lab Covers

- Opening Azure Cloud Shell and working in Bash
- Writing a Terraform configuration (`main.tf`) for three Azure resources
- Running the core workflow: `terraform init`, `terraform plan`, `terraform apply`
- Verifying the deployed resources in the Azure Portal
- Adding a Network Security Group to a live environment and reading an incremental plan
- Destroying everything with `terraform destroy` and confirming cleanup

## Architecture

```
┌──────────────────────────────────────────────────────┐
│ rg-lab04-tf-[yourname]  (East US)                    │
│                                                      │
│  ┌────────────────────────────────────────────┐      │
│  │ vnet-terraform  (10.0.0.0/16)              │      │
│  │                                            │      │
│  │   ┌──────────────────────────────────┐     │      │
│  │   │ snet-backend  (10.0.1.0/24)      │     │      │
│  │   └──────────────────────────────────┘     │      │
│  └────────────────────────────────────────────┘      │
│                                                      │
│  ┌────────────────────────────────────────────┐      │
│  │ nsg-web  (added in Phase 5)                │      │
│  └────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────┘
```

> Note: the NSG in this lab is created empty and is not attached to the subnet. The goal is to demonstrate how Terraform handles an incremental change. In a real deployment you would add rules and associate it with a subnet.

## How Terraform Works

**Terraform describes WHAT, not HOW.** In the portal you tell Azure exactly how to build something. With Terraform you declare the end result you want and it works out the steps. This is called declarative infrastructure.

**The state file is Terraform's memory.** After it creates resources, Terraform writes `terraform.tfstate`, a record of everything it built. Every plan and apply compares your configuration against that file so only the differences get changed. It should never be deleted, moved or edited by hand.

**The four commands, always in this order:**

| Command | What It Does | When to Run It |
|---|---|---|
| `terraform init` | Downloads the Azure provider plugin | Once per project, as the first step |
| `terraform plan` | Previews changes without making any | Before every apply, never skip it |
| `terraform apply` | Executes the plan and creates or updates resources | After reviewing the plan |
| `terraform destroy` | Removes every resource tracked in the state file | When tearing down an environment |

## Skills Demonstrated

| Skill | Where It Shows Up |
|---|---|
| Infrastructure as Code | Describing Azure resources in `main.tf` instead of using the portal |
| Declarative configuration | Letting Terraform determine the build steps |
| Dependency management | Resource references that force Terraform to build the RG, then the VNet, then the subnet |
| Safe, incremental change | Adding an NSG and seeing "1 to add, 0 to change, 0 to destroy" |
| State awareness | Understanding why the state file matters and why destroy beats portal deletion |
| Cost hygiene | Tearing down all resources when the lab is finished |

## Prerequisites

- An active Azure subscription
- Week 4 video modules completed
- Access to the Azure Portal at portal.azure.com

No installation is needed. Terraform is pre-installed in Azure Cloud Shell.

## Naming Convention

Replace `[yourname]` with your first name, lowercase, no spaces.

| Resource | Name |
|---|---|
| Resource Group | `rg-lab04-tf-[yourname]` |
| Virtual Network | `vnet-terraform` |
| Subnet | `snet-backend` |
| NSG (Phase 5) | `nsg-web` |
| Location | East US |

## The Configuration

This is the `main.tf` used in the lab, including the NSG block added in Phase 5.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-yourname"
  location = "East US"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "subnet" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

# Added in Phase 5
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

A few things worth noticing:

- The VNet references the resource group's location and name, and the subnet references the VNet. Those references create dependencies, so Terraform builds everything in the correct order automatically.
- `version = "~> 3.0"` pins the provider to the 3.x line so a future major release can't change behavior underneath you.
- `features {}` is required by the `azurerm` provider even when it is empty.

## Lab Phases

### Phase 1: Open Cloud Shell
Sign in to the Azure Portal, open Cloud Shell from the top toolbar and make sure the terminal is set to **Bash**, not PowerShell. Create and enter a project folder named `terraform-lab`.

### Phase 2: Write the Configuration
Open the built-in editor with `code main.tf`, paste in the configuration and change the resource group name to include your own name. Save with Ctrl + S, close with Ctrl + Q, then run `cat main.tf` to confirm the file was saved.

### Phase 3: Deploy with the Terraform Workflow
1. `terraform init` downloads the Azure provider. Look for "Terraform has been successfully initialized!"
2. `terraform plan` previews the build. Look for **Plan: 3 to add, 0 to change, 0 to destroy.**
3. `terraform apply` builds it. Type the full word `yes` when prompted. Look for **Apply complete! Resources: 3 added, 0 changed, 0 destroyed.**

### Phase 4: Verify in the Azure Portal
Open `rg-lab04-tf-[yourname]`, open `vnet-terraform`, go to Subnets and confirm `snet-backend` shows the address prefix `10.0.1.0/24`.

### Phase 5: Add a Resource to a Live Environment
Add the NSG block to the bottom of `main.tf` without changing any existing code, then run `terraform plan`. The result should be **Plan: 1 to add, 0 to change, 0 to destroy.** Terraform compared the file against its state, saw the other three resources already exist and planned only the new one. Run `terraform apply`, type `yes` and confirm in the portal.

### Phase 6: Destroy
Run `terraform destroy`. The plan should show **0 to add, 0 to change, 4 to destroy.** Type `yes` and look for **Destroy complete! Resources: 4 destroyed.** Then confirm the resource group no longer appears in the portal.

## Key Takeaways

**Terraform is a way to change things safely, not just create them faster.** The most important moment in the lab is the plan going from "3 to add" to "1 to add." Terraform only touches what is different, which is exactly what you want when changing a live environment.

**Never skip plan.** With three resources the output is simple. With dozens, plan is what keeps you from modifying or destroying something you didn't intend to.

**Use `terraform destroy`, not the portal, to clean up.** If you delete resources by hand, the state file still believes they exist and your next plan will throw errors. Destroy keeps the state file and Azure in sync.

**Typing the full word `yes` is a safety feature.** Terraform requires it so nobody confirms a destructive change by accident.

## Troubleshooting

| Error or Problem | Cause | Fix |
|---|---|---|
| "Resource Group already exists" | A group with this name already exists from a prior attempt or manual creation | Change the name in `main.tf`, or delete the existing group in the portal first |
| `terraform: command not found` | Cloud Shell session did not load Terraform | Close and reopen Cloud Shell. Terraform is pre-installed in every new session |
| Syntax error on line X | Missing closing bracket or quote, or a stray character from editing | Open `main.tf`, go to the line in the error and check that every `{` has a matching `}` |
| Plan shows 0 to add | Terraform already created these resources and the state file records them | Run `terraform destroy` first if you want to start fresh |
| Apply fails partway through | Transient Azure API error or quota limit | Run `terraform apply` again. Terraform skips what exists and retries what failed |
| Editor does not close with Ctrl + Q | Browser intercepts the key combination | Click the X in the top right of the editor panel |

## Knowledge Check

Try to answer these without looking back at the lab:

1. What does `terraform init` download, and why does it need to?
2. What is the difference between `terraform plan` and `terraform apply`?
3. What is the `terraform.tfstate` file, and why should you never delete it manually?
4. Why did `terraform plan` show 1 to add (not 4) after the NSG was added in Phase 5?
5. Why use `terraform destroy` instead of deleting resources through the Azure Portal?

## Key Concepts

| Term | Definition |
|---|---|
| Infrastructure as Code | Managing infrastructure through version-controlled configuration files instead of manual clicks |
| Declarative | Describing the desired end result and letting the tool work out the steps |
| Provider | A plugin that lets Terraform talk to a platform, here `azurerm` for Azure |
| State file | Terraform's record of everything it has created, used to calculate changes |
| Plan | A read-only preview of what Terraform will add, change or destroy |
| Resource dependency | A reference between resources that determines build order |
| Azure Cloud Shell | A browser-based terminal built into the Azure Portal with Terraform pre-installed |
| NSG | Network Security Group, a set of firewall rules for inbound and outbound traffic |

## Lab Completion Checklist

- [ ] Cloud Shell opened in Bash mode
- [ ] `main.tf` written with the resource group name changed to my own
- [ ] `terraform init` completed successfully
- [ ] `terraform plan` showed 3 to add
- [ ] `terraform apply` created the Resource Group, VNet and Subnet
- [ ] VNet and subnet (`10.0.1.0/24`) verified in the Azure Portal
- [ ] NSG block added and `terraform plan` showed 1 to add
- [ ] `terraform apply` added `nsg-web` without touching existing resources
- [ ] `terraform destroy` removed all 4 resources
- [ ] Resource group confirmed gone in the portal

## What I Would Do Differently

In this lab the state file lives in a folder inside Cloud Shell. That is fine for one person and three resources, but the state file is the single most important file in a Terraform project. If it sits with one person it can't be safely shared, two engineers could overwrite each other's changes, and if it is lost Terraform forgets what it built.

Next time I would configure **remote state** before writing any resources, using the `azurerm` backend to store state in an Azure Storage account. It is shared, backed up, access controlled and locked while an apply is running. It is the difference between a project that works for one person and one that works for a team.

## Repository Structure

```
.
├── README.md
├── main.tf
├── .gitignore
├── Lab04-Terraform-SOP.docx
└── screenshots/
    └── (add your lab screenshots here)
```

### Recommended `.gitignore`

State files and provider downloads should stay out of version control. State can contain details about your environment that don't belong in a public repository.

```
.terraform/
terraform.tfstate
terraform.tfstate.backup
*.tfvars
```

The `.terraform.lock.hcl` file is the exception. It locks the provider version and is meant to be committed.

## About This Series

This lab is part of a structured series I am working through to build the skills of a cloud engineer. Each lab focuses on a skill the role depends on, and I document every one so others on a similar path can follow along.

Feedback is welcome. If you spot something I should be doing better, open an issue or leave a comment.

---

*Lab 04 | Infrastructure as Code with Terraform | Author: Jhante Charles*
