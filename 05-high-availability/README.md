
# Azure Load Balancer and High Availability

![Azure](https://img.shields.io/badge/Azure-Load_Balancer-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

The main purpose of this setup is to distribute application traffic between two Azure Virtual Machines and keep the application available even if one VM goes down.

For this lab, I have planned an Azure Standard Load Balancer with two backend VMs in different availability zones.

## 2. Business Scenario

Consider an application hosted on a single Azure VM.

If the VM goes down due to an OS issue, application failure or maintenance activity, users may not be able to access the application.

To reduce this risk, I have planned two VMs behind an Azure Load Balancer.

If one VM becomes unhealthy, the Load Balancer will send new connections to the available healthy VM.

## 3. Architecture

```mermaid
flowchart TD
    USER[Internet Users] --> PIP[Standard Public IP]
    PIP --> LB[Azure Standard Load Balancer]

    LB --> RULE[Load Balancing Rule - TCP 80]
    LB --> PROBE[Health Probe - TCP 80]

    subgraph VNET["Virtual Network - 10.0.0.0/16"]
        subgraph WEB["Web Subnet - 10.0.1.0/24"]
            subgraph Z1["Availability Zone 1"]
                VM1["vm-web-dev-001 - 10.0.1.4"]
            end

            subgraph Z2["Availability Zone 2"]
                VM2["vm-web-dev-002 - 10.0.1.5"]
            end
        end
    end

    RULE --> VM1
    RULE --> VM2

    PROBE -. Health Check .-> VM1
    PROBE -. Health Check .-> VM2
```

This is the proposed architecture. Actual Azure deployment and testing are pending.

## 4. Load Balancer Configuration

| Component | Configuration |
|---|---|
| Resource Group | rg-enterprise-dev-001 |
| Region | Central India |
| Load Balancer Name | lb-web-dev-001 |
| SKU | Standard |
| Type | Public |
| Public IP Name | pip-web-dev-001 |
| Public IP Allocation | Static |
| Frontend Name | frontend-web |
| Backend Pool | backend-web |
| Health Probe | probe-http |
| Probe Protocol | TCP |
| Probe Port | 80 |
| Probe Interval | 5 Seconds |
| Load Balancing Rule | rule-http |
| Frontend Port | 80 |
| Backend Port | 80 |
| Protocol | TCP |
| Session Persistence | None |

Region and zone support must be checked before deployment.

## 5. Main Components of Azure Load Balancer

| Component | Purpose |
|---|---|
| Frontend IP | Receives incoming traffic |
| Backend Pool | Contains the backend VM network interfaces |
| Health Probe | Checks whether the backend service is responding |
| Load Balancing Rule | Defines how traffic is forwarded |
| Inbound NAT Rule | Maps a frontend port to a specific backend instance |
| Outbound Rule | Provides outbound connectivity when configured |

Inbound NAT rules are not required for this lab.

## 6. Backend Virtual Machines

| VM Name | Private IP | Availability Zone |
|---|---|---|
| vm-web-dev-001 | 10.0.1.4 | Zone 1 |
| vm-web-dev-002 | 10.0.1.5 | Zone 2 |

Both VMs will be connected to the same web subnet.

Backend VMs will not have individual public IP addresses.

The same web application must be available on both VMs.

## 7. How Load Balancer Works

1. The user accesses the frontend public IP.
2. The Load Balancer receives the incoming connection.
3. The load balancing rule forwards the connection to a healthy backend VM.
4. The health probe checks the configured backend port.
5. If one VM becomes unhealthy, new connections are sent to the healthy VM.
6. Once the failed VM becomes healthy again, it can receive new connections.

Azure Load Balancer uses a hash-based distribution method. It does not guarantee round-robin distribution for every request.

## 8. Azure Portal Configuration

### Step 1 - Create Public IP

1. Log in to the Azure Portal.
2. Search for Public IP addresses.
3. Click Create.
4. Select the correct subscription and resource group.
5. Enter pip-web-dev-001.
6. Select Standard SKU.
7. Select Static allocation.
8. Select zone-redundant configuration if supported.
9. Review and create.

### Step 2 - Create Load Balancer

1. Search for Load balancers.
2. Click Create.
3. Select rg-enterprise-dev-001.
4. Enter lb-web-dev-001.
5. Select Standard SKU.
6. Select Public as the type.
7. Configure the frontend using the existing public IP.
8. Review and create.

### Step 3 - Configure Backend Pool

1. Open the Load Balancer.
2. Go to Backend pools.
3. Click Add.
4. Enter backend-web.
5. Select the existing virtual network.
6. Add both VM network interfaces.
7. Save the configuration.

### Step 4 - Configure Health Probe

1. Go to Health probes.
2. Click Add.
3. Enter probe-http.
4. Select TCP as the protocol.
5. Enter port 80.
6. Set the interval to 5 seconds.
7. Save the configuration.

### Step 5 - Configure Load Balancing Rule

1. Go to Load balancing rules.
2. Click Add.
3. Enter rule-http.
4. Select the frontend IP.
5. Select backend-web.
6. Select TCP protocol.
7. Enter frontend port 80.
8. Enter backend port 80.
9. Select probe-http.
10. Set session persistence to None.
11. Save the configuration.

Outbound connectivity will be configured separately based on the lab requirement and approved budget.

## 9. Azure CLI Configuration

Prerequisites:

- Azure CLI installed
- Correct Azure subscription selected
- Existing resource group
- Existing virtual network and subnet
- Two backend virtual machines
- Approved deployment budget

### Create Standard Public IP

```bash
az network public-ip create \
  --resource-group rg-enterprise-dev-001 \
  --name pip-web-dev-001 \
  --location centralindia \
  --sku Standard \
  --allocation-method Static \
  --zone 1 2 3
```

Validate availability zone support before running this command.

### Create Standard Load Balancer

```bash
az network lb create \
  --resource-group rg-enterprise-dev-001 \
  --name lb-web-dev-001 \
  --location centralindia \
  --sku Standard \
  --public-ip-address pip-web-dev-001 \
  --frontend-ip-name frontend-web \
  --backend-pool-name backend-web
```

### Create Health Probe

```bash
az network lb probe create \
  --resource-group rg-enterprise-dev-001 \
  --lb-name lb-web-dev-001 \
  --name probe-http \
  --protocol Tcp \
  --port 80 \
  --interval 5
```

### Create Load Balancing Rule

```bash
az network lb rule create \
  --resource-group rg-enterprise-dev-001 \
  --lb-name lb-web-dev-001 \
  --name rule-http \
  --protocol Tcp \
  --frontend-port 80 \
  --backend-port 80 \
  --frontend-ip-name frontend-web \
  --backend-pool-name backend-web \
  --probe-name probe-http \
  --load-distribution Default \
  --disable-outbound-snat true
```

### Add VM-01 to Backend Pool

```bash
az network nic ip-config address-pool add \
  --resource-group rg-enterprise-dev-001 \
  --nic-name nic-web-dev-001 \
  --ip-config-name ipconfig1 \
  --lb-name lb-web-dev-001 \
  --address-pool backend-web
```

### Add VM-02 to Backend Pool

```bash
az network nic ip-config address-pool add \
  --resource-group rg-enterprise-dev-001 \
  --nic-name nic-web-dev-002 \
  --ip-config-name ipconfig1 \
  --lb-name lb-web-dev-001 \
  --address-pool backend-web
```

Verify the actual NIC IP configuration names before executing these commands.

## 10. Web Application Setup

For this lab, I have planned to install Nginx on both Ubuntu VMs.

The web page on each VM will display its hostname. This will help identify which backend VM is serving the request.

The following commands can be executed inside each Ubuntu VM after configuring secure administrative access and outbound connectivity.

```bash
sudo apt update

sudo apt install nginx -y

sudo systemctl enable --now nginx

echo "Response from $(hostname)" | \
  sudo tee /var/www/html/index.html
```

### Verify Nginx Service

```bash
sudo systemctl status nginx
```

### Verify Application Locally

```bash
curl http://localhost
```

The guest OS firewall must allow the required application traffic.

## 11. NSG Configuration

The NSG created in the networking module will be used for this setup.

| Priority | Source | Port | Action |
|---|---|---|---|
| 100 | AzureLoadBalancer | TCP 80 | Allow |
| 110 | Internet | TCP 80 | Allow |
| 4000 | Any | Any | Deny |

The AzureLoadBalancer service tag is used to allow health probe traffic.

Application traffic from internet users is allowed separately.

Direct public SSH and RDP access will not be allowed.

HTTP is used only for this lab. Production applications should use HTTPS.

## 12. High Availability Testing

### Test 1 - Application Availability

Access the Load Balancer public IP from a browser.

Expected result:

The application should be accessible through the Load Balancer.

### Test 2 - Traffic Distribution

Send multiple independent connections to the frontend IP.

Expected result:

Both healthy VMs should be eligible to receive traffic.

Repeated requests from the same client may reach the same VM because of hash-based distribution.

### Test 3 - Application Failure

Stop the Nginx service on VM-01.

```bash
sudo systemctl stop nginx
```

Wait until the health probe detects the failure.

Expected result:

New connections should be handled by VM-02.

### Test 4 - Application Recovery

Start the Nginx service on VM-01.

```bash
sudo systemctl start nginx
```

Expected result:

After the health probe detects recovery, VM-01 should become eligible to receive new connections again.

### Test 5 - VM Failure

Deallocate VM-01 in the approved lab environment.

```bash
az vm deallocate \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001
```

Expected result:

The application should remain accessible through VM-02 after the unhealthy backend is detected.

This test should be performed only in the lab environment.

## 13. Real-Time Troubleshooting Scenarios

### Scenario 1 - Load Balancer Public IP Is Not Working

I would check the following:

- Frontend IP configuration
- Load balancing rule
- Backend pool configuration
- Health probe status
- NSG rules
- Guest OS firewall
- Application service status

### Scenario 2 - Backend VM Is Unhealthy

I would check:

- Whether the VM is running
- Whether Nginx is running
- Whether port 80 is listening
- Whether NSG allows health probe traffic
- Whether the guest OS firewall is blocking traffic
- Whether the correct probe port is configured

Useful Linux commands:

```bash
sudo systemctl status nginx

sudo ss -lntp

curl http://localhost
```

### Scenario 3 - Traffic Is Reaching Only One VM

I would check:

- Health status of both backend VMs
- Backend pool membership
- Session persistence configuration
- Load distribution settings
- Application availability on both VMs

Traffic distribution may also depend on the connection hash.

### Scenario 4 - VM Cannot Access the Internet

I would check:

- Explicit outbound connectivity configuration
- NSG outbound rules
- Effective routes
- DNS resolution
- NAT Gateway or Load Balancer outbound rules, if configured

## 14. Load Balancer vs Application Gateway

| Feature | Azure Load Balancer | Application Gateway |
|---|---|---|
| OSI Layer | Layer 4 | Layer 7 |
| Protocol | TCP and UDP | HTTP and HTTPS |
| URL-Based Routing | No | Yes |
| TLS Termination | No | Yes |
| Web Application Firewall | No | Available with WAF SKU |
| Common Use | Network traffic distribution | Web application traffic management |

For this lab, I selected Azure Standard Load Balancer to demonstrate Layer 4 traffic distribution and backend availability.

## 15. Monitoring

The following Azure Monitor metrics will be reviewed:

- Health Probe Status
- Data Path Availability
- Byte Count
- Packet Count
- SYN Count

These metrics can help identify backend health and traffic-related issues.

## 16. FinOps Considerations

- Review Load Balancer pricing before deployment.
- Review public IP charges.
- Avoid unused frontend IP configurations.
- Deallocate VMs when they are not required.
- Review managed disk and monitoring charges.
- Remove temporary lab resources after testing.

Deallocating the VMs alone does not stop all Azure resource charges.

## 17. Validation Checklist

- [ ] Standard Public IP created
- [ ] Standard Load Balancer created
- [ ] Frontend IP configured
- [ ] Both VMs added to backend pool
- [ ] Health probe configured
- [ ] Load balancing rule configured
- [ ] NSG rules verified
- [ ] Secure administrative access configured
- [ ] Outbound connectivity configured
- [ ] Nginx installed on both VMs
- [ ] Application connectivity tested
- [ ] VM failure scenario tested
- [ ] Application recovery tested
- [ ] Monitoring metrics reviewed
- [ ] Deployment evidence documented

## 18. Implementation Status

| Activity | Status |
|---|---|
| Load Balancer architecture | Documented |
| Frontend configuration | Planned |
| Backend pool configuration | Planned |
| Health probe configuration | Planned |
| Azure CLI commands | Prepared |
| Troubleshooting procedures | Documented |
| Actual Azure deployment | Pending |
| High availability testing | Pending |

The commands and test scenarios are prepared for this portfolio lab. They have not yet been executed against a live Azure subscription.

---

Author: Sathish Kumar Yegireddi
