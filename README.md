# Azure Platform Foundation

## Goal
The purpose of the project is to have a reusable Terraform platform for future Azure labs and landing zone work modeled on enterprise practices.
The current resources form a stable core that can be expanded over time if necessary. The structure is built for extension: for example, there is currently only one alert rule, but more can be added without changing the existing architecture.

## Architecture / What gets created

This foundation currently deploys the following core resources:

### Resource Group
- One main resource group (`platform-dev-resource-group`)

### Networking
- Virtual Network (`10.0.0.0/16`)
- Three subnets:
  - App subnet
  - Data subnet
  - Management subnet
- Network Security Groups (one per subnet) with basic rules:
  - Deny inbound internet traffic to App and Data subnets
  - Allow RDP (3389) and SSH (22) to Management subnet from a specified IP

### Security
- Key Vault (RBAC authorization enabled)
- Role assignments:
  - Contributor for the GitHub OIDC service principal
  - Key Vault Secrets Officer + Reader for a specific principal
- Azure AD security group for readers

### Monitoring & Logging
- Log Analytics Workspace
- Storage Account for logs (with network rules)
- Diagnostic settings for Key Vault and Storage Account
- Action Group (currently using a webhook)
- Budget alerts on the resource group (thresholds at 5%, 15%, 40%, 70%, 100%)

### Other
- Consistent tagging and naming convention
- Remote state stored in a separate storage account

## Bootstrap OICD / First-time Setup

To enable GitHub Actions with OIDC we have to solve the classic chicken-and-egg problem:
GitHub Actions cannot deploy until an Azure identity already exists with the correct permissions, but Terraform cannot create that identity until Actions can deploy.

In a real enterprise setup this bootstrap layer is usually handled in a separate repository. In this lab the initial setup was done manually in the Azure portal.

### Steps performed

1. **App Registration**
   - Created App Registration: `github-oidc-lab`

2. **Federated Credentials**
   - Added federated identity credentials for:
     - `repo:<owner>/<repo>:ref:refs/heads/main`
     - `repo:<owner>/<repo>:ref:pull_request`

3. **GitHub Secrets**
   The following secrets were added to the repository:
   - `AZURE_CLIENT_ID`
   - `AZURE_TENANT_ID`
   - `AZURE_SUBSCRIPTION_ID`

4. **Role Assignments**
   - The service principal was manually assigned the **Contributor** role on the target resource group (`platform-dev-resource-group`).
   - Some role assignments that require higher privileges were handled by hardcoding the service principal’s Object ID instead of granting broad Microsoft Graph permissions (to keep the blast radius small).

![alt text](https://raw.githubusercontent.com/tg222eu/azure-platform-foundation-tf/refs/heads/main/images/federation2.png)

The OIDC subjects used
```
repo:<owner>@<orgId>/<repo>@<repoId>:ref:refs/heads/main
repo:<owner>@<orgId>/<repo>@<repoId>:ref:pull_request
```
Best practice for this CI pattern is to register both OIDC subjects: one for main and one for pull_request. The pull_request subject is only used when a workflow is triggered by a pull request. In the workflow YAML, on: pull_request: is a reserved GitHub event. Writing it with no extra options uses the default: run on all pull requests.

### Required configuration in code

**GitHub Actions workflow:**
```
permissions:
  id-token: write
  contents: read

jobs: 
  terraform:
    env:
      ARM_USE_OIDC: true
      ARM_USE_AZUREAD: true
```

Terraform provider / backend:

HCL
```
use_azuread_auth = true
use_oidc         = true
```

### Additional notes

Some role assignments are used (Under Security - RBAC) which needs additional permission from the app registrar. The easiest method would be to grand the app Microsoft Graph permission, but this is not best practice and would have too much large blast radious. Instead I will be hardcoding the principal_id (Object ID under properties from github-oidc-labs service principle) from github-oidc-labs 

Initially I created the role assignment for Github Action of Contributor for the main resource group in Terraform, but we run into the chicken-and-egg problem again, which makes no benefit having it in the terraform. Add github-oidc-labs(service principle) as contributor manually in the portal in the resource group

If at any point you need to run Terraform Apply locally , the user you login with needs to have Contributor role to Resource group "platform-dev-resource-group" and Key Vault Secret Officer role
