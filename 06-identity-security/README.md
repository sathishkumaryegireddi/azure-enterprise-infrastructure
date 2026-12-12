
# Azure Identity, RBAC and Security

![Azure](https://img.shields.io/badge/Azure-Security-0078D4?style=for-the-badge)
![Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

The main purpose of this module is to provide secure access to Azure resources and make sure users have only the permissions required for their work.

For this project, I have planned identity management, role-based access, secure authentication and resource-level security using Microsoft Entra ID and Azure security services.

## 2. Business Scenario

Consider an organisation where multiple teams manage Azure infrastructure.

The cloud administration team manages infrastructure, the network team manages networking resources, and the support team monitors and troubleshoots resources.

Providing Owner access to everyone is not a good security practice.

Each team should have access based on its responsibilities.

## 3. Security Architecture

```mermaid
flowchart TD
    ADMIN[Cloud Administrators]
    SUPPORT[Support Engineers]
    APP[Application or Virtual Machine]

    ADMIN --> ENTRA[Microsoft Entra ID]
    SUPPORT --> ENTRA

    ENTRA --> MFA[Multi-Factor Authentication]
    ENTRA --> CA[Conditional Access]
    ENTRA --> PIM[Privileged Identity Management]

    MFA -. Authentication Control .-> RBAC[Azure RBAC]
    CA -. Access Control .-> RBAC
    PIM -. Privileged Role Activation .-> RBAC

    APP --> MI[Managed Identity]
    MI --> RBAC

    RBAC --> RG[Resource Group]
    RG --> VM[Virtual Machines]
    RG --> VNET[Virtual Network]
    RG --> STORAGE[Storage Account]
    RG --> KV[Key Vault]

    VM -. Security Recommendations .-> DEFENDER[Defender for Cloud]
```

This is the proposed security architecture. Actual configuration and validation are pending.

## 4. Microsoft Entra ID

Microsoft Entra ID, previously known as Azure Active Directory, is a cloud-based identity and access management service.

It is used to manage:

- Users
- Groups
- Application identities
- Authentication
- Single Sign-On
- Multi-Factor Authentication
- Conditional Access
- Privileged access
- Managed identities

Authentication confirms who the user is.

Authorisation decides what the user is allowed to access.

## 5. Azure RBAC

Azure Role-Based Access Control is used to manage access to Azure resources.

An Azure role assignment contains three main components:

- Security Principal - User, Group, Service Principal or Managed Identity
- Role Definition - Permissions provided to the identity
- Scope - Where the permissions are applicable

### Common Azure Built-in Roles

| Role | Permissions |
|---|---|
| Owner | Manage resources and assign access |
| Contributor | Manage resources but cannot normally assign Azure RBAC roles |
| Reader | View resources without modifying them |
| Virtual Machine Contributor | Manage virtual machines and related operations |
| Network Contributor | Manage network resources |
| Monitoring Reader | View monitoring data |
| Storage Blob Data Reader | Read blob data |
| Key Vault Secrets User | Read secret contents in an RBAC-enabled Key Vault |

## 6. RBAC Scope

Azure RBAC permissions can be assigned at four levels.

```mermaid
flowchart TD
    MG[Management Group]
    SUB[Subscription]
    RG[Resource Group]
    RES[Individual Resource]

    MG --> SUB
    SUB --> RG
    RG --> RES
```

Permissions assigned at a higher scope are inherited by lower scopes.

For example, Reader access assigned at the resource group level allows the user to view resources within that resource group.

I prefer assigning access at the lowest required scope.

## 7. Proposed Access Matrix

| Team | Entra Group | Azure Role | Scope |
|---|---|---|---|
| Cloud Admin | grp-azure-cloud-admins | Contributor | Lab Resource Group |
| Network Team | grp-azure-network-admins | Network Contributor | Required Network Resources |
| VM Support | grp-azure-vm-support | Virtual Machine Contributor | Required VMs |
| Monitoring Team | grp-azure-monitoring | Monitoring Reader | Lab Resource Group |
| Audit Team | grp-azure-audit | Reader | Lab Resource Group |
| Access Admin | grp-azure-access-admins | Role Based Access Control Administrator | Approved Scope |

These are proposed access assignments.

Additional permissions may be required depending on the actual operational responsibilities.

Access administration roles should be tightly controlled.

## 8. Azure Portal - Create Security Group

1. Log in to the Azure Portal.
2. Search for Microsoft Entra ID.
3. Go to Groups.
4. Click New group.
5. Select Security as the group type.
6. Enter the group name.
7. Select Assigned membership type.
8. Add the required members.
9. Click Create.

I prefer group-based access instead of assigning permissions to individual users wherever possible.

## 9. Azure Portal - Assign RBAC Role

1. Open the required resource group.
2. Go to Access control (IAM).
3. Click Add.
4. Select Add role assignment.
5. Select the required Azure role.
6. Select the security group.
7. Review the role and scope.
8. Click Review + assign.

The administrator performing this activity must have permission to create role assignments.

## 10. Azure CLI - RBAC Configuration

Prerequisites:

- Azure CLI installed
- Authorised Azure subscription
- Existing resource group
- Existing Entra security group
- Required role assignment permissions

### Check Current Subscription

```bash
az account show --output table
```

### Get Resource Group Scope

```bash
RG_SCOPE=$(az group show \
  --name rg-enterprise-dev-001 \
  --query id \
  --output tsv)
```

### Get Entra Group Object ID

```bash
GROUP_ID=$(az ad group show \
  --group grp-azure-cloud-admins \
  --query id \
  --output tsv)
```

### Assign Contributor Role

```bash
az role assignment create \
  --assignee-object-id "$GROUP_ID" \
  --assignee-principal-type Group \
  --role Contributor \
  --scope "$RG_SCOPE"
```

### Verify Role Assignments

```bash
az role assignment list \
  --scope "$RG_SCOPE" \
  --include-inherited \
  --output table
```

### Remove Role Assignment

```bash
az role assignment delete \
  --assignee-object-id "$GROUP_ID" \
  --role Contributor \
  --scope "$RG_SCOPE"
```

Role removal should be performed only after checking the impact and receiving the required approval.

## 11. Multi-Factor Authentication

MFA provides an additional layer of security during user authentication.

Even if a password is compromised, an attacker may still need another authentication factor to access the account.

Common authentication methods include:

- Microsoft Authenticator
- Passkeys and FIDO2 security keys
- Windows Hello for Business
- Hardware OATH tokens

Phishing-resistant authentication methods are preferred for privileged accounts.

MFA requirements can be managed using Conditional Access or Security Defaults, depending on the tenant configuration and licensing.

## 12. Conditional Access

Conditional Access helps control access based on different conditions.

For example:

- User or group
- Target application
- Device compliance
- Network location
- Sign-in risk
- User risk

Risk-based policies require the appropriate Entra licensing.

### Proposed Conditional Access Policies

| Policy | Requirement |
|---|---|
| CA-001 | Require MFA for administrators |
| CA-002 | Block legacy authentication |
| CA-003 | Require compliant devices for selected users |
| CA-004 | Require MFA for selected cloud applications |

### Safe Implementation Approach

1. Create a pilot security group.
2. Add test users to the group.
3. Review existing security policies.
4. Create the Conditional Access policy.
5. Exclude approved emergency access accounts.
6. Enable Report-only mode.
7. Review sign-in logs and policy results.
8. Validate the policy with test users.
9. Enable the policy after approval.

Conditional Access generally requires Microsoft Entra ID P1 or an equivalent licence.

Device compliance requires an appropriate device management solution.

Incorrect Conditional Access configuration may block legitimate users from accessing Azure resources.

## 13. Privileged Identity Management (PIM)

PIM is used to manage privileged access without providing permanent administrative permissions to users.

Instead of keeping an administrative role active all the time, users can be given eligible access.

Whenever access is required, the user can activate the role for a limited period.

### Proposed PIM Configuration

| Setting | Proposed Value |
|---|---|
| Role | Contributor |
| Assignment Type | Eligible |
| Activation Duration | 2 Hours |
| MFA | Required |
| Justification | Required |
| Approval | Required for selected privileged roles |
| Notifications | Enabled |

### PIM Activation Flow

```mermaid
flowchart TD
    USER[Eligible Administrator]
    USER --> REQUEST[Request Role Activation]
    REQUEST --> MFA[MFA and Justification]
    MFA --> APPROVAL[Approval if Required]
    APPROVAL --> ACCESS[Temporary Administrative Access]
    ACCESS --> EXPIRE[Activation Period Ends]
    EXPIRE --> REMOVE[Active Access Removed]
```

PIM helps reduce the risk of permanent privileged access.

Microsoft Entra ID P2 or Microsoft Entra ID Governance licensing is generally required for PIM.

Actual PIM configuration depends on licence availability.

## 14. Managed Identity

Managed Identity allows Azure resources to authenticate to supported services without storing usernames, passwords or client secrets in application code.

There are two types of managed identities.

| Type | Description |
|---|---|
| System-assigned | Identity is linked to the lifecycle of one Azure resource |
| User-assigned | Independent identity that can be assigned to multiple supported resources |

### Proposed Use Case

An application running on an Azure VM needs to read a secret from Azure Key Vault.

Instead of storing credentials inside the application, I have planned to use a system-assigned managed identity.

```mermaid
flowchart LR
    VM[Azure Virtual Machine]
    VM --> MI[System Assigned Managed Identity]
    MI --> ENTRA[Microsoft Entra ID]
    ENTRA --> TOKEN[Access Token]
    TOKEN --> KV[Azure Key Vault]
```

The managed identity must have the required Key Vault permissions.

Network connectivity to Key Vault is also required.

### Enable System-Assigned Managed Identity

```bash
az vm identity assign \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001
```

### Get Managed Identity Object ID

```bash
MI_ID=$(az vm show \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001 \
  --query identity.principalId \
  --output tsv)
```

## 15. Azure Key Vault

Azure Key Vault is used to securely store and manage:

- Secrets
- Encryption keys
- Certificates

### Proposed Security Configuration

| Setting | Configuration |
|---|---|
| Permission Model | Azure RBAC |
| Soft Delete | Enabled |
| Purge Protection | Enabled |
| Public Network Access | Disabled after private connectivity is ready |
| Network Connectivity | Private Endpoint |
| Application Authentication | Managed Identity |
| Monitoring | Diagnostic Settings |

### Assign Key Vault Secrets User Role

The Key Vault must already exist and use the Azure RBAC permission model.

```bash
KV_NAME="<your-key-vault-name>"

KV_SCOPE=$(az keyvault show \
  --name "$KV_NAME" \
  --resource-group rg-enterprise-dev-001 \
  --query id \
  --output tsv)

az role assignment create \
  --assignee-object-id "$MI_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" \
  --scope "$KV_SCOPE"
```

For this example, the application can read secrets from the assigned vault.

In production, access should be limited to the required application and secrets.

Role assignments may take some time to become effective.

Passwords, client secrets, private keys and access tokens should never be uploaded to GitHub.

## 16. Microsoft Defender for Cloud

Microsoft Defender for Cloud helps identify security risks and provides recommendations to improve Azure resource security.

The following areas will be reviewed:

- Virtual machine security
- Missing security updates
- Publicly exposed resources
- Storage account security
- Network security
- Identity and access recommendations
- Secure Score

Foundational security posture management features can be reviewed where available.

Advanced Defender plans may generate additional charges.

Paid plans will not be enabled without checking the cost.

## 17. Security Best Practices

- Follow the principle of least privilege.
- Use group-based access wherever possible.
- Avoid unnecessary Owner permissions.
- Enable MFA for privileged users.
- Use PIM where licensing is available.
- Use managed identities instead of stored credentials.
- Avoid public IP addresses on backend VMs.
- Restrict public SSH and RDP access.
- Review role assignments regularly.
- Monitor sign-in and audit logs.
- Store application secrets in Azure Key Vault.
- Review Defender for Cloud recommendations.
- Remove unused accounts and permissions.
- Never upload company or customer information to public repositories.

## 18. Real-Time Troubleshooting Scenarios

### Scenario 1 - User Cannot Access an Azure Resource

I would check:

- Whether the user is logged in to the correct tenant.
- Whether the correct subscription is selected.
- Whether the required RBAC role is assigned.
- Whether the role is assigned at the correct scope.
- Whether the user is a member of the required group.
- Whether PIM activation is required.
- Whether the role assignment has become effective.
- Whether a deny assignment is blocking access.

### Scenario 2 - User Has Contributor Access but Cannot Assign Roles

Contributor access allows users to manage resources.

It does not normally allow users to create Azure RBAC role assignments.

I would check whether an approved access administrator can assign the required role.

I would not provide Owner access just to resolve this issue.

### Scenario 3 - User Is Blocked by Conditional Access

I would check:

- Microsoft Entra sign-in logs
- Conditional Access policy results
- MFA registration and authentication status
- Device compliance status
- User location and sign-in conditions
- Applicable risk-based policies

I would identify the policy causing the issue before making any changes.

### Scenario 4 - Application Cannot Access Key Vault

I would check:

- Whether managed identity is enabled.
- Whether the correct identity is being used.
- Whether the required Key Vault role is assigned.
- Whether the vault uses Azure RBAC.
- Whether the role assignment has become effective.
- Whether the Key Vault firewall is blocking access.
- Whether the Private Endpoint and DNS are working.
- Whether the application is requesting the correct access token.

### Scenario 5 - PIM Role Activation Is Failing

I would check:

- Eligible role assignment
- Assignment expiry date
- MFA status
- Approval requirement
- Activation duration
- Conditional Access requirements
- Entra licensing

### Scenario 6 - User Can View Storage Account but Cannot Read Blob Data

Azure management permissions and data access permissions are different.

I would check whether the user has the required data-plane role, such as Storage Blob Data Reader.

I would also check storage network access and authentication settings.

## 19. Monitoring and Auditing

The following logs will be reviewed:

| Log Type | Purpose |
|---|---|
| Azure Activity Log | Resource-level management activities |
| Entra Sign-in Logs | User authentication activities |
| Entra Audit Logs | Identity and directory changes |
| PIM Audit History | Privileged role activities |
| Key Vault Diagnostic Logs | Key Vault operations |

Log retention and export options depend on the service, configuration and licensing.

## 20. FinOps Considerations

- Review Entra licensing before configuring premium features.
- Avoid unnecessary paid Defender plans.
- Review Key Vault transaction charges.
- Review Private Endpoint charges.
- Review Log Analytics ingestion and retention costs.
- Use existing approved licences wherever possible.
- Remove temporary lab resources after testing.

## 21. Validation Checklist

- [ ] Entra security groups created
- [ ] Group membership verified
- [ ] RBAC roles assigned
- [ ] Role scope verified
- [ ] Least privilege access tested
- [ ] MFA configuration reviewed
- [ ] Conditional Access tested in Report-only mode
- [ ] PIM configuration validated if licensed
- [ ] Managed identity enabled
- [ ] Key Vault permissions verified
- [ ] Private connectivity tested
- [ ] Defender recommendations reviewed
- [ ] Security logs reviewed
- [ ] Deployment evidence documented

## 22. Implementation Status

| Activity | Status |
|---|---|
| Identity architecture | Documented |
| RBAC access matrix | Prepared |
| Entra group configuration | Planned |
| Azure CLI commands | Prepared |
| MFA strategy | Documented |
| Conditional Access | Planned |
| PIM | Subject to Licence Availability |
| Managed Identity | Planned |
| Key Vault security | Planned |
| Troubleshooting procedures | Documented |
| Actual deployment | Pending |
| Security testing | Pending |

This is an independent Azure portfolio lab.

The configuration steps and commands are prepared for implementation. Actual deployment and testing have not yet been completed.

No employer or customer information is included in this project.

---

Author: Sathish Kumar Yegireddi
