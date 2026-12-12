
# Azure L2/L3 Troubleshooting, SOPs and Root Cause Analysis

![Azure](https://img.shields.io/badge/Azure-Infrastructure_Support-0078D4?style=for-the-badge)
![Support](https://img.shields.io/badge/Support-L2%2FL3-orange?style=for-the-badge)
![ITSM](https://img.shields.io/badge/ITSM-Incident_Management-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

The main purpose of this module is to document a standard troubleshooting approach for Azure infrastructure issues.

I have prepared troubleshooting procedures, incident management workflows, standard operating procedures and sample RCA reports for common Azure infrastructure issues.

The focus is on identifying the issue, reducing business impact, restoring services and preventing repeated incidents.

## 2. Scope

This module covers the following areas:

- Azure Virtual Machines
- Virtual Networks
- Network Security Groups
- Network Connectivity
- Azure Load Balancer
- Managed Disks
- Microsoft Entra ID
- Azure RBAC
- Azure Key Vault
- Azure Backup
- Azure Site Recovery
- Azure Monitor
- Log Analytics
- Azure Cost Management

The troubleshooting procedures are prepared for an independent portfolio lab.

## 3. L1, L2 and L3 Support Responsibilities

| Support Level | Typical Responsibilities |
|---|---|
| L1 | Initial monitoring, ticket creation, basic checks and escalation |
| L2 | Standard troubleshooting, known issue resolution and operational support |
| L3 | Advanced troubleshooting, complex issue resolution, RCA and technical improvements |
| L4 or Vendor | Product-level support and issues requiring vendor involvement |

Support responsibilities may differ from one organisation to another.

## 4. Incident Priority

| Priority | Sample Business Impact |
|---|---|
| P1 - Critical | Major production application unavailable |
| P2 - High | Important functionality affected or major performance issue |
| P3 - Medium | Limited business impact |
| P4 - Low | Minor issue or general support request |

Incident priority should be decided based on business impact and urgency.

The organisation's agreed SLA and incident management process should be followed.

## 5. Incident Management Workflow

```mermaid
flowchart TD
    A[Alert or User Reported Incident]
    A --> B[Create or Update Incident]
    B --> C[Check Business Impact]
    C --> D[Assign Priority]
    D --> E[Initial Investigation]
    E --> F[Analyse Metrics and Logs]
    F --> G{Resolution Available?}
    G -->|Yes| H[Perform Approved Corrective Action]
    G -->|No| I[Escalate to Required Team]
    I --> F
    H --> J[Validate Service Recovery]
    J --> K[Confirm Application Availability]
    K --> L[Update Incident]
    L --> M[Prepare RCA if Required]
    M --> N[Close Incident]
```

During a major incident, restoring the affected service is the first priority.

Detailed root cause analysis can continue after service recovery.

## 6. Standard Troubleshooting Approach

Whenever an infrastructure issue is reported, I would follow these steps:

1. Understand the reported issue.
2. Identify the affected resources.
3. Check the business impact.
4. Review recent changes.
5. Check Azure Service Health.
6. Check resource availability.
7. Analyse monitoring metrics and logs.
8. Identify the possible cause.
9. Perform the approved corrective action.
10. Validate infrastructure and application health.
11. Update the incident with technical findings.
12. Document preventive actions if required.

I would avoid restarting or modifying resources without understanding the issue and possible impact.

## 7. Scenario 1 - Azure Virtual Machine Is Not Accessible

### Possible Causes

- VM is stopped or deallocated.
- Operating system is not responding.
- NSG is blocking traffic.
- Incorrect route configuration.
- Guest operating system firewall issue.
- DNS resolution issue.
- SSH or RDP service issue.
- Authentication failure.

### Troubleshooting Steps

1. Check the VM power state.
2. Check Azure Resource Health.
3. Review Boot Diagnostics.
4. Verify the network interface configuration.
5. Review effective security rules.
6. Review effective routes.
7. Check SSH or RDP service availability.
8. Check the operating system firewall.
9. Verify user credentials and permissions.
10. Review recent configuration changes.

### Azure CLI Commands

```bash
az vm get-instance-view \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001 \
  --query "instanceView.statuses" \
  --output table
```

### Check Effective NSG Rules

```bash
az network nic list-effective-nsg \
  --resource-group rg-enterprise-dev-001 \
  --name nic-web-dev-001 \
  --output json
```

### Check Effective Routes

```bash
az network nic show-effective-route-table \
  --resource-group rg-enterprise-dev-001 \
  --name nic-web-dev-001 \
  --output table
```

### Resolution Approach

Based on the identified issue, I would correct the approved network, operating system or authentication configuration.

I would not open SSH or RDP access to the entire internet as a troubleshooting shortcut.

## 8. Scenario 2 - Linux VM SSH Connection Failed

The primary virtual machines in this project are Ubuntu Linux VMs.

### Troubleshooting Steps

- Check VM power state.
- Check the private IP address.
- Verify secure administrative connectivity.
- Check NSG rules.
- Check effective routes.
- Check SSH service status.
- Check whether port 22 is listening.
- Verify the SSH key and user account.
- Review authentication logs.

### Linux Commands

```bash
sudo systemctl status ssh

sudo ss -lntp

sudo journalctl -u ssh --since "30 minutes ago"

ip addr

ip route
```

These commands can be executed using an approved administrative access method.

## 9. Scenario 3 - Windows VM RDP Connection Failed

This is an additional Windows administration reference scenario.

Windows VMs are not part of the current Ubuntu-based deployment design.

### Troubleshooting Steps

- Check VM power state.
- Check NSG rules.
- Verify RDP connectivity.
- Check Windows Firewall.
- Check Remote Desktop Services.
- Verify user permissions.
- Check Network Level Authentication settings.
- Review Windows event logs.

### PowerShell Commands

```powershell
Get-Service -Name TermService

Get-NetTCPConnection -LocalPort 3389 `
  -State Listen

Get-NetIPConfiguration

Get-WinEvent -LogName System -MaxEvents 20
```

### Test RDP Connectivity

Run from an authorised source machine:

```powershell
Test-NetConnection -ComputerName 10.0.1.4 -Port 3389
```

The IP address is an example for a Windows VM troubleshooting scenario.

## 10. Scenario 4 - Virtual Machine High CPU Utilisation

### Troubleshooting Steps

1. Review Azure Monitor CPU metrics.
2. Check when CPU utilisation started increasing.
3. Identify processes consuming more CPU.
4. Check scheduled jobs.
5. Review recent application changes.
6. Check application workload.
7. Review VM size and available capacity.
8. Check CPU credits if a burstable VM is used.

### Linux Commands

```bash
top

uptime

ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
```

### Windows PowerShell Commands

```powershell
Get-Process |
  Sort-Object CPU -Descending |
  Select-Object -First 10
```

The CPU property in Get-Process shows accumulated CPU time, not current CPU percentage.

For current CPU utilisation, I would use Task Manager or performance counters.

### Resolution Approach

I would identify the process causing high CPU utilisation.

Based on the findings, I would coordinate with the application team or recommend right-sizing if required.

## 11. Scenario 5 - High Memory Utilisation

### Linux Commands

```bash
free -m

vmstat 1 5

ps -eo pid,comm,%mem --sort=-%mem | head
```

### Windows PowerShell Commands

```powershell
Get-Process |
  Sort-Object WorkingSet64 -Descending |
  Select-Object -First 10 Name,Id,WorkingSet64
```

### Troubleshooting Steps

- Check available memory.
- Identify processes consuming more memory.
- Check swap or paging activity.
- Review application memory requirements.
- Check for possible memory leaks.
- Review recent application changes.

I would not increase the VM size without reviewing the actual memory usage.

## 12. Scenario 6 - Virtual Machine Disk Space Is Full

### Linux Commands

```bash
df -h

lsblk

df -i

sudo du -xhd1 /var | sort -h
```

### Windows PowerShell Commands

```powershell
Get-Volume

Get-PSDrive -PSProvider FileSystem
```

### Troubleshooting Steps

1. Identify the affected disk or file system.
2. Check available disk space.
3. Check application log growth.
4. Review temporary files.
5. Review old backup and installation files.
6. Confirm the disk growth trend.
7. Get approval for cleanup or disk expansion.

I would never delete system files or application data without checking the impact.

If a managed disk is expanded, the partition and file system may also need to be extended inside the operating system.

## 13. Scenario 7 - Application Is Not Accessible Through Load Balancer

### Troubleshooting Steps

- Check the Load Balancer frontend IP.
- Verify the backend pool.
- Check backend VM availability.
- Review health probe status.
- Check the load balancing rule.
- Verify NSG rules.
- Check guest operating system firewall.
- Verify application service status.
- Test the application directly from an authorised internal source.

### Linux Commands

```bash
sudo systemctl status nginx

sudo ss -lntp

curl -I http://localhost
```

### Test Backend Connectivity

Run from an authorised machine with network access:

```bash
curl http://10.0.1.4

curl http://10.0.1.5
```

### Check Load Balancer Configuration

```bash
az network lb show \
  --resource-group rg-enterprise-dev-001 \
  --name lb-web-dev-001 \
  --output json
```

A running virtual machine does not always mean that the application is healthy.

## 14. Scenario 8 - Azure Network Connectivity Issue

### Possible Causes

- Incorrect NSG rules
- Incorrect route table
- DNS resolution issue
- VNet peering issue
- Firewall configuration
- Incorrect IP address
- Missing outbound connectivity
- Application port not listening

### Troubleshooting Tools

| Tool | Purpose |
|---|---|
| IP Flow Verify | Check whether NSG rules allow or deny traffic |
| Next Hop | Identify the next hop for a destination |
| Connection Troubleshoot | Check connectivity between supported endpoints |
| Effective Security Rules | Review applied NSG rules |
| Effective Routes | Review applied network routes |
| Packet Capture | Analyse network packets when required |

### Linux Commands

```bash
ip addr

ip route

getent hosts example.com

curl -I https://example.com
```

### Windows PowerShell Commands

```powershell
Get-NetIPConfiguration

Get-NetRoute

Resolve-DnsName example.com

Test-NetConnection example.com -Port 443
```

Network Watcher features may require additional configuration and may generate charges.

## 15. Scenario 9 - Private Endpoint Connectivity Issue

### Troubleshooting Steps

1. Check the Private Endpoint provisioning status.
2. Verify the connection approval status.
3. Check the assigned private IP address.
4. Verify the Private DNS Zone.
5. Check the virtual network link.
6. Verify DNS resolution from the source VM.
7. Check routing and network connectivity.
8. Review resource firewall settings.
9. Verify application authentication and permissions.

### Linux DNS Check

```bash
getent hosts <storage-account-name>.blob.core.windows.net
```

### Windows DNS Check

```powershell
Resolve-DnsName `
  "<storage-account-name>.blob.core.windows.net"
```

From the intended private network, the service hostname should resolve to the expected private IP address when Private DNS is configured correctly.

A Private Endpoint provides private network connectivity.

It does not automatically provide application permissions.

## 16. Scenario 10 - Azure RBAC Access Denied

### Troubleshooting Steps

- Verify the correct Entra tenant.
- Verify the selected subscription.
- Check the assigned Azure role.
- Check the role assignment scope.
- Check security group membership.
- Check PIM activation status.
- Review deny assignments.
- Check whether the required permission is a management-plane or data-plane permission.
- Allow time for role assignment propagation where applicable.

### Azure CLI Commands

```bash
az account show --output table
```

```bash
RG_SCOPE=$(az group show \
  --name rg-enterprise-dev-001 \
  --query id \
  --output tsv)

az role assignment list \
  --scope "$RG_SCOPE" \
  --include-inherited \
  --output table
```

I would provide only the required access instead of assigning unnecessary Owner permissions.

## 17. Scenario 11 - Microsoft Entra ID Sign-In Issue

### Troubleshooting Steps

- Review Microsoft Entra sign-in logs.
- Check the sign-in error code.
- Verify user account status.
- Check MFA registration.
- Review Conditional Access policy results.
- Check device compliance.
- Check sign-in risk where applicable.
- Verify whether the user is blocked.

### Resolution Approach

I would identify the exact authentication or policy issue before modifying the security configuration.

I would not disable MFA or Conditional Access for all users to resolve an individual sign-in issue.

## 18. Scenario 12 - Azure Key Vault Access Failed

### Troubleshooting Steps

- Check Key Vault availability.
- Verify the permission model.
- Check Azure RBAC role assignments.
- Verify the managed identity.
- Check token audience and authentication.
- Review Key Vault firewall settings.
- Verify Private Endpoint connectivity.
- Check Private DNS resolution.
- Review Key Vault diagnostic logs.

### Common Error Types

| Error | Possible Cause |
|---|---|
| 401 | Missing or invalid authentication |
| 403 | Insufficient permissions or network access restriction |
| 404 | Requested resource or secret not found |
| 429 | Request throttling |

The exact error details should be reviewed before deciding the root cause.

## 19. Scenario 13 - Azure VM Backup Failed

### Troubleshooting Steps

- Check the backup job error details.
- Verify VM availability.
- Check Azure VM Agent status.
- Review backup extension status.
- Check snapshot-related errors.
- Verify required network connectivity.
- Review backup policy configuration.
- Check the last successful recovery point.

### Azure CLI Command

```bash
az backup job list \
  --resource-group rg-enterprise-dev-001 \
  --vault-name rsv-backup-dev-001 \
  --output table
```

After resolving the issue, I would retry the backup and verify the recovery point.

## 20. Scenario 14 - Azure Site Recovery Replication Issue

### Troubleshooting Steps

- Check replication health.
- Review replication error details.
- Verify source VM availability.
- Check replication agent status.
- Review cache storage account connectivity.
- Check network connectivity.
- Review disk data change rate.
- Check target region configuration.
- Review the latest available recovery points.

Replication health should be restored and validated before considering the issue resolved.

## 21. Scenario 15 - Azure Monitor Agent Not Sending Logs

### Troubleshooting Steps

- Check VM availability.
- Check Azure Monitor Agent installation.
- Review extension provisioning status.
- Check Data Collection Rule association.
- Verify the Log Analytics Workspace.
- Check required network connectivity.
- Verify the configured data sources.
- Review the latest heartbeat.

### KQL Query

```kusto
Heartbeat
| where TimeGenerated > ago(24h)
| summarize LastHeartbeat = max(TimeGenerated)
    by Computer
| extend MinutesSinceLastHeartbeat =
    datetime_diff("minute", now(), LastHeartbeat)
| order by MinutesSinceLastHeartbeat desc
```

This query shows the latest heartbeat for servers reporting within the selected period.

Additional inventory-based monitoring is required to identify servers that have never reported.

### Linux Agent Status

```bash
sudo systemctl status azuremonitoragent
```

### Check Azure VM Extensions

```bash
az vm extension list \
  --resource-group rg-enterprise-dev-001 \
  --vm-name vm-web-dev-001 \
  --output table
```

## 22. Scenario 16 - Azure Resource Deployment Failed

### Troubleshooting Steps

- Check the deployment error message.
- Review failed deployment operations.
- Check subscription permissions.
- Verify Azure Policy restrictions.
- Check resource provider registration.
- Review subscription quota.
- Check SKU availability.
- Verify resource naming requirements.
- Check resource dependencies.

### Azure CLI Commands

```bash
az deployment group list \
  --resource-group rg-enterprise-dev-001 \
  --output table
```

```bash
az deployment operation group list \
  --resource-group rg-enterprise-dev-001 \
  --name <deployment-name> \
  --output json
```

The exact deployment error code should be identified before retrying the deployment.

## 23. Scenario 17 - Azure Cost Increased Unexpectedly

### Troubleshooting Steps

- Review Azure Cost Analysis.
- Compare current and previous billing periods.
- Identify services consuming more budget.
- Review newly created resources.
- Check VM size changes.
- Check unattached managed disks.
- Review storage consumption.
- Review Log Analytics ingestion.
- Check backup and replication charges.
- Review reservation or savings plan expiry.

After identifying the cost increase, I would discuss the optimisation options with the concerned team.

## 24. Standard Operating Procedures (SOPs)

An SOP provides a standard process for performing operational activities.

It helps maintain consistency and reduce operational mistakes.

### SOP 01 - Virtual Machine Restart

Pre-checks:

- Verify the incident or change request.
- Confirm the affected VM.
- Check application dependencies.
- Confirm business approval.
- Review current monitoring status.

Implementation:

```bash
az vm restart \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001
```

Post-checks:

- Verify VM power state.
- Verify operating system availability.
- Check application service status.
- Check Load Balancer backend health.
- Review monitoring alerts.
- Update the incident or change request.

Restart should be performed only when required and approved.

### SOP 02 - Virtual Machine Resize

Pre-checks:

- Review CPU and memory utilisation.
- Verify application requirements.
- Check SKU availability.
- Check disk and network performance requirements.
- Confirm maintenance window.
- Prepare rollback plan.
- Obtain change approval.

Implementation:

```bash
az vm resize \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001 \
  --size <approved-vm-size>
```

Post-checks:

- Verify the updated VM size.
- Check VM availability.
- Verify application services.
- Review CPU and memory performance.
- Confirm Load Balancer health.
- Update the change request.

Some resize operations may require VM deallocation.

### SOP 03 - Managed Disk Expansion

Pre-checks:

- Identify the affected disk.
- Review current disk usage.
- Confirm the required disk capacity.
- Verify backup availability.
- Check disk expansion limitations.
- Obtain approval.

Implementation:

- Expand the managed disk to the approved size.
- Rescan the disk inside the operating system if required.
- Extend the partition and file system using the supported procedure.

Post-checks:

- Verify Azure disk capacity.
- Verify operating system disk capacity.
- Verify application availability.
- Review monitoring alerts.

Disk expansion may not be directly reversible.

### SOP 04 - NSG Rule Modification

Pre-checks:

- Verify the source and destination.
- Confirm the required protocol and port.
- Review existing NSG rules.
- Check rule priority.
- Obtain security and change approval.

Implementation:

- Add or modify the approved NSG rule.
- Avoid unnecessary public access.
- Document the rule details.

Post-checks:

- Verify effective security rules.
- Test required connectivity.
- Confirm unrelated traffic is not affected.
- Update the change request.

### SOP 05 - Azure RBAC Access Assignment

Pre-checks:

- Verify the access request.
- Confirm the user or group identity.
- Identify the required role.
- Identify the correct scope.
- Obtain approval.

Implementation:

- Assign the approved Azure role.
- Use group-based access wherever possible.
- Configure eligible access through PIM if applicable.

Post-checks:

- Verify the role assignment.
- Confirm the required access.
- Document the approval and assignment details.
- Review access expiry if applicable.

### SOP 06 - Operating System Patching

Pre-checks:

- Review the patching schedule.
- Confirm application owner approval.
- Check VM and application health.
- Verify backup and recovery options.
- Review available disk space.
- Check pending updates.

Implementation:

- Install approved operating system updates.
- Restart the VM if required.
- Patch one backend VM at a time where suitable.

Post-checks:

- Verify operating system availability.
- Verify installed updates.
- Check application services.
- Review Load Balancer health.
- Check monitoring alerts.
- Update the patching report.

Azure Update Manager can be considered for centralised patch management.

### SOP 07 - Unused Resource Cleanup

Pre-checks:

- Identify the unused resource.
- Verify resource ownership.
- Review dependencies.
- Check recent usage.
- Review backup and retention requirements.
- Obtain deletion approval.

Implementation:

- Remove only the approved resource.
- Follow the applicable retention and recovery process.

Post-checks:

- Verify resource deletion.
- Confirm application availability.
- Review related resources.
- Update the inventory.
- Verify cost savings using billing data.

## 25. Incident Management vs Problem Management vs Change Management

| Process | Purpose |
|---|---|
| Incident Management | Restore normal service as quickly as possible |
| Problem Management | Identify and address the underlying cause of incidents |
| Change Management | Implement changes through a controlled approval process |
| Service Request | Fulfil standard user or business requests |

A temporary workaround may resolve an incident.

Problem management helps identify and implement a permanent solution.

## 26. Root Cause Analysis (RCA)

RCA is used to identify the underlying reason for an incident and prevent similar issues from happening again.

A good RCA should contain:

- Incident summary
- Affected resources
- Business impact
- Incident timeline
- Technical findings
- Root cause
- Contributing factors
- Corrective actions
- Preventive actions
- Responsible team
- Validation results

The RCA should be based on actual technical evidence.

## 27. Sample RCA Report

### Incident Details

| Field | Sample Information |
|---|---|
| Incident ID | LAB-INC-002 |
| Priority | P2 - High |
| Affected Resource | vm-web-dev-001 |
| Application | Web Application |
| Issue | Load Balancer backend unhealthy |
| Environment | Development Lab |
| Status | Sample Scenario - Not Executed |

### Incident Summary

The monitoring team received an alert indicating that one of the backend virtual machines was unhealthy.

The second backend VM was available and continued handling new application connections.

### Sample Incident Timeline

All times are illustrative and in IST.

| Time | Activity |
|---|---|
| 10:00 AM | Backend health alert triggered |
| 10:05 AM | Incident assigned to cloud support |
| 10:10 AM | VM and network configuration reviewed |
| 10:15 AM | Nginx service found stopped |
| 10:20 AM | Approved service restart performed |
| 10:25 AM | Backend health and application verified |
| 10:30 AM | Incident updated |

### Sample Technical Findings

- Virtual machine was running.
- NSG rules were correct.
- Load Balancer configuration was correct.
- Health probe was unable to connect to port 80.
- Nginx service was not running.

### Immediate Cause

The backend VM became unhealthy because the Nginx service was stopped.

### Root Cause Status

The reason for the Nginx service stopping has not been established in this sample.

Service logs and recent changes would need to be reviewed before confirming the underlying root cause.

### Sample Corrective Action

Restart the Nginx service after approval.

```bash
sudo systemctl start nginx
```

### Sample Preventive Actions

- Review Nginx service logs.
- Investigate the reason for the service failure.
- Configure suitable application-level monitoring.
- Review service recovery settings.
- Review recent application changes.
- Validate the permanent fix after implementation.

### Sample Validation

- Nginx service running.
- Port 80 listening.
- Load Balancer health probe successful.
- Application accessible.
- Both backend VMs available.

This RCA is a simulated example.

No actual incident, service restart or recovery test has been performed as part of this portfolio project.

## 28. Sample Incident Update

The following is an example incident update prepared for demonstration.

Initial Update:

The application team reported a connectivity issue. Initial checks are in progress. The affected infrastructure components are being reviewed.

Technical Update:

The virtual machine is running. One backend instance is unhealthy due to an application service issue. The required corrective action is being coordinated with the application team.

Resolution Update:

The application service has been restored in this sample scenario. Backend health and application connectivity have been verified as part of the simulated workflow.

Actual incident updates should contain only confirmed technical findings.

## 29. Change Management Checklist

- [ ] Change request created
- [ ] Business impact reviewed
- [ ] Technical impact reviewed
- [ ] Required approvals received
- [ ] Maintenance window confirmed
- [ ] Backup or recovery option verified
- [ ] Implementation plan prepared
- [ ] Rollback plan prepared
- [ ] Change implemented
- [ ] Infrastructure health validated
- [ ] Application health validated
- [ ] Monitoring reviewed
- [ ] Change documentation updated

## 30. Escalation Approach

| Issue Type | Concerned Team |
|---|---|
| Application Service Issue | Application Support Team |
| Network Connectivity Issue | Network Team |
| Authentication Issue | Identity Management Team |
| Database Connectivity Issue | Database Team |
| Security Incident | Security Operations Team |
| Azure Platform Issue | Microsoft Azure Support |
| Cost or Billing Issue | FinOps or Billing Team |

While escalating an issue, I would provide the required technical findings instead of transferring the incident without investigation.

## 31. Microsoft Azure Support Case

When an issue requires Microsoft support, I would collect the following details:

- Subscription details
- Affected resource IDs
- Azure region
- Issue start time in UTC
- Error messages
- Correlation IDs
- Business impact
- Troubleshooting steps already performed
- Relevant monitoring data
- Recent configuration changes

Sensitive information should be shared only through approved support channels.

## 32. Daily Azure Administration Activities

| Frequency | Activity |
|---|---|
| Daily | Review critical monitoring alerts |
| Daily | Review VM and application availability |
| Daily | Review failed backup jobs |
| Daily | Review open incidents |
| Weekly | Review Azure Advisor recommendations |
| Weekly | Review resource health and capacity |
| Monthly | Review Azure costs |
| Monthly | Review access permissions |
| Monthly | Review patch compliance |
| Quarterly | Review backup and DR testing requirements |

The actual frequency depends on business requirements and operational agreements.

## 33. Troubleshooting Best Practices

- Understand the issue before making changes.
- Check business impact and priority.
- Review recent changes.
- Use monitoring data and logs.
- Avoid unnecessary VM restarts.
- Follow least privilege access.
- Obtain required approvals.
- Maintain a rollback plan where applicable.
- Validate application availability after changes.
- Document troubleshooting findings.
- Identify preventive actions.
- Avoid sharing confidential information in public repositories.

## 34. Implementation Status

| Activity | Status |
|---|---|
| Incident management workflow | Documented |
| L2/L3 support responsibilities | Documented |
| Troubleshooting scenarios | 17 Prepared |
| Standard operating procedures | 7 Prepared |
| Linux troubleshooting commands | Prepared |
| Windows PowerShell commands | Prepared |
| Azure CLI commands | Prepared |
| KQL queries | Prepared |
| Sample RCA report | Prepared |
| Change management checklist | Prepared |
| Actual troubleshooting tests | Pending |
| Live incident validation | Pending |

This is an independent Azure portfolio lab.

The troubleshooting procedures, commands, SOPs and sample incident reports are prepared for technical demonstration.

Actual Azure deployment and troubleshooting validation have not yet been completed.

No employer or customer information is included in this project.

---

Author: Sathish Kumar Yegireddi
