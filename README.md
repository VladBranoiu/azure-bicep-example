# Azure Bicep Example – Declarative Infrastructure Deployment

This project demonstrates how to create Azure resources using **Bicep**, a declarative Infrastructure-as-Code (IaC) language developed by Microsoft.

Instead of writing procedural code (like C#), Bicep allows you to **describe the desired state of your infrastructure**, and Azure takes care of provisioning it.

---

## 📌 What This Project Does

This Bicep template deploys:

* A **Storage Account** inside an existing **Resource Group**

The deployment is simple but illustrates the core concepts of Bicep and Azure Resource Manager (ARM).

---

## 🧠 Key Concept: Declarative Infrastructure

With Bicep, you don’t define *how* to create resources step by step.

Instead, you define:

> “I want this resource with these properties.”

Azure then determines:

* the order of execution
* dependencies
* how to reach the final state

---

## 🏗️ Resources Created

### Storage Account

A Storage Account is a foundational Azure service used for:

* File storage (Blob Storage)
* Images and documents
* Logs and backups
* Static website assets

### Configuration in this project:

* **Type**: StorageV2 (modern general-purpose storage)
* **SKU**: Standard_LRS (low cost, locally redundant)
* **Access Tier**: Hot (optimized for frequent access)

---

## ⚙️ Parameters

The template defines two parameters:

### `location`

```bicep
param location string = resourceGroup().location
```

* Specifies where the resource will be deployed
* Defaults to the same location as the Resource Group

---

### `storageAccountName`

```bicep
param storageAccountName string = 'toylaunch${uniqueString(resourceGroup().id)}'
```

* Automatically generates a **globally unique name**
* Uses:

  * a prefix: `toylaunch`
  * a hash based on the Resource Group ID

⚠️ Storage account names must be globally unique across Azure.

---

## 🧾 Bicep vs ARM Template

This project includes both:

* `main.bicep` → human-readable source
* `main.json` → compiled ARM template

### Relationship:

```text
Bicep (.bicep)
   ↓ compile
ARM Template (.json)
   ↓ deploy
Azure resources
```

Bicep is simply a cleaner, more maintainable way to write ARM templates.

---

## 🚀 Deployment

### Step 1: Create a Resource Group (if not already created)

```bash
az group create --name my-bicep-rg --location westeurope
```

---

### Step 2: Deploy the template

Using the compiled ARM template:

```bash
az deployment group create \
  --resource-group my-bicep-rg \
  --template-file main.json
```

Or directly with Bicep:

```bash
az deployment group create \
  --resource-group my-bicep-rg \
  --template-file main.bicep
```

---

## 📤 Expected Result

After deployment, Azure will create:

* A Storage Account inside your Resource Group
* With a unique name like:

```text
toylauncha1b2c3d4
```

---

## 🔍 How to Verify

Go to the **Azure Portal**:

1. Open **Resource Groups**
2. Select your resource group (`my-bicep-rg`)
3. You should see the newly created **Storage Account**

---

## ⚠️ Important Notes

* This template **does not create the Resource Group** (it must already exist)
* Deployment is **idempotent**:

  * Running it multiple times will not duplicate resources
  * It will update existing resources if needed
* Costs may apply depending on your Azure usage

---

## 🔄 When to Use Bicep

Bicep is ideal for:

* Standardized infrastructure deployments
* CI/CD pipelines
* Azure-only environments
* Reproducible environments (dev/test/prod)

---

## 🆚 Comparison with Other Approaches

| Approach             | Description                    |
| -------------------- | ------------------------------ |
| Bicep (this project) | Declarative, Azure-native IaC  |
| Terraform            | Multi-cloud IaC tool           |
| Azure SDK (C#)       | Programmatic resource creation |

---

## 📌 Summary

This project shows how to:

> Use Bicep to declaratively define and deploy Azure infrastructure (a Storage Account) in a clean and repeatable way.

---

## 📎 Next Steps

To extend this example, you could:

* Add a **Blob Container**
* Deploy multiple resources (App Service, Database, etc.)
* Parameterize environment-specific values (dev/test/prod)
* Integrate deployment into a CI/CD pipeline

---
