
<h1 align="center">Azure Enterprise Infrastructure</h1>

<h3 align="center">
Enterprise Cloud Administration | Security | High Availability | FinOps
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Infrastructure-Administration-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-In_Progress-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

---

## 1. Project Overview

This project demonstrates the design and implementation planning of a secure, scalable and cost-effective enterprise infrastructure environment using Microsoft Azure.

The objective is to showcase practical Azure administration, infrastructure management, security, monitoring, high availability, disaster recovery and FinOps skills through an enterprise-style lab.

This is an independent technical portfolio project and does not contain any employer or customer infrastructure information.

## 2. Business Scenario

An organization requires a secure and highly available cloud infrastructure to host its business applications.

The proposed infrastructure must support:

- Secure network communication
- High availability
- Controlled administrative access
- Centralized monitoring
- Backup and disaster recovery
- Resource governance
- Cloud cost optimization
- Operational troubleshooting

## 3. Proposed Architecture

```mermaid
flowchart TD
    U[Internet Users] --> PIP[Public IP]
    PIP --> LB[Azure Standard Load Balancer]

    subgraph VNET["Virtual Network - 10.0.0.0/16"]
        subgraph WEB["Web Subnet - 10.0.1.0/24"]
            NSG[Network Security Group]
            VM1[Virtual Machine 01 - Zone 1]
            VM2[Virtual Machine 02 - Zone 2]
        end

        subgraph MGMT["Management Subnet - 10.0.2.0/24"]
            MG[Reserved Management Network]
        end
    end

    LB --> VM1
    LB --> VM2
    NSG -. Protects .-> VM1
    NSG -. Protects .-> VM2

    VM1 -. Telemetry .-> MON[Azure Monitor]
    VM2 -. Telemetry .-> MON
    MON --> LAW[Log Analytics Workspace]
    MON --> AG[Alerts and Action Groups]

    VM1 -. Backup .-> RSV[Recovery Services Vault]
    VM2 -. Backup .-> RSV

    RBAC[Microsoft Entra ID and RBAC]
    POLICY[Azure Policy and Governance]
    COST[Azure Cost Management]

    RBAC -. Access Control .-> VNET
    POLICY -. Governance .-> VNET
    COST -. Cost Analysis .-> VNET
```

> This diagram represents the proposed architecture. Azure resources have not yet been deployed.

## 4. Azure Resource Configuration

| Resource | Proposed Configuration |
|---|---|
| Resource Group | rg-enterprise-dev-001 |
| Virtual Network | vnet-enterprise-dev-001 |
| VNet Address Space | 10.0.0.0/16 |
| Web Subnet | 10.0.1.0/24 |
| Management Subnet | 10.0.2.0/24 |
| Virtual Machine 01 | vm-web-dev-001 |
| Virtual Machine 02 | vm-web-dev-002 |
| Network Security Group | nsg-web-dev-001 |
| Load Balancer | lb-web-dev-001 |
| Log Analytics Workspace | law-enterprise-dev-001 |
| Recovery Services Vault | rsv-enterprise-dev-001 |

Region, VM SKU and availability zone support will be validated before deployment.

## 5. Project Modules

| Module | Description | Status |
|---|---|---|
| 01 | Architecture Design | Initial Draft |
| 02 | Resource Governance and Naming Standards | Planned |
| 03 | Virtual Network, Subnets and NSG | Planned |
| 04 | Virtual Machines and Storage | Planned |
| 05 | Load Balancer and High Availability | Planned |
| 06 | Identity and Access Management | Planned |
| 07 | Backup and Disaster Recovery | Planned |
| 08 | Azure Monitor and Log Analytics | Planned |
| 09 | FinOps and Cost Optimization | Planned |
| 10 | Troubleshooting and Operational SOPs | Planned |

## 6. Technologies

- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network
- Network Security Groups
- Azure Standard Load Balancer
- Microsoft Entra ID
- Azure RBAC
- Azure Monitor
- Log Analytics and KQL
- Azure Backup
- Azure Policy
- Azure Cost Management
- PowerShell
- Azure CLI
- Git and GitHub

## 7. Security Best Practices

- Follow the principle of least privilege.
- Avoid public IP addresses on backend virtual machines.
- Restrict inbound network traffic using NSGs.
- Use secure administrative access methods.
- Implement role-based access control.
- Enable appropriate monitoring and diagnostic settings.
- Never store credentials or secrets in source code.
- Review security configurations before deployment.

## 8. High Availability Strategy

- Deploy virtual machines across supported availability zones.
- Configure load balancer backend pools.
- Configure application health probes.
- Validate traffic distribution.
- Test application availability during VM failure.

## 9. Monitoring and Operational Strategy

- Monitor CPU, memory and disk utilization.
- Configure appropriate diagnostic settings.
- Configure alerts and action groups.
- Analyze logs using KQL.
- Monitor backup and recovery status.
- Document operational troubleshooting procedures.

## 10. FinOps Strategy

- Select appropriate VM sizes.
- Identify unused resources.
- Review Azure Advisor recommendations.
- Implement resource tagging.
- Configure budgets and cost alerts.
- Review storage and compute utilization.
- Remove temporary lab resources after testing.

## 11. Testing and Validation Plan

| Test Scenario | Expected Result | Status |
|---|---|---|
| Network Connectivity | Approved traffic is allowed | Pending |
| NSG Validation | Unauthorized traffic is blocked | Pending |
| Load Balancer Health Probe | Healthy backend VMs receive traffic | Pending |
| VM Failure Simulation | Healthy backend continues serving traffic | Pending |
| Monitoring Alert | Configured alert is triggered | Pending |
| Backup and Restore | Recovery operation is validated | Pending |
| Cost Review | Resource costs are documented | Pending |

## 12. Cost and Deployment Disclaimer

This project prioritizes free learning resources, architecture documentation and local validation.

Actual Azure deployments may incur charges. Resources will be deployed only after reviewing pricing, subscription limits and the required budget.

Deployment screenshots and test results will be added only after successful validation.

---

## Author

**Sathish Kumar Yegireddi**

Azure Cloud L3 Engineer | Azure DevOps | Infrastructure Automation | FinOps

- [Professional GitHub Profile](https://github.com/sathishkumaryegireddi)
- [LinkedIn](https://www.linkedin.com/in/sathish-kumar-yegireddi-7633b999)
- [MahaCloud](https://mahacloud.pages.dev)

---

<p align="center">
  <b>Secure Infrastructure | Operational Excellence | Cloud Cost Optimization</b>
</p>
