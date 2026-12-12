
# Azure Resource Governance

![Azure](https://img.shields.io/badge/Azure-Governance-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

Establish a standardized governance framework for managing Azure resources securely, consistently and cost-effectively.

## 2. Resource Hierarchy

```mermaid
flowchart TD
    A[Microsoft Entra Tenant] --> B[Management Group]
    B --> C[Azure Subscription]
    C --> D[Resource Group]
    D --> E[Virtual Network]
    D --> F[Virtual Machines]
    D --> G[Storage Resources]
    D --> H[Monitoring Resources]
```

## 3. Naming Convention

Standard naming pattern:

`resource-type-workload-environment-instance`

| Resource Type | Prefix | Example |
|---|---|---|
| Resource Group | rg | rg-enterprise-dev-001 |
| Virtual Network | vnet | vnet-enterprise-dev-001 |
| Subnet | snet | snet-web-dev-001 |
| Virtual Machine | vm | vm-web-dev-001 |
| Network Security Group | nsg | nsg-web-dev-001 |
| Network Interface | nic | nic-web-dev-001 |
| Load Balancer | lb | lb-web-dev-001 |
| Public IP | pip | pip-web-dev-001 |
| Log Analytics | law | law-enterprise-dev-001 |
| Recovery Services Vault | rsv | rsv-enterprise-dev-001 |

Resource-specific naming restrictions must be validated before deployment.

## 4. Resource Tagging Strategy

| Tag Name | Example Value | Purpose |
|---|---|---|
| Environment | Development | Environment identification |
| Project | AzureEnterpriseInfrastructure | Project tracking |
| Owner | CloudOperations | Resource ownership |
| CostCenter | IT-LAB | Cost allocation |
| ManagedBy | CloudAdmin | Administration ownership |
| Criticality | Low | Business impact classification |

Tags support cost reporting, resource organization and operational governance.

Tags applied to resource groups are not automatically inherited by resources. Azure Policy can be used to implement tag inheritance.

## 5. Resource Group Creation

### Azure Portal

1. Sign in to the Azure Portal.
2. Search for Resource groups.
3. Select Create.
4. Select the appropriate subscription.
5. Enter rg-enterprise-dev-001.
6. Select a supported Azure region.
7. Configure the required tags.
8. Select Review + create.
9. Validate and create the resource group.

### Azure CLI

```bash
az login

az account show --output table

az group create \
  --name rg-enterprise-dev-001 \
  --location centralindia \
  --tags Environment=Development \
         Project=AzureEnterpriseInfrastructure \
         Owner=CloudOperations \
         CostCenter=IT-LAB \
         ManagedBy=CloudAdmin \
         Criticality=Low
```

### Azure PowerShell

```powershell
Connect-AzAccount

Get-AzContext

$tags = @{
    Environment = "Development"
    Project     = "AzureEnterpriseInfrastructure"
    Owner       = "CloudOperations"
    CostCenter  = "IT-LAB"
    ManagedBy   = "CloudAdmin"
    Criticality = "Low"
}

New-AzResourceGroup `
    -Name "rg-enterprise-dev-001" `
    -Location "centralindia" `
    -Tag $tags
```

## 6. Role-Based Access Control

| Role | Proposed Responsibility |
|---|---|
| Owner | Authorized subscription or resource group owner |
| Contributor | Infrastructure provisioning and management |
| Reader | Read-only infrastructure visibility |
| Monitoring Reader | Monitoring and operational visibility |
| Cost Management Reader | Cost analysis and reporting |

Access should be assigned at the minimum required scope using the principle of least privilege.

## 7. Azure Policy Strategy

Proposed governance controls:

- Require mandatory resource tags.
- Restrict deployments to approved regions.
- Audit resources that do not meet security requirements.
- Restrict unsupported VM sizes.
- Review public IP usage.
- Monitor policy compliance.

Evaluate policies in audit mode where appropriate before enforcing deny policies.

## 8. Resource Locks

| Lock Type | Purpose |
|---|---|
| CanNotDelete | Prevent accidental resource deletion |
| ReadOnly | Prevent management-plane modification and deletion |

Resource locks should be applied only after evaluating operational and automation requirements.

## 9. FinOps Governance

- Configure subscription or resource group budgets.
- Configure cost threshold notifications.
- Review Azure Advisor recommendations.
- Identify unused resources.
- Review resource utilization.
- Maintain consistent resource tagging.

Azure budgets generate alerts but do not automatically stop resource consumption.

## 10. Validation Checklist

- [ ] Correct subscription selected
- [ ] Resource group created
- [ ] Naming standards validated
- [ ] Required tags applied
- [ ] RBAC permissions reviewed
- [ ] Azure Policy compliance reviewed
- [ ] Budget alerts configured
- [ ] Deployment evidence documented

## 11. Implementation Status

| Activity | Status |
|---|---|
| Governance design | Documented |
| Naming standards | Documented |
| Tagging strategy | Documented |
| Azure CLI commands | Prepared |
| PowerShell commands | Prepared |
| Actual Azure deployment | Pending |
| Validation and testing | Pending |

The commands are provided as implementation examples and have not yet been executed or validated against a live Azure subscription.

---

Author: Sathish Kumar Yegireddi
