# Azure Terraform Infra-Demo Project

📌 Overview

This guide outlines the correct sequence for deploying Azure infrastructure using Terraform (Infrastructure as Code). It demonstrates best practices for authentication, planning, deployment, and validation.

🧭 Step 1: Prepare Prerequisites

Before starting:

Azure Subscription
Terraform installed
Azure CLI installed
Git repository initialized
🔐 Step 2: Authenticate to Azure

Login and set your subscription:

az login
az account set --subscription "<subscription-id>"

For CI/CD, use a Service Principal:

az ad sp create-for-rbac --role="Contributor"
📁 Step 3: Initialize Project Structure

Organize your repo:

modules/ → reusable components (network, compute, security)
environments/ → dev/test/prod configs
pipelines/ → CI/CD automation
⚙️ Step 4: Configure Terraform Provider

Create provider configuration:

provider "azurerm" {
  features {}
}
🧱 Step 5: Define Infrastructure (Modules)

Create reusable modules for:

Virtual Network (VNet + Subnet)
Network Security Group (NSG)
Virtual Machine (VM)
Key Vault (for secrets)
🔐 Step 6: Manage Secrets Securely
Store sensitive values in Azure Key Vault
Avoid hardcoding credentials
Use Terraform variables marked as sensitive = true
🧪 Step 7: Initialize Terraform
terraform init

This downloads providers and prepares the working directory.

📊 Step 8: Validate Configuration
terraform validate

Ensures syntax and configuration are correct.

🔍 Step 9: Plan Deployment
terraform plan -var-file="terraform.tfvars"
Shows what resources will be created
Helps catch errors before deployment
🚀 Step 10: Apply Deployment
terraform apply -var-file="terraform.tfvars"
Provisions Azure resources
Creates infrastructure in the correct dependency order
🔎 Step 11: Verify Resources in Azure

Check in Azure Portal:

Resource Group
VNet & Subnet
VM
NSG rules
Key Vault
🔄 Step 12: Implement CI/CD Pipeline

Automate deployment using:

GitHub Actions OR Azure DevOps

Pipeline stages:

Checkout code
Terraform init
Validate
Plan
Apply (on main branch)
🌿 Step 13: Use Git Best Practices
Feature branches for changes
Pull Requests for review
Merge into main for deployment
🧹 Step 14: Destroy Resources (Cleanup)
terraform destroy

Prevents unnecessary Azure costs.

📊 Key Takeaways

✔ Infrastructure defined as code (repeatable & consistent)
✔ Secure secret management using Key Vault
✔ Automated deployments with CI/CD
✔ Modular and scalable architecture
✔ Proper validation before deployment
