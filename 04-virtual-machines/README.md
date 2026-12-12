
# Azure Virtual Machines and Managed Disks

![Azure](https://img.shields.io/badge/Azure-Compute-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

Design a secure, highly available and cost-effective Azure compute infrastructure using virtual machines, managed disks and availability zones.

## 2. Business Requirements

- Highly available application servers
- Secure private network connectivity
- Controlled administrative access
- Reliable operating system and data storage
- Performance monitoring
- Backup and recovery
- Cost-effective compute utilization

## 3. Compute Architecture

```mermaid
flowchart TD
    subgraph WEB["Web Subnet - 10.0.1.0/24"]
        subgraph Z1["Availability Zone 1"]
            NIC1["NIC - 10.0.1.4"]
            VM1["vm-web-dev-001"]
            OS1[OS Managed Disk]
            DATA1[Data Managed Disk]
            NIC1 --> VM1
            VM1 --> OS1
            VM1 --> DATA1
        end

        subgraph Z2["Availability Zone 2"]
            NIC2["NIC - 10.0.1.5"]
            VM2["vm-web-dev-002"]
            OS2[OS Managed Disk]
            DATA2[Data Managed Disk]
            NIC2 --> VM2
            VM2 --> OS2
            VM2 --> DATA2
        end
    end

    LB[Azure Load Balancer] --> NIC1
    LB --> NIC2

    VM1 -. Monitoring .-> MON[Azure Monitor]
    VM2 -. Monitoring .-> MON

    VM1 -. Backup .-> RSV[Recovery Services Vault]
    VM2 -. Backup .-> RSV
```

> Proposed architecture. Resources have not yet been deployed.

## 4. Virtual Machine Configuration

| Component | VM 01 | VM 02 |
|---|---|---|
| VM Name | vm-web-dev-001 | vm-web-dev-002 |
| Region | Central India | Central India |
| Availability Zone | Zone 1 | Zone 2 |
| Operating System | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS |
| Proposed VM Size | Standard_B2s | Standard_B2s |
| Private IP | 10.0.1.4 | 10.0.1.5 |
| Public IP | None | None |
| OS Disk | Standard SSD | Standard SSD |
| Data Disk | Standard SSD - 32 GiB | Standard SSD - 32 GiB |
| Authentication | SSH Key | SSH Key |
| Subnet | snet-web-dev-001 | snet-web-dev-001 |

VM SKU availability, image availability, regional quota and availability zone support must be validated before deployment.

## 5. Managed Disk Types

| Disk Type | Recommended Use Case |
|---|---|
| Standard HDD | Low-cost, infrequently accessed workloads |
| Standard SSD | Development, testing and general workloads |
| Premium SSD | Performance-sensitive production workloads |
| Premium SSD v2 | Workloads requiring configurable performance |
| Ultra Disk | High-performance, low-latency data workloads |

Disk compatibility depends on VM size, region and disk type.

## 6. High Availability Strategy

Availability zones provide physical separation between datacenters within a supported Azure region.

The proposed design places two virtual machines in separate availability zones.

An Azure Standard Load Balancer will distribute application traffic between healthy backend instances.

Availability zones alone do not provide application-level high availability. Application configuration, health probes and failure testing are also required.

## 7. Azure Portal Implementation

### Create Virtual Machine

1. Sign in to the Azure Portal.
2. Search for Virtual machines.
3. Select Create and Azure virtual machine.
4. Select the appropriate subscription.
5. Select rg-enterprise-dev-001.
6. Enter the virtual machine name.
7. Select the approved region.
8. Select the availability zone.
9. Select the operating system image.
10. Select the appropriate VM size.
11. Configure SSH key authentication.
12. Select Standard SSD for the OS disk.
13. Select the existing virtual network.
14. Select snet-web-dev-001.
15. Set Public IP to None.
16. Disable public inbound administrative ports.
17. Review monitoring and management settings.
18. Select Review + create.
19. Validate and create the virtual machine.

Repeat the procedure for the second VM using a different availability zone.

## 8. Azure CLI Implementation

Prerequisites:

- Azure CLI installed
- Authorized Azure subscription
- Existing resource group and virtual network
- Existing web subnet and NSG
- Approved deployment budget
- Existing SSH public key

### Verify VM SKU Availability

```bash
az vm list-skus \
  --location centralindia \
  --size Standard_B2s \
  --output table
```

Review regional restrictions, zone support and subscription quota.

### Create Network Interface for VM 01

```bash
az network nic create \
  --resource-group rg-enterprise-dev-001 \
  --name nic-web-dev-001 \
  --location centralindia \
  --vnet-name vnet-enterprise-dev-001 \
  --subnet snet-web-dev-001 \
  --private-ip-address 10.0.1.4
```

### Create Network Interface for VM 02

```bash
az network nic create \
  --resource-group rg-enterprise-dev-001 \
  --name nic-web-dev-002 \
  --location centralindia \
  --vnet-name vnet-enterprise-dev-001 \
  --subnet snet-web-dev-001 \
  --private-ip-address 10.0.1.5
```

### Create Virtual Machine 01

```bash
az vm create \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001 \
  --location centralindia \
  --nics nic-web-dev-001 \
  --image Ubuntu2404 \
  --size Standard_B2s \
  --zone 1 \
  --admin-username azureadmin \
  --authentication-type ssh \
  --ssh-key-values ~/.ssh/id_rsa.pub \
  --storage-sku StandardSSD_LRS
```

### Create Virtual Machine 02

```bash
az vm create \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-002 \
  --location centralindia \
  --nics nic-web-dev-002 \
  --image Ubuntu2404 \
  --size Standard_B2s \
  --zone 2 \
  --admin-username azureadmin \
  --authentication-type ssh \
  --ssh-key-values ~/.ssh/id_rsa.pub \
  --storage-sku StandardSSD_LRS
```

Validate the image alias and SSH public key path before executing these commands.

## 9. Managed Data Disk Configuration

### Create Data Disk

```bash
az disk create \
  --resource-group rg-enterprise-dev-001 \
  --name disk-web-dev-001-data \
  --location centralindia \
  --size-gb 32 \
  --sku StandardSSD_LRS \
  --zone 1
```

### Attach Data Disk

```bash
az vm disk attach \
  --resource-group rg-enterprise-dev-001 \
  --vm-name vm-web-dev-001 \
  --name disk-web-dev-001-data
```

Repeat for VM 02 using a separate disk in Zone 2.

After attachment, initialize, format and mount the new disk inside the guest operating system.

Verify the correct device before formatting to prevent accidental data loss.

## 10. Virtual Machine Operations

### Start VM

```bash
az vm start \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001
```

### Restart VM

```bash
az vm restart \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001
```

### Deallocate VM

```bash
az vm deallocate \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001
```

### Verify Power State

```bash
az vm get-instance-view \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001 \
  --query "instanceView.statuses[].displayStatus" \
  --output table
```

## 11. VM Power States and Billing

| VM State | Compute Billing |
|---|---|
| Running | Charged |
| Stopped - Allocated | Charged |
| Stopped - Deallocated | Compute charges stopped |

Managed disks, backup storage and other associated resources may continue to incur charges even when a VM is deallocated.

## 12. Security Best Practices

- Avoid public IP addresses on backend VMs.
- Use SSH key authentication.
- Never publish private SSH keys.
- Restrict administrative access.
- Apply the principle of least privilege.
- Review NSG rules and guest OS firewall.
- Implement operating system patch management.
- Enable appropriate disk encryption.
- Review Microsoft Defender for Cloud recommendations.
- Use managed identities where applicable.

Secure administrative access and explicit outbound connectivity must be configured separately before application installation and operational testing.

## 13. Monitoring Strategy

Monitor the following metrics:

- Percentage CPU
- Available memory using guest monitoring
- OS disk utilization
- Data disk utilization
- Disk read and write operations
- Network traffic
- VM availability
- Guest operating system health

Azure Monitor Agent and appropriate Data Collection Rules can be used for supported guest monitoring requirements.

## 14. Troubleshooting Scenarios

| Issue | Troubleshooting Approach |
|---|---|
| VM provisioning failure | Check quota, SKU availability and deployment errors |
| SSH connectivity failure | Check secure access path, NSG, routes and OS firewall |
| VM boot failure | Review Boot Diagnostics and Serial Console |
| High CPU utilization | Review metrics and running processes |
| Disk full | Identify large files and review disk expansion requirements |
| Disk performance issue | Review IOPS, throughput and VM limits |
| VM unavailable | Review Resource Health and Service Health |
| Extension failure | Review extension status and guest agent logs |
| Application unavailable | Verify application service, port and health probe |

## 15. FinOps Recommendations

- Select VM sizes based on workload requirements.
- Review Azure Advisor recommendations.
- Deallocate unused development VMs.
- Configure auto-shutdown where appropriate.
- Identify unattached managed disks.
- Review disk performance requirements.
- Evaluate reservations or savings plans for predictable workloads.
- Configure budgets and cost alerts.
- Remove temporary lab resources after testing.

## 16. Validation Checklist

- [ ] VM SKU availability validated
- [ ] Subscription quota verified
- [ ] Network interfaces created
- [ ] Private IP addresses verified
- [ ] Virtual machines deployed
- [ ] Availability zones verified
- [ ] Managed disks attached
- [ ] Data disks initialized and mounted
- [ ] Secure administrative access validated
- [ ] VM monitoring configured
- [ ] Application connectivity tested
- [ ] Deployment evidence documented
- [ ] Cost reviewed

## 17. Implementation Status

| Activity | Status |
|---|---|
| Compute architecture | Documented |
| VM configuration | Proposed |
| Managed disk configuration | Documented |
| Azure CLI commands | Prepared |
| Security strategy | Documented |
| Troubleshooting procedures | Documented |
| Actual Azure deployment | Pending |
| Testing and validation | Pending |

All commands are proposed implementation examples and have not yet been executed against a live Azure subscription.

---

Author: Sathish Kumar Yegireddi
