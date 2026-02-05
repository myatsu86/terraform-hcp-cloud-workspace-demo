# Terraform HCP Cloud Workspace Example

This repository demonstrates a **Terraform project configured with HCP Terraform (Terraform Cloud)** using a **remote backend and a fixed workspace**.  
It is designed as a lightweight learning and portfolio project following Terraform best practices.

---

## 🏗️ Architecture Overview

- Uses **HCP Terraform (Cloud)** as the remote backend
- State is stored and managed remotely
- Workspace is pre-defined and mapped to this repo
- Randomized resource naming using `random_string`
- Sensitive data is passed securely via variables

---

## ☁️ Terraform Cloud Configuration

This project is configured to use **HCP Terraform** with the following settings:

```hcl
terraform {
  cloud {
    organization = "hello-cloud-learning"

    workspaces {
      name = "hello-cloud-dev-ws"
    }
  }
}
