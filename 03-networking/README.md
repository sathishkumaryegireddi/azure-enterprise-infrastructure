
# Azure Networking – VNet, Subnets and NSG

![Azure](https://img.shields.io/badge/Azure-Networking-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

Design a secure and scalable Azure virtual network with subnet segmentation, private IP addressing and controlled network communication.

## 2. Business Requirement

The organization requires a network infrastructure that supports:

- Secure application hosting
- Network segmentation
- Private backend virtual machines
- Controlled inbound and outbound traffic
- Load balancer integration
- Network connectivity troubleshooting
- Future infrastructure expansion

## 3. Network Architecture

```mermaid
flowchart TD
    subgraph RG["rg-enterprise-dev-001"]
        subgraph VNET["vnet-enterprise-dev-001 - 10.0.0.0/16"]
            subgraph WEB["Web Subnet - 10.0.1.0/24"]
                NSG[Network Security Group]
                VM1[VM-01 - 10.0.1.4]
                VM2[VM-02 - 10.0.1.5]
                NSG -. Traffic Filtering .-> VM1
                NSG -. Traffic Filtering .-> VM2
            end

            subgraph MGMT["Management Subnet - 10.0.2.0/24"]
                RESERVED[Reserved for Future Use]
            end
        end

        LB[Azure Standard Load Balancer]
        LB --> VM1
        LB --> VM2
    end

    USER[Internet Users] --> LB
```

> Proposed architecture. IP addresses are illustrative and will be validated during deployment.

## 4. Network Configuration

| Component | Configuration |
|---|---|
| Resource Group | rg-enterprise-dev-001 |
| Region | Central India - Proposed |
| Virtual Network | vnet-enterprise-dev-001 |
| Address Space | 10.0.0.0/16 |
| Web Subnet | snet-web-dev-001 |
| Web Subnet CIDR | 10.0.1.0/24 |
| Management Subnet | snet-mgmt-dev-001 |
| Management Subnet CIDR | 10.0.2.0/24 |
| Network Security Group | nsg-web-dev-001 |
| Backend VM Public IP | Not Required |

## 5. IP Address Planning

| Network | CIDR | Total Addresses | Azure Usable Addresses |
|---|---|---:|---:|
| Virtual Network | /16 | 65,536 | Depends on subnet allocation |
| Web Subnet | /24 | 256 | 251 |
| Management Subnet | /24 | 256 | 251 |

Azure reserves five IP addresses in each subnet.

For the web subnet, the reserved addresses are:

- 10.0.1.0 - Network address
- 10.0.1.1 - Default gateway
- 10.0.1.2 - Azure DNS mapping
- 10.0.1.3 - Azure DNS mapping
- 10.0.1.255 - Reserved broadcast address

Usable range: 10.0.1.4 to 10.0.1.254.

## 6. Network Security Group Design

### Proposed Inbound Rules

| Priority | Rule | Source | Port | Protocol | Action |
|---|---|---|---|---|---|
| 100 | Allow-LB-Probe | AzureLoadBalancer | 80 | TCP | Allow |
| 110 | Allow-Web-HTTP | Internet | 80 | TCP | Allow |
| 4000 | Deny-Other-Inbound | Any | Any | Any | Deny |

HTTP is used for basic lab validation only.

For production workloads, HTTPS and an appropriate TLS termination strategy should be implemented.

Direct internet access to SSH and RDP ports is not permitted.

Administrative access will be designed separately using an approved secure access method.

## 7. Azure Portal Implementation

### Create Virtual Network

1. Sign in to the Azure Portal.
2. Search for Virtual networks.
3. Select Create.
4. Select the appropriate subscription.
5. Select rg-enterprise-dev-001.
6. Enter vnet-enterprise-dev-001.
7. Select the approved region.
8. Configure the address space as 10.0.0.0/16.
9. Create the web and management subnets.
10. Review and create.

### Create Network Security Group

1. Search for Network security groups.
2. Select Create.
3. Select the resource group and region.
4. Enter nsg-web-dev-001.
5. Create the required inbound security rules.
6. Associate the NSG with the web subnet.
7. Review effective security rules after VM deployment.

## 8. Azure CLI Implementation

Prerequisites:

- Azure CLI installed
- Authorized Azure subscription
- Existing resource group
- Correct subscription selected

### Create Virtual Network and Web Subnet

```bash
az network vnet create \
  --resource-group rg-enterprise-dev-001 \
  --name vnet-enterprise-dev-001 \
  --location centralindia \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name snet-web-dev-001 \
  --subnet-prefixes 10.0.1.0/24
```

### Create Management Subnet

```bash
az network vnet subnet create \
  --resource-group rg-enterprise-dev-001 \
  --vnet-name vnet-enterprise-dev-001 \
  --name snet-mgmt-dev-001 \
  --address-prefixes 10.0.2.0/24
```

### Create Network Security Group

```bash
az network nsg create \
  --resource-group rg-enterprise-dev-001 \
  --name nsg-web-dev-001 \
  --location centralindia
```

### Allow Load Balancer Health Probe

```bash
az network nsg rule create \
  --resource-group rg-enterprise-dev-001 \
  --nsg-name nsg-web-dev-001 \
  --name Allow-LB-Probe \
  --priority 100 \
  --source-address-prefixes AzureLoadBalancer \
  --destination-port-ranges 80 \
  --protocol Tcp \
  --access Allow \
  --direction Inbound
```

### Allow HTTP Traffic

```bash
az network nsg rule create \
  --resource-group rg-enterprise-dev-001 \
  --nsg-name nsg-web-dev-001 \
  --name Allow-Web-HTTP \
  --priority 110 \
  --source-address-prefixes Internet \
  --destination-port-ranges 80 \
  --protocol Tcp \
  --access Allow \
  --direction Inbound
```

### Deny Other Inbound Traffic

```bash
az network nsg rule create \
  --resource-group rg-enterprise-dev-001 \
  --nsg-name nsg-web-dev-001 \
  --name Deny-Other-Inbound \
  --priority 4000 \
  --source-address-prefixes '*' \
  --destination-port-ranges '*' \
  --protocol '*' \
  --access Deny \
  --direction Inbound
```

### Associate NSG with Web Subnet

```bash
az network vnet subnet update \
  --resource-group rg-enterprise-dev-001 \
  --vnet-name vnet-enterprise-dev-001 \
  --name snet-web-dev-001 \
  --network-security-group nsg-web-dev-001
```

## 9. Validation Commands

### Verify Virtual Network

```bash
az network vnet show \
  --resource-group rg-enterprise-dev-001 \
  --name vnet-enterprise-dev-001 \
  --output table
```

### Verify Subnets

```bash
az network vnet subnet list \
  --resource-group rg-enterprise-dev-001 \
  --vnet-name vnet-enterprise-dev-001 \
  --output table
```

### Verify NSG Rules

```bash
az network nsg rule list \
  --resource-group rg-enterprise-dev-001 \
  --nsg-name nsg-web-dev-001 \
  --output table
```

## 10. Network Troubleshooting

| Issue | Troubleshooting Approach |
|---|---|
| VM connectivity failure | Verify NSG rules, routes and guest OS firewall |
| Load balancer probe failure | Verify application port, probe configuration and NSG |
| Subnet creation failure | Check overlapping CIDR ranges |
| DNS resolution failure | Verify DNS settings and name resolution |
| Unexpected traffic blocking | Review effective security rules and priorities |
| Outbound connectivity failure | Verify outbound connectivity configuration and routes |

### Azure Network Watcher Tools

- IP Flow Verify
- Connection Troubleshoot
- Next Hop
- Effective Security Rules
- Effective Routes

## 11. Security Best Practices

- Avoid public IP addresses on backend virtual machines.
- Restrict unnecessary inbound traffic.
- Apply least privilege to network administration.
- Review NSG rule priorities.
- Avoid overlapping network address spaces.
- Configure explicit outbound connectivity when required.
- Use secure administrative access.
- Review HTTPS and TLS requirements.
- Never publish credentials or confidential network details.

## 12. Validation Checklist

- [ ] Virtual network created
- [ ] Address space validated
- [ ] Web subnet created
- [ ] Management subnet created
- [ ] NSG created
- [ ] NSG rules configured
- [ ] NSG associated with web subnet
- [ ] Network connectivity tested
- [ ] Unauthorized traffic blocked
- [ ] Deployment evidence documented

## 13. Implementation Status

| Activity | Status |
|---|---|
| Network architecture | Documented |
| IP address planning | Documented |
| NSG design | Documented |
| Azure CLI commands | Prepared |
| Troubleshooting procedures | Documented |
| Actual Azure deployment | Pending |
| Connectivity validation | Pending |

The configuration and commands are proposed implementation examples and have not yet been tested against a live Azure subscription.

---

Author: Sathish Kumar Yegireddi
