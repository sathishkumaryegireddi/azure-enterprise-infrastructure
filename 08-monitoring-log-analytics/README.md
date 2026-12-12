
# Azure Monitor, Log Analytics, KQL and Alerts

![Azure](https://img.shields.io/badge/Azure-Monitor-0078D4?style=for-the-badge)
![KQL](https://img.shields.io/badge/Log_Analytics-KQL-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

The main purpose of this module is to monitor Azure infrastructure, identify issues, analyse logs and notify the support team whenever an issue occurs.

For this project, I have planned a centralised monitoring solution using Azure Monitor, Log Analytics Workspace, KQL, Azure Monitor Agent and Alert Rules.

## 2. Business Scenario

Consider an application running on two Azure Virtual Machines behind an Azure Load Balancer.

The infrastructure support team should be able to identify issues such as:

- High CPU utilisation
- High memory utilisation
- Low disk space
- Virtual machine unavailability
- Application connectivity issues
- Load Balancer health probe failures
- Backup failures
- Unauthorised resource changes
- Unexpected Azure cost increases

Instead of checking every resource manually, I prefer using a centralised monitoring solution with proper alert rules.

This helps the support team identify issues before they cause a major business impact.

## 3. Proposed Monitoring Architecture

```mermaid
flowchart TD
    VM1[Azure VM 01]
    VM2[Azure VM 02]
    LB[Azure Load Balancer]
    KV[Azure Key Vault]
    SA[Storage Account]

    VM1 --> AMA[Azure Monitor Agent]
    VM2 --> AMA
    DCR[Data Collection Rules] -. Configuration .-> AMA

    AMA --> LAW[Log Analytics Workspace]

    LB --> DS[Diagnostic Settings]
    KV --> DS
    SA --> DS
    DS --> LAW

    VM1 --> METRICS[Azure Monitor Metrics]
    VM2 --> METRICS
    LB --> METRICS

    LAW --> KQL[KQL Queries]
    KQL --> LOGALERT[Log Alert Rules]
    METRICS --> METRICALERT[Metric Alert Rules]

    LOGALERT --> AG[Action Group]
    METRICALERT --> AG

    AG --> EMAIL[Email Notification]
    EMAIL --> TEAM[Cloud Support Team]

    LAW --> WB[Azure Monitor Workbooks]
```

This is the proposed monitoring architecture.

Actual data collection, alert configuration and monitoring validation are pending.

## 4. Azure Monitor

Azure Monitor is used to monitor the availability, performance and health of Azure resources.

It helps collect and analyse monitoring data from Azure resources, operating systems and applications.

The main components are:

- Azure Monitor Metrics
- Azure Monitor Logs
- Log Analytics Workspace
- Azure Monitor Agent
- Data Collection Rules
- Alert Rules
- Action Groups
- Azure Monitor Workbooks
- Application Insights

## 5. Metrics vs Logs

| Feature | Metrics | Logs |
|---|---|---|
| Data Type | Numerical values | Detailed records |
| Example | CPU percentage | Windows event logs |
| Analysis | Metrics Explorer | KQL |
| Usage | Performance monitoring | Detailed troubleshooting |
| Alerts | Metric Alerts | Log Search Alerts |

For example, a CPU metric can show that CPU utilisation is high.

Logs and additional operating system data can help identify the reason behind the high CPU utilisation.

## 6. Proposed Monitoring Configuration

| Component | Configuration |
|---|---|
| Resource Group | rg-enterprise-dev-001 |
| Region | Central India |
| Log Analytics Workspace | law-enterprise-dev-001 |
| Data Collection Rule | dcr-windows-dev-001 |
| Action Group | ag-cloud-support-dev |
| Workspace Retention | 30 Days |
| Monitoring Agent | Azure Monitor Agent |
| Notification Method | Email |
| Monitoring Scope | Enterprise Lab Resources |

The above configuration is prepared for this portfolio lab.

Retention and data collection settings can be changed based on business requirements and cost.

## 7. Log Analytics Workspace

Log Analytics Workspace is used to store and analyse monitoring logs collected from Azure resources and supported operating systems.

Kusto Query Language is used to query the collected data.

Common tables include:

| Table | Purpose |
|---|---|
| Heartbeat | Agent connectivity information |
| Perf | Operating system performance counters |
| Event | Windows event logs |
| Syslog | Linux system logs |
| AzureActivity | Azure resource management activities |
| AzureDiagnostics | Supported Azure resource diagnostic logs |
| SecurityEvent | Windows security events when configured |

The availability of these tables depends on the monitoring configuration and data collection method.

## 8. Azure Portal - Create Log Analytics Workspace

1. Log in to the Azure Portal.
2. Search for Log Analytics workspaces.
3. Click Create.
4. Select the correct subscription.
5. Select rg-enterprise-dev-001.
6. Enter law-enterprise-dev-001.
7. Select Central India as the region.
8. Click Review + create.
9. Create the workspace.
10. Review retention and pricing settings.

## 9. Azure Monitor Agent

Azure Monitor Agent is used to collect monitoring data from supported Windows and Linux machines.

It can collect:

- Windows event logs
- Linux Syslog
- Performance counters
- Other supported monitoring data

Azure Monitor Agent works with Data Collection Rules.

The legacy Log Analytics Agent should not be used for new deployments.

## 10. Data Collection Rules

A Data Collection Rule defines what data should be collected and where the collected data should be sent.

For example, I can configure a Data Collection Rule to collect Windows system events and performance counters from both application servers.

### Proposed Data Collection

| Data Source | Configuration |
|---|---|
| Windows System Events | Critical, Error and Warning |
| Windows Application Events | Critical, Error and Warning |
| CPU | Processor utilisation |
| Memory | Available memory |
| Disk | Free disk space |
| Collection Interval | 60 Seconds |
| Destination | law-enterprise-dev-001 |

I prefer collecting only the required monitoring data instead of collecting unnecessary logs.

This helps reduce Log Analytics ingestion costs.

## 11. Azure Portal - Configure Data Collection Rule

1. Open Azure Monitor.
2. Go to Data Collection Rules.
3. Click Create.
4. Enter dcr-windows-dev-001.
5. Select the subscription and resource group.
6. Select the appropriate platform type.
7. Add the required virtual machines.
8. Configure Windows event logs.
9. Configure the required performance counters.
10. Select the Log Analytics Workspace as the destination.
11. Review and create the rule.
12. Verify the Azure Monitor Agent installation.
13. Check whether logs are reaching the workspace.

Agent installation, permissions and network connectivity must be verified.

## 12. Diagnostic Settings

Diagnostic Settings are used to send supported Azure resource logs and metrics to different destinations.

Available destinations include:

- Log Analytics Workspace
- Azure Storage Account
- Azure Event Hub

For this project, I have planned to send required resource logs to the central Log Analytics Workspace.

### Proposed Diagnostic Configuration

| Resource | Monitoring Data |
|---|---|
| Azure Load Balancer | Supported metrics and resource logs |
| Azure Key Vault | Audit logs |
| Storage Account | Required service-level resource logs |
| Azure Subscription | Activity Logs |
| Recovery Services Vault | Backup and recovery monitoring logs |

Available log categories depend on the resource type.

Storage resource logs should be configured at the required service level, such as Blob service.

## 13. Azure Portal - Configure Diagnostic Settings

1. Open the required Azure resource.
2. Go to Diagnostic settings.
3. Click Add diagnostic setting.
4. Enter the diagnostic setting name.
5. Select the required log categories.
6. Select metrics if required and supported.
7. Select Send to Log Analytics workspace.
8. Select law-enterprise-dev-001.
9. Click Save.
10. Verify whether data is reaching the workspace.

For subscription-level Activity Logs, configure the export from the Activity Log section.

## 14. Azure CLI - Monitoring Configuration

Prerequisites:

- Azure CLI installed
- Authorised Azure subscription
- Existing resource group
- Required monitoring permissions
- Approved lab budget

### Create Log Analytics Workspace

```bash
az monitor log-analytics workspace create \
  --resource-group rg-enterprise-dev-001 \
  --workspace-name law-enterprise-dev-001 \
  --location centralindia \
  --retention-time 30
```

### Verify Log Analytics Workspace

```bash
az monitor log-analytics workspace show \
  --resource-group rg-enterprise-dev-001 \
  --workspace-name law-enterprise-dev-001 \
  --output table
```

### Get Virtual Machine Resource ID

```bash
VM_ID=$(az vm show \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001 \
  --query id \
  --output tsv)
```

### List Available VM Metrics

```bash
az monitor metrics list-definitions \
  --resource "$VM_ID" \
  --output table
```

### Check CPU Utilisation

```bash
az monitor metrics list \
  --resource "$VM_ID" \
  --metric "Percentage CPU" \
  --interval PT5M \
  --aggregation Average
```

The commands are prepared for this lab.

Actual execution and output validation are pending.

## 15. Kusto Query Language (KQL)

KQL is used to query and analyse data stored in Log Analytics Workspace.

I can use KQL to check server availability, performance issues, operating system errors and Azure resource changes.

### Query 1 - Check Connected Servers

```kusto
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| order by LastHeartbeat desc
```

Purpose:

Identify servers that have recently sent heartbeat data to the workspace.

### Query 2 - Identify Servers with Missing Heartbeats

```kusto
Heartbeat
| where TimeGenerated > ago(24h)
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| where LastHeartbeat < ago(5m)
| order by LastHeartbeat asc
```

Purpose:

Identify previously reporting servers that have not sent heartbeat data for more than five minutes.

A missing heartbeat does not always mean that the VM is down.

Agent failure or network connectivity issues can also cause this problem.

Servers that have never reported or have been missing for more than the selected lookback period require separate inventory-based monitoring.

### Query 3 - Check Average CPU Utilisation

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| where InstanceName == "_Total"
| summarize AvgCPU = round(avg(CounterValue), 2)
    by Computer, bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

Purpose:

Check average CPU utilisation for each monitored Windows server.

### Query 4 - Identify High CPU Utilisation

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| where InstanceName == "_Total"
| summarize AvgCPU = avg(CounterValue)
    by Computer, bin(TimeGenerated, 5m)
| where AvgCPU > 80
| order by AvgCPU desc
```

Purpose:

Identify servers where average CPU utilisation is above 80 percent during a five-minute period.

### Query 5 - Check Available Memory

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Memory"
| where CounterName == "Available MBytes"
| summarize AvgAvailableMemoryMB = avg(CounterValue)
    by Computer, bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

Purpose:

Check available memory on monitored Windows servers.

### Query 6 - Identify Low Disk Space

```kusto
Perf
| where TimeGenerated > ago(30m)
| where ObjectName == "LogicalDisk"
| where CounterName == "% Free Space"
| where InstanceName != "_Total"
| summarize arg_max(TimeGenerated, CounterValue)
    by Computer, InstanceName
| where CounterValue < 15
| project Computer, Drive = InstanceName,
    FreeSpacePercent = round(CounterValue, 2),
    TimeGenerated
| order by FreeSpacePercent asc
```

Purpose:

Identify server drives with less than 15 percent free disk space.

### Query 7 - Check Windows System Errors

```kusto
Event
| where TimeGenerated > ago(24h)
| where EventLog == "System"
| where EventLevelName in~ ("Error", "Critical")
| project TimeGenerated, Computer,
    EventID, Source, RenderedDescription
| order by TimeGenerated desc
```

Purpose:

Identify critical and error events from the Windows System event log.

### Query 8 - Check Application Errors

```kusto
Event
| where TimeGenerated > ago(24h)
| where EventLog == "Application"
| where EventLevelName in~ ("Error", "Critical")
| project TimeGenerated, Computer,
    EventID, Source, RenderedDescription
| order by TimeGenerated desc
```

Purpose:

Identify application-related errors recorded in Windows event logs.

### Query 9 - Check Failed Azure Operations

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue =~ "Failure"
| project TimeGenerated, Caller,
    OperationNameValue, ResourceGroup,
    ActivityStatusValue, CorrelationId
| order by TimeGenerated desc
```

Purpose:

Identify failed Azure resource management operations.

### Query 10 - Check Resource Deletion Operations

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| where OperationNameValue endswith "/delete"
| where ActivityStatusValue =~ "Success"
| project TimeGenerated, Caller,
    OperationNameValue, ResourceGroup,
    ResourceId
| order by TimeGenerated desc
```

Purpose:

Identify successful resource deletion activities and the identity that performed them.

### Query 11 - Check RBAC Changes

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| where OperationNameValue in~ (
    "Microsoft.Authorization/roleAssignments/write",
    "Microsoft.Authorization/roleAssignments/delete"
)
| where ActivityStatusValue =~ "Success"
| project TimeGenerated, Caller,
    OperationNameValue, ResourceId,
    ActivityStatusValue
| order by TimeGenerated desc
```

Purpose:

Identify successful Azure RBAC role assignment creation and deletion activities.

### Query 12 - Check Log Ingestion Volume

```kusto
Usage
| where TimeGenerated > ago(7d)
| where IsBillable == true
| summarize IngestedMB = sum(Quantity)
    by DataType
| extend IngestedGB = round(IngestedMB / 1000.0, 2)
| order by IngestedGB desc
```

Purpose:

Identify which log tables are consuming more billable data ingestion volume.

This helps review monitoring costs.

The above queries depend on the required tables, counters and log sources being configured.

All queries must be tested using actual monitoring data.

## 16. Azure Monitor Alerts

Azure Monitor Alerts are used to notify the support team when a configured condition is met.

An alert rule contains:

- Scope
- Signal
- Condition
- Evaluation frequency
- Severity
- Action Group

### Common Alert Types

| Alert Type | Usage |
|---|---|
| Metric Alert | CPU, network and other supported metrics |
| Log Search Alert | KQL-based monitoring conditions |
| Activity Log Alert | Azure resource management activities |
| Service Health Alert | Azure service incidents and maintenance |
| Resource Health Alert | Individual resource availability issues |

## 17. Proposed Alert Configuration

| Alert Name | Condition | Severity |
|---|---|---|
| High CPU | Average CPU above 80% for 15 minutes | Sev 2 |
| High Memory | Available memory below 500 MB for 10 minutes | Sev 2 |
| Low Disk Space | Free disk space below 15% | Sev 2 |
| Missing Heartbeat | No heartbeat for 5 minutes | Sev 1 |
| Load Balancer Backend Issue | Health probe status below expected level | Sev 1 |
| Backup Failure | Failed backup job | Sev 2 |
| Resource Deletion | Successful resource deletion | Sev 2 |
| RBAC Change | Successful role assignment change | Sev 3 |
| Azure Service Issue | Relevant Azure service incident | Sev 1 |

These are proposed thresholds for this lab.

Memory thresholds should be adjusted based on VM size and application requirements.

Alert severity should be decided based on actual business impact.

Missing heartbeat monitoring requires a suitable query and evaluation design to detect missing servers reliably.

## 18. Alert Severity Levels

| Severity | Meaning |
|---|---|
| Sev 0 | Critical |
| Sev 1 | Error |
| Sev 2 | Warning |
| Sev 3 | Informational |
| Sev 4 | Verbose |

Azure Monitor alert severity and the organisation's incident priority may be different.

For example, a Sev 1 monitoring alert may become a P1 incident only if the actual business impact meets the P1 criteria.

## 19. Action Groups

An Action Group defines what action should be performed when an alert is triggered.

Supported actions include:

- Email notification
- SMS
- Push notification
- Webhook
- Logic App
- Azure Function
- Automation Runbook

For this project, I have planned email notifications to the cloud support team.

Automated remediation can be considered after proper testing and approval.

### Azure Portal - Create Action Group

1. Open Azure Monitor.
2. Go to Alerts.
3. Select Action groups.
4. Click Create.
5. Select the subscription and resource group.
6. Enter ag-cloud-support-dev.
7. Enter a suitable display name.
8. Configure email notification.
9. Enter the authorised email address.
10. Review and create the Action Group.
11. Test the notification.

Personal or company email addresses should not be exposed in public project files.

## 20. Azure Portal - Create High CPU Alert

1. Open the required virtual machine.
2. Go to Monitoring.
3. Select Alerts.
4. Click Create alert rule.
5. Verify the resource scope.
6. Select Percentage CPU as the signal.
7. Select Average aggregation.
8. Set the threshold to 80 percent.
9. Configure a 15-minute lookback period.
10. Configure a 5-minute evaluation frequency.
11. Select the existing Action Group.
12. Select Severity 2.
13. Enter the alert rule name.
14. Review and create the alert.
15. Validate the alert notification.

This alert checks average CPU utilisation over the selected period.

It does not mean CPU must remain above 80 percent every second during that period.

## 21. Azure CLI - Create High CPU Alert

The virtual machine and Action Group must already exist.

```bash
VM_ID=$(az vm show \
  --resource-group rg-enterprise-dev-001 \
  --name vm-web-dev-001 \
  --query id \
  --output tsv)

AG_ID=$(az monitor action-group show \
  --resource-group rg-enterprise-dev-001 \
  --name ag-cloud-support-dev \
  --query id \
  --output tsv)
```

### Create Metric Alert

```bash
az monitor metrics alert create \
  --name alert-vm01-high-cpu \
  --resource-group rg-enterprise-dev-001 \
  --scopes "$VM_ID" \
  --condition "avg Percentage CPU > 80" \
  --window-size 15m \
  --evaluation-frequency 5m \
  --severity 2 \
  --action "$AG_ID" \
  --description "High CPU utilisation on VM-01"
```

### Verify Alert Rules

```bash
az monitor metrics alert list \
  --resource-group rg-enterprise-dev-001 \
  --output table
```

The same monitoring approach can be followed for the second virtual machine.

Actual CLI execution is pending.

## 22. Azure Service Health vs Resource Health

| Service | Purpose |
|---|---|
| Azure Status | Public information about Azure service availability |
| Azure Service Health | Service incidents and maintenance affecting selected subscriptions |
| Azure Resource Health | Health information for individual Azure resources |

If multiple Azure resources are affected at the same time, I would also check Azure Service Health before making unnecessary infrastructure changes.

## 23. Azure Monitor Workbooks

Azure Monitor Workbooks are used to present monitoring information in a single view.

For this project, I have planned a workbook with the following sections:

- Virtual machine availability
- CPU utilisation
- Available memory
- Disk space
- Load Balancer health
- Backup status
- Active alerts
- Failed Azure operations
- Log ingestion volume

This helps the support team review infrastructure health without opening every resource separately.

## 24. Application Insights

Application Insights is an application performance monitoring feature of Azure Monitor.

It helps monitor:

- Application response time
- Failed requests
- Application exceptions
- Dependency failures
- Availability tests
- Application performance

Application Insights requires suitable application instrumentation.

It is planned as a future enhancement for this infrastructure lab.

## 25. Real-Time Troubleshooting Scenarios

### Scenario 1 - High CPU Utilisation

I would check:

- Azure Monitor CPU metrics
- Duration of high CPU utilisation
- Task Manager or operating system performance tools
- Processes consuming more CPU
- Application workload
- Recent application changes
- Scheduled jobs
- VM size and capacity

I would identify the process causing high CPU before restarting the server or increasing the VM size.

### Scenario 2 - High Memory Utilisation

I would check:

- Available memory
- Memory consumption by individual processes
- Application memory usage
- Paging activity
- Recent application changes
- Possible memory leaks
- VM memory capacity

Increasing the VM size should not be the first troubleshooting step.

I would first identify the actual reason for high memory utilisation.

### Scenario 3 - Low Disk Space

I would check:

- Which drive has low free space
- Application log files
- Temporary files
- Old installation files
- Backup files
- Disk growth trend

After checking the impact, I would clean up approved files or increase the disk size if required.

I would never delete application or system files without proper approval.

### Scenario 4 - Virtual Machine Not Sending Logs

I would check:

- VM power state
- Azure Monitor Agent status
- Agent extension provisioning status
- Data Collection Rule association
- Workspace configuration
- Required network connectivity
- Data collection configuration
- Latest heartbeat records

I would identify whether the issue is with the VM, monitoring agent or data collection configuration.

### Scenario 5 - Alert Triggered but Email Not Received

I would check:

- Alert rule status
- Fired alert history
- Action Group configuration
- Email address
- Notification preferences
- Spam or junk folder
- Alert processing rules
- Action Group test results

I would test the Action Group before recreating the alert rule.

### Scenario 6 - Load Balancer Backend Is Unhealthy

I would check:

- Backend VM availability
- Application service status
- Health probe configuration
- Health probe port
- NSG rules
- Windows Firewall or Linux firewall
- Backend pool configuration
- Application response on the configured probe endpoint

A running VM does not always mean the application is healthy.

### Scenario 7 - Log Analytics Cost Increased Suddenly

I would check:

- Daily data ingestion volume
- Tables consuming more data
- Recent diagnostic setting changes
- Data Collection Rule changes
- Unnecessary event collection
- Duplicate log collection
- Retention configuration
- Application log growth

I would optimise unnecessary log collection without affecting required security and operational monitoring.

### Scenario 8 - Azure Resource Deleted Unexpectedly

I would check:

- Azure Activity Log
- Operation name
- Caller identity
- Operation status
- Resource ID
- Correlation ID
- Change request or approval details

After identifying the activity, I would check available recovery options and inform the concerned team.

## 26. Incident Management Approach

```mermaid
flowchart TD
    A[Monitoring Alert Triggered]
    A --> B[Check Alert Details]
    B --> C[Identify Affected Resource]
    C --> D[Check Business Impact]
    D --> E[Create or Update Incident]
    E --> F[Analyse Metrics and Logs]
    F --> G[Identify Root Cause]
    G --> H[Perform Approved Corrective Action]
    H --> I[Validate Resource and Application Health]
    I --> J[Update Incident and Document Findings]
    J --> K[Close Incident After Confirmation]
```

For major incidents, communication and escalation should follow the organisation's incident management process.

## 27. Sample Incident Record

The following is a sample troubleshooting scenario prepared for this portfolio.

| Field | Sample Details |
|---|---|
| Incident ID | LAB-INC-001 |
| Resource | vm-web-dev-001 |
| Issue | High CPU Utilisation |
| Observed CPU | 92% |
| Alert Threshold | 80% |
| Business Impact | Application response time increased |
| Possible Root Cause | Background process consuming CPU |
| Proposed Action | Review process and perform approved corrective action |
| Validation | Check CPU and application response after remediation |
| Status | Sample Scenario - Not Executed |

This is an example incident record.

It is not an actual production incident or a completed lab test.

## 28. Monitoring Security Best Practices

- Provide monitoring access based on job responsibilities.
- Use Monitoring Reader wherever read-only access is sufficient.
- Restrict access to sensitive log data.
- Avoid storing passwords or secrets in application logs.
- Use secure monitoring agent connectivity.
- Review diagnostic settings regularly.
- Monitor resource deletion and access changes.
- Protect monitoring configurations from unauthorised changes.
- Never upload actual customer logs to public repositories.

## 29. FinOps Considerations

Azure monitoring services may generate charges based on data ingestion, retention, alert rules and other monitoring features.

To control monitoring costs:

- Collect only required logs.
- Avoid duplicate data collection.
- Configure suitable retention periods.
- Review high-volume log tables.
- Use appropriate metric alerts where suitable.
- Review log search alert frequency.
- Review notification charges.
- Monitor Application Insights data volume.
- Configure Azure budgets and cost alerts.
- Review workspace usage regularly.

A workspace daily cap can help limit some ingestion costs, but it may also cause monitoring data loss.

It should not be configured without checking the operational impact.

## 30. Validation Checklist

- [ ] Log Analytics Workspace created
- [ ] Azure Monitor Agent installed
- [ ] Data Collection Rule created
- [ ] Data Collection Rule associated with both VMs
- [ ] Heartbeat data verified
- [ ] CPU performance data verified
- [ ] Memory performance data verified
- [ ] Disk performance data verified
- [ ] Windows event logs verified
- [ ] Diagnostic Settings configured
- [ ] Azure Activity Logs exported
- [ ] KQL queries tested
- [ ] Action Group created
- [ ] Email notification tested
- [ ] CPU alert configured
- [ ] Log-based alerts configured
- [ ] Service Health alerts configured
- [ ] Resource Health alerts configured
- [ ] Monitoring workbook created
- [ ] Monitoring costs reviewed
- [ ] Actual test evidence documented

## 31. Implementation Status

| Activity | Status |
|---|---|
| Monitoring architecture | Documented |
| Log Analytics Workspace | Planned |
| Azure Monitor Agent | Planned |
| Data Collection Rules | Prepared |
| Diagnostic Settings | Planned |
| KQL Queries | Prepared |
| Azure CLI Commands | Prepared |
| Alert Configuration | Planned |
| Action Group | Planned |
| Monitoring Workbook | Planned |
| Troubleshooting Procedures | Documented |
| Sample Incident Record | Prepared |
| Actual Azure Deployment | Pending |
| Monitoring Validation | Pending |

This is an independent Azure portfolio lab.

The architecture, configuration steps, commands and troubleshooting procedures are prepared for implementation.

Actual deployment, monitoring data collection and alert testing have not yet been completed.

No employer or customer information is included in this project.

---

Author: Sathish Kumar Yegireddi
