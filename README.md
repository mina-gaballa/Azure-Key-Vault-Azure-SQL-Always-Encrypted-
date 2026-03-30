# Azure Key Vault + Azure SQL Always Encrypted Lab

End-to-end **AZ-500 Lab 10** implementation that demonstrates how to protect sensitive Azure SQL Database columns with **Always Encrypted** backed by **Azure Key Vault**, using a **.NET Framework console application**, **SSMS**, and **ARM templates** in **Central US**.

![Azure Key Vault and SQL Integration](./Azure%20Key%20Vault%20and%20SQL%20Integration.png)

## Overview

This repository documents a complete hands-on security lab that covers:

- Deploying the base infrastructure with ARM templates
- Creating and configuring Azure Key Vault
- Registering an application in Microsoft Entra ID
- Storing and using keys and secrets securely
- Creating an Azure SQL Database and encrypting columns with Always Encrypted
- Running a .NET console application that reads encrypted data through the Azure Key Vault provider
- Capturing validation evidence from Azure Portal, SSMS, and Visual Studio

## Architecture

The solution uses an Azure VM as the admin and development workstation. The application running on the VM authenticates with an app registration, retrieves access to the Azure Key Vault provider, and works with encrypted data stored in Azure SQL Database.

### Core components

- **Azure Virtual Machine**: hosts SSMS, Visual Studio, and the demo console app
- **Azure Key Vault**: stores the column master key material and secrets used in the lab
- **Azure SQL Database**: stores the `medical` database and encrypted patient data
- **App Registration**: allows the console app to authenticate and use the Key Vault provider
- **SSMS + Always Encrypted Wizard**: configures encryption for the selected SQL columns

## Repository Structure

```text
.
├── Azure Key Vault and SQL Integration.png
├── README.md
├── docs/
│   ├── 01-az500-lab10-runbook-central-us.pdf
│   └── 02-az500-lab10-quick-record-sheet.pdf
├── evidence/
│   ├── 01-resource-group-overview.pdf
│   ├── 01-resource-group-overview.png
│   ├── 02-ssms-create-patients-table.pdf
│   ├── 02-ssms-create-patients-table.png
│   ├── 03-ssms-query-results.pdf
│   ├── 03-ssms-query-results.png
│   ├── 04-console-app-output.pdf
│   └── 04-console-app-output.png
├── src/
│   └── Program.cs
└── templates/
    ├── 01-base-infrastructure-central-us.json
    ├── 02-sql-database-central-us.json
    └── 03-bastion-central-us.json
```

## Deployment Scope

- **Resource Group**: `AZ500Lab10`
- **Region**: `Central US`
- **Database**: `medical`
- **VM Role**: management + development workstation
- **Use case**: secure sensitive patient records with column-level encryption

## Lab Workflow

### 1) Deploy infrastructure

Deploy the following templates to provision the environment:

- `templates/01-base-infrastructure-central-us.json`
- `templates/02-sql-database-central-us.json`
- `templates/03-bastion-central-us.json`

These templates create the core networking, VM, SQL resources, and optional Bastion access configuration.

### 2) Configure Azure Key Vault

Create a Key Vault, assign access policies, add a software-protected key, and store a secret for SQL authentication.

### 3) Configure Azure SQL Database

Connect to the `medical` database from SSMS, create the `Patients` table, and launch the **Always Encrypted Wizard**.

Recommended encryption settings used in this lab:

- `SSN` → **Deterministic**
- `BirthDate` → **Randomized**

### 4) Register the application

Create an **App Registration** in Microsoft Entra ID, generate a client secret, and grant the app access to Azure Key Vault keys.

### 5) Run the demo application

Use the C# app in `src/Program.cs` to:

- enable Always Encrypted in the connection
- insert sample patient records
- retrieve records securely
- query the encrypted `SSN` column

## Validation Evidence

### Azure resource group overview

![Resource Group Overview](./evidence/01-resource-group-overview.png)

### SSMS - Patients table created

![SSMS Create Patients Table](./evidence/02-ssms-create-patients-table.png)

### SSMS - Query results

![SSMS Query Results](./evidence/03-ssms-query-results.png)

### Console application output

![Console App Output](./evidence/04-console-app-output.png)

## Application Notes

The demo app uses:

- `System.Data.SqlClient`
- `Microsoft.IdentityModel.Clients.ActiveDirectory`
- `Microsoft.SqlServer.Management.AlwaysEncrypted.AzureKeyVaultProvider`

The project should be created as:

- **Console App (.NET Framework)**
- **.NET Framework 4.7.2**

## Security Notes

Sensitive values were intentionally removed or replaced before packaging this repository.

Before publishing or reusing this project:

- rotate any previously exposed passwords or client secrets
- replace hard-coded secrets with placeholders or secure configuration
- review screenshots and documents for identifiers that should remain private
- pass secure values at deployment time instead of storing them in templates

## How to Reuse This Repo

1. Clone the repository.
2. Review the templates in `templates/`.
3. Replace any placeholder values with your own lab values.
4. Deploy the infrastructure.
5. Configure Key Vault, SQL, and the app registration.
6. Run the console application from `src/Program.cs`.
7. Verify results with SSMS and the app output.

## Included Documentation

- **Runbook**: `docs/01-az500-lab10-runbook-central-us.pdf`
- **Quick Record Sheet**: `docs/02-az500-lab10-quick-record-sheet.pdf`

## Tech Stack

- Microsoft Azure
- Azure Key Vault
- Azure SQL Database
- Microsoft Entra ID App Registration
- SQL Server Management Studio
- Visual Studio
- C# / .NET Framework 4.7.2
- ARM Templates

## Author

**Mina Gaballa**

## License

This project is licensed under the MIT License. See `LICENSE` for details.
