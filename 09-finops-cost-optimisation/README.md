
# Azure FinOps and Cost Optimisation

![Azure](https://img.shields.io/badge/Azure-Cost_Management-0078D4?style=for-the-badge)
![FinOps](https://img.shields.io/badge/FinOps-Cost_Optimisation-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

The main purpose of this module is to monitor Azure spending, identify unnecessary costs and optimise resource usage without affecting application performance.

For this project, I have planned a cost management approach using Azure Cost Management, Azure Advisor, resource tagging, budgets and regular cost reviews.

## 2. Business Scenario

Consider an organisation managing multiple Azure subscriptions and hundreds of cloud resources.

Over a period of time, cloud costs may increase due to:

- Unused virtual machines
- Oversized virtual machines
- Unattached managed disks
- Unused public IP addresses
- Unnecessary backup retention
- High Log Analytics data ingestion
- Unused development resources
- Incorrect storage tiers
- Lack of proper resource tagging

My approach is to identify these resources, check their usage, discuss with the concerned application owners and implement cost optimisation after approval.

The main goal is to reduce unnecessary spending without affecting business operations.

## 3. Proposed FinOps Workflow

```mermaid
flowchart TD
    A[Azure Resources] --> B[Azure Cost Management]
    B --> C[Cost Analysis]
    B --> D[Budgets and Alerts]
    A --> E[Azure Advisor]
    C --> F[Identify Cost Optimisation Opportunities]
    E --> F
    D --> G[Notify Support Team]
    F --> H[Review Resource Usage]
    H --> I[Discuss with Application Owner]
    I --> J[Get Change Approval]
    J --> K[Implement Optimisation]
    K --> L[Validate Application Performance]
    L --> M[Prepare Savings Report]
    M --> B
```

This is the proposed cost optimisation process for this project.

## 4. What is FinOps?

FinOps is a cloud financial management practice.

It helps technical teams, finance teams and business teams work together to manage cloud spending.

The main activities are:

- Understand cloud spending
- Identify unnecessary costs
- Allocate costs to the correct teams
- Optimise resource usage
- Forecast future spending
- Track actual savings

FinOps is a continuous activity. It is not a one-time cost reduction task.

## 5. FinOps Lifecycle

| Phase | Purpose |
|---|---|
| Inform | Understand cloud usage, spending and cost allocation |
| Optimise | Identify and implement cost saving opportunities |
| Operate | Monitor costs regularly and improve the process |

## 6. Azure Cost Management

Azure Cost Management helps monitor and analyse Azure spending.

I can use Cost Analysis to check costs based on:

- Subscription
- Resource group
- Individual resource
- Azure service
- Resource location
- Resource tags
- Daily or monthly usage

This helps identify which resources and services are consuming more budget.

## 7. Azure Portal - Cost Analysis

1. Log in to the Azure Portal.
2. Search for Cost Management + Billing.
3. Select the required subscription or billing scope.
4. Open Cost Analysis.
5. Select the required date range.
6. Group the cost by Service name.
7. Review the services consuming more budget.
8. Group the cost by Resource group.
9. Identify unexpected spending.
10. Export the cost details if required.

I would compare current month spending with previous month spending to identify major changes.

## 8. Actual Cost vs Amortised Cost

| Cost Type | Description |
|---|---|
| Actual Cost | Shows charges based on how they are billed |
| Amortised Cost | Distributes reservation and savings plan commitment costs over the applicable period and usage |

Amortised cost is useful when reviewing the effective cost of resources covered by reservations or savings plans.

## 9. Proposed Budget Configuration

| Component | Configuration |
|---|---|
| Budget Name | budget-enterprise-dev-monthly |
| Scope | rg-enterprise-dev-001 |
| Budget Period | Monthly |
| Example Monthly Budget | INR 1,000 |
| Notification Method | Email |
| Responsible Team | Cloud Administration Team |

### Budget Alert Thresholds

| Threshold | Purpose |
|---|---|
| 50% | Early spending notification |
| 80% | Review current resource usage |
| 100% | Budget limit reached |
| Forecasted 100% | Expected budget limit based on forecast |

The budget amount is an example for this portfolio lab.

Actual budget configuration depends on the subscription billing currency and approved spending limit.

Azure budgets generate notifications. They do not automatically stop resources or prevent additional charges.

## 10. Azure Portal - Create Budget

1. Open Cost Management.
2. Select the required scope.
3. Go to Budgets.
4. Click Add.
5. Enter the budget name.
6. Select Monthly as the reset period.
7. Configure the start and expiry dates.
8. Enter the approved budget amount.
9. Configure alert thresholds.
10. Enter the notification email address.
11. Review and create the budget.

Budget notifications depend on available cost data and may not be immediate.

## 11. Resource Tagging

Resource tags help identify resource ownership, environment and cost allocation.

For this project, I have planned the following tags.

| Tag Name | Example Value |
|---|---|
| Environment | Development |
| Project | Azure-Enterprise-Infrastructure |
| Owner | Cloud-Operations |
| CostCenter | IT-Infrastructure |
| Application | Web-Application |
| ManagedBy | Cloud-Team |
| Criticality | Medium |

Tags can be used in Cost Analysis to understand spending by project, application or department.

Resource tags are not automatically inherited from resource groups unless an appropriate policy or supported cost tag inheritance feature is configured.

## 12. Azure Policy for Cost Governance

Azure Policy can help maintain common resource standards.

### Proposed Policies

| Policy | Purpose |
|---|---|
| Require Environment Tag | Identify resource environment |
| Require CostCenter Tag | Support cost allocation |
| Require Owner Tag | Identify resource responsibility |
| Allowed Locations | Restrict deployment to approved regions |
| Allowed VM SKUs | Restrict deployment to approved VM sizes |
| Inherit Required Tags | Apply required tags using suitable policy configuration |

I would initially review policy compliance using Audit mode wherever suitable.

Deny policies should be enabled only after checking their impact on existing deployment processes.

## 13. Azure Advisor

Azure Advisor provides recommendations to improve Azure resources.

The main recommendation categories include:

- Cost
- Security
- Reliability
- Performance
- Operational Excellence

For this module, I will mainly focus on cost recommendations.

### Common Cost Recommendations

- Resize underutilised virtual machines.
- Shut down unused virtual machines.
- Review reservation opportunities.
- Review savings plan opportunities.
- Identify supported unused resource optimisation opportunities.

I would not implement every recommendation directly.

Before making any change, I would check resource usage, application requirements and business impact.

## 14. Azure Portal - Review Advisor Recommendations

1. Log in to the Azure Portal.
2. Search for Advisor.
3. Select the required subscription.
4. Open Cost recommendations.
5. Review the affected resources.
6. Check the recommended action.
7. Review the estimated savings.
8. Check the resource usage history.
9. Discuss with the application owner.
10. Implement the approved recommendation.
11. Validate application performance.
12. Review actual savings.

## 15. Virtual Machine Right-Sizing

Right-sizing means selecting the correct VM size based on actual workload requirements.

For example, a VM may have 8 vCPUs and 32 GB RAM, but the application may be using only a small portion of the available capacity.

In such cases, a smaller VM size can be considered.

### Sample Right-Sizing Assessment

| Parameter | Sample Value |
|---|---|
| Current VM Size | Standard_D8s_v5 |
| Current vCPU | 8 |
| Current Memory | 32 GB |
| Average CPU | 12% |
| Peak CPU | 30% |
| Average Memory Usage | 35% |
| Proposed VM Size | Standard_D4s_v5 |
| Proposed vCPU | 4 |
| Proposed Memory | 16 GB |
| Review Period | 30 Days |
| Status | Pending Application Owner Approval |

This is a sample assessment, not actual monitoring data.

Before resizing, I would also check:

- Peak memory usage
- Disk IOPS and throughput
- Network performance
- Application dependencies
- Seasonal workload requirements
- VM SKU availability
- Availability zone support
- Possible downtime

Average CPU utilisation alone is not sufficient to decide the correct VM size.

## 16. Azure Portal - Resize Virtual Machine

1. Open the required virtual machine.
2. Review CPU, memory and disk performance.
3. Check the available VM sizes.
4. Confirm the application requirements.
5. Get approval for the proposed size.
6. Schedule the change during an approved maintenance window.
7. Go to Size.
8. Select the approved VM size.
9. Click Resize.
10. Start the VM if required.
11. Verify the operating system and application.
12. Monitor performance after resizing.

Some resize operations may require VM deallocation or restart.

A rollback plan should be available before starting the change.

## 17. Virtual Machine Auto-Shutdown

Development and test VMs may not be required throughout the day.

Auto-shutdown can help reduce unnecessary compute charges.

### Proposed Configuration

| Setting | Value |
|---|---|
| Environment | Development |
| Shutdown Time | 8:00 PM |
| Time Zone | India Standard Time |
| Notification | Enabled |
| Production VMs | Excluded |

### Azure Portal Steps

1. Open the development VM.
2. Go to Auto-shutdown.
3. Enable the feature.
4. Configure the shutdown time.
5. Select the correct time zone.
6. Configure notification if required.
7. Save the configuration.

Auto-shutdown does not automatically start the VM the next morning.

A separate start schedule can be configured if required.

Managed disks and other associated resources may continue to generate charges.

## 18. Identify Unused Resources

Unused resources can increase Azure costs even when applications are no longer using them.

### Common Resources to Review

| Resource | Review Method |
|---|---|
| Virtual Machines | Power state and usage history |
| Managed Disks | Attachment status |
| Public IP Addresses | Resource association |
| Network Interfaces | VM and private endpoint association |
| Snapshots | Age and recovery requirements |
| Storage Accounts | Capacity and transaction activity |
| Load Balancers | Backend usage and traffic |
| Backup Recovery Points | Retention requirements |
| Log Analytics Workspaces | Data ingestion and usage |

An unused resource should not be deleted without checking its dependencies, ownership and recovery requirements.

## 19. Azure Resource Graph Queries

Azure Resource Graph helps query resources across accessible Azure subscriptions.

It is useful for resource inventory and cost optimisation reviews.

### Query 1 - Identify Unattached Managed Disks

```kusto
Resources
| where type =~ "microsoft.compute/disks"
| where tostring(properties.diskState) =~ "Unattached"
| where isempty(managedBy)
| project name, resourceGroup, subscriptionId,
    location, sku = sku.name,
    DiskSizeGB = properties.diskSizeGB
| order by DiskSizeGB desc
```

Purpose:

Identify managed disks that are not currently attached to a virtual machine.

These disks must be reviewed before deletion.

### Query 2 - Identify Unassociated Public IP Addresses

```kusto
Resources
| where type =~ "microsoft.network/publicipaddresses"
| where isempty(properties.ipConfiguration.id)
| where isempty(properties.natGateway.id)
| where isempty(properties.linkedPublicIPAddress.id)
| where isempty(properties.servicePublicIPAddress.id)
| project name, resourceGroup,
    subscriptionId, location, sku = sku.name
```

Purpose:

Identify public IP addresses with no association in the checked properties.

Additional dependency checks are required before deletion.

### Query 3 - Identify Deallocated Virtual Machines

```kusto
Resources
| where type =~ "microsoft.compute/virtualmachines"
| extend PowerState = tostring(
    properties.extended.instanceView.powerState.code)
| where PowerState =~ "PowerState/deallocated"
| project name, resourceGroup,
    subscriptionId, location,
    VMSize = properties.hardwareProfile.vmSize,
    PowerState
```

Purpose:

Identify deallocated virtual machines for further cost and ownership review.

Power state information may not be available for every resource.

### Query 4 - Identify Resources Without Required Tags

```kusto
Resources
| where isempty(tags["Environment"])
    or isempty(tags["CostCenter"])
    or isempty(tags["Owner"])
| project name, type, resourceGroup,
    subscriptionId, tags
```

Purpose:

Identify resources missing the required cost allocation tags.

### Query 5 - Review Virtual Machine Inventory

```kusto
Resources
| where type =~ "microsoft.compute/virtualmachines"
| extend VMSize = tostring(
    properties.hardwareProfile.vmSize)
| summarize VMCount = count()
    by VMSize, location
| order by VMCount desc
```

Purpose:

Understand the number of virtual machines by size and region.

### Query 6 - Review Managed Disk Capacity

```kusto
Resources
| where type =~ "microsoft.compute/disks"
| extend DiskSizeGB = tolong(properties.diskSizeGB)
| summarize TotalCapacityGB = sum(DiskSizeGB),
    DiskCount = count()
    by DiskSKU = tostring(sku.name), location
| order by TotalCapacityGB desc
```

Purpose:

Understand managed disk capacity and disk types across subscriptions.

### Query 7 - Review Resource Count by Environment

```kusto
Resources
| extend Environment = tostring(tags["Environment"])
| summarize ResourceCount = count() by Environment
| order by ResourceCount desc
```

Purpose:

Understand resource distribution across development, test and production environments.

These queries identify resource inventory and optimisation candidates.

They do not directly provide actual billing amounts.

## 20. Azure CLI - Cost Optimisation Review

Prerequisites:

- Azure CLI installed
- Correct subscription selected
- Required read permissions
- Azure Resource Graph extension if required

### Check Current Subscription

```bash
az account show --output table
```

### List Azure Advisor Cost Recommendations

```bash
az advisor recommendation list \
  --category Cost \
  --output table
```

### List Unattached Managed Disks

```bash
az disk list \
  --query "[?diskState=='Unattached'].{Name:name,ResourceGroup:resourceGroup,SizeGB:diskSizeGb}" \
  --output table
```

### Review Virtual Machine Power States

```bash
az vm list \
  --show-details \
  --query "[].{Name:name,ResourceGroup:resourceGroup,PowerState:powerState}" \
  --output table
```

### Review Virtual Machine Sizes

```bash
az vm list \
  --query "[].{Name:name,ResourceGroup:resourceGroup,VMSize:hardwareProfile.vmSize}" \
  --output table
```

### Review Resource Tags

```bash
az resource list \
  --resource-group rg-enterprise-dev-001 \
  --query "[].{Name:name,Type:type,Tags:tags}" \
  --output json
```

### Azure Resource Graph Example

```bash
az graph query \
  -q "Resources | where type =~ 'microsoft.compute/disks' | where tostring(properties.diskState) =~ 'Unattached' | project name, resourceGroup, location"
```

These are read-only review commands.

Actual CLI execution and output validation are pending.

## 21. Azure Reservations

Azure Reservations can help reduce costs for eligible resources with predictable long-term usage.

Reservations are generally available with one-year or three-year commitments for supported services.

### Suitable Workloads

- Long-running production virtual machines
- Predictable infrastructure requirements
- Stable workloads
- Supported resources with consistent usage

Before purchasing a reservation, I would check:

- Historical resource usage
- Future workload requirements
- Reservation coverage
- Reservation utilisation
- Region and instance size requirements
- Commitment period
- Applicable purchase and cancellation terms

A reservation should not be purchased only because Azure Advisor recommends it.

The expected usage and business requirements must also be reviewed.

## 22. Azure Savings Plan for Compute

Azure Savings Plan for Compute provides discounted pricing for eligible compute usage based on an hourly spending commitment.

It provides more flexibility across eligible compute services and regions compared with a typical VM reservation.

Savings plans are generally available for one-year or three-year terms.

### Reservations vs Savings Plans

| Feature | Reservations | Savings Plans |
|---|---|---|
| Commitment | Eligible resource usage | Hourly compute spending |
| Duration | 1 or 3 Years | 1 or 3 Years |
| Flexibility | Depends on reservation type | Across eligible compute usage |
| Suitable For | Stable and predictable workloads | Workloads with changing compute requirements |
| Unused Commitment | May result in wasted benefit | May result in wasted benefit |

Actual discounts depend on the selected service, region, term and usage.

For this portfolio lab, no reservation or savings plan purchase is planned.

## 23. Azure Hybrid Benefit

Azure Hybrid Benefit can help reduce licensing costs for eligible workloads.

Organisations with qualifying Windows Server or SQL Server licences may be able to use existing licence benefits in Azure.

Before enabling Azure Hybrid Benefit, I would verify:

- Licence eligibility
- Available licence quantity
- Applicable Software Assurance or subscription rights
- Existing licence usage
- Approval from the licensing team

Azure Hybrid Benefit should not be enabled without confirming licence eligibility.

## 24. Storage Cost Optimisation

Azure Storage costs depend on storage capacity, redundancy, access tier, transactions and data transfer.

### Blob Storage Access Tiers

| Tier | Suitable Usage |
|---|---|
| Hot | Frequently accessed data |
| Cool | Infrequently accessed data |
| Cold | Rarely accessed data |
| Archive | Long-term data that is rarely required |

Archive data must be rehydrated before normal online access.

Retrieval charges and minimum retention requirements must be reviewed before changing storage tiers.

### Proposed Lifecycle Management

| Data Age | Proposed Action |
|---|---|
| After 30 Days | Move eligible data to Cool tier |
| After 90 Days | Move eligible data to Cold tier |
| After 180 Days | Move eligible data to Archive tier |
| Deletion | Based on approved retention policy |

This is an example lifecycle policy for suitable block blob data.

Account type, redundancy, access patterns and tier support must be checked before implementation.

## 25. Managed Disk Cost Optimisation

I would review:

- Unattached managed disks
- Oversized disks
- Disk performance requirements
- Premium SSD usage
- Unnecessary snapshots
- Old recovery disks
- Disk redundancy requirements

A lower-cost disk type can be considered if it meets application performance requirements.

Azure managed disks cannot normally be reduced in size directly.

Disk migration may be required when moving data to a smaller disk.

## 26. Monitoring Cost Optimisation

Log Analytics costs can increase due to unnecessary log collection.

I would review:

- Daily ingestion volume
- High-volume log tables
- Duplicate diagnostic settings
- Unnecessary performance counters
- Application log growth
- Data retention settings
- Log search alert frequency

### KQL - Review Billable Data Ingestion

```kusto
Usage
| where TimeGenerated > ago(30d)
| where IsBillable == true
| summarize IngestedMB = sum(Quantity)
    by DataType
| extend IngestedGB = round(IngestedMB / 1000.0, 2)
| order by IngestedGB desc
```

Purpose:

Identify log tables consuming more billable ingestion volume.

This query should be executed in Log Analytics Workspace, not Azure Resource Graph Explorer.

Required operational and security logs should not be disabled only to reduce costs.

## 27. Backup Cost Optimisation

I would review:

- Protected virtual machines
- Backup storage consumption
- Backup retention policies
- Unnecessary long-term recovery points
- Storage redundancy requirements
- Backup protection for retired resources
- Site Recovery replication costs

Backup retention should follow business and compliance requirements.

Recovery points should not be deleted without approval.

## 28. Sample Monthly Cost Optimisation Report

The following report contains sample values for demonstration.

| Optimisation Activity | Before | After | Monthly Savings |
|---|---:|---:|---:|
| VM Right-Sizing | INR 12,000 | INR 8,000 | INR 4,000 |
| Development VM Scheduling | INR 6,000 | INR 3,500 | INR 2,500 |
| Unattached Disk Cleanup | INR 1,500 | INR 0 | INR 1,500 |
| Storage Optimisation | INR 3,000 | INR 2,000 | INR 1,000 |
| Log Analytics Optimisation | INR 2,500 | INR 1,500 | INR 1,000 |
| Total | INR 25,000 | INR 15,000 | INR 10,000 |

### Sample Savings Calculation

Monthly Savings = Previous Monthly Cost - Optimised Monthly Cost

Monthly Savings = INR 25,000 - INR 15,000

Monthly Savings = INR 10,000

Savings Percentage = (10,000 / 25,000) x 100

Savings Percentage = 40%

Estimated Annual Savings = INR 10,000 x 12

Estimated Annual Savings = INR 1,20,000

These values are only sample calculations.

They are not actual Azure billing data or savings achieved through this project.

Actual savings must be calculated using comparable billing periods and verified usage data.

## 29. Real-Time Troubleshooting Scenarios

### Scenario 1 - Azure Bill Increased Suddenly

I would check:

- Current and previous month costs
- Services consuming more budget
- Newly created resources
- Virtual machine size changes
- Storage consumption
- Network data transfer
- Backup storage growth
- Log Analytics ingestion
- Reservation or savings plan expiry

I would identify the main reason for the cost increase before making any changes.

### Scenario 2 - VM Is Stopped but Charges Are Still Coming

I would check:

- Whether the VM is stopped or deallocated
- Managed disk charges
- Public IP charges
- Backup charges
- Monitoring charges
- Applicable licensing or commitment charges

Stopping a VM from inside the operating system may not stop Azure compute billing.

### Scenario 3 - Azure Advisor Recommends a Smaller VM

I would check:

- CPU usage history
- Peak memory usage
- Disk performance
- Network requirements
- Application owner confirmation
- Future workload requirements
- Maintenance window

I would implement the resize only after approval.

### Scenario 4 - Budget Alert Is Not Received

I would check:

- Budget scope
- Budget amount
- Alert threshold
- Budget period
- Notification email address
- Cost data availability
- Email notification configuration

I would also check whether the budget condition has actually been met.

### Scenario 5 - Reservation Utilisation Is Low

I would check:

- Reservation scope
- Eligible resource usage
- VM region
- VM size flexibility
- Workload shutdown schedules
- Resource migration activities
- Reservation expiry date

I would review available reservation management options with the concerned billing team.

### Scenario 6 - Unattached Disk Found in Production

I would check:

- Disk creation date
- Previous VM association
- Resource tags
- Application owner
- Recent change activities
- Backup and recovery requirements

I would not delete the disk immediately.

After getting approval, I would follow the organisation's resource cleanup procedure.

### Scenario 7 - Storage Cost Increased

I would check:

- Storage capacity growth
- Access tier
- Transaction volume
- Data retrieval charges
- Data transfer charges
- Storage redundancy
- Lifecycle management configuration
- Blob versions and snapshots

I would select the optimisation method based on the actual storage usage.

### Scenario 8 - Cost Increased After Enabling Monitoring

I would check:

- Log Analytics ingestion volume
- Recently enabled diagnostic settings
- Data Collection Rules
- High-volume log tables
- Duplicate log collection
- Data retention settings

I would optimise unnecessary log collection without affecting monitoring requirements.

## 30. Cost Optimisation Change Process

```mermaid
flowchart TD
    A[Identify Cost Saving Opportunity]
    A --> B[Collect Resource Usage Details]
    B --> C[Review Technical Impact]
    C --> D[Discuss with Application Owner]
    D --> E{Approval Received?}
    E -->|No| F[Keep Under Review]
    E -->|Yes| G[Create Change Request]
    G --> H[Prepare Rollback Plan]
    H --> I[Implement Approved Change]
    I --> J[Validate Application Health]
    J --> K[Monitor Resource Performance]
    K --> L[Verify Actual Cost Savings]
    L --> M[Update Monthly FinOps Report]
```

Cost optimisation should not affect application availability or performance.

## 31. Regular FinOps Activities

| Frequency | Activity |
|---|---|
| Daily | Review major cost alerts |
| Weekly | Review Azure Advisor recommendations |
| Weekly | Identify unused resources |
| Monthly | Compare current and previous month costs |
| Monthly | Review reservation and savings plan utilisation |
| Monthly | Prepare cost optimisation report |
| Quarterly | Review tagging and cost governance policies |

## 32. FinOps Best Practices

- Configure budgets and cost alerts.
- Maintain proper resource tags.
- Review Azure Advisor recommendations regularly.
- Monitor unused and underutilised resources.
- Use auto-shutdown for suitable development VMs.
- Select VM sizes based on actual requirements.
- Review storage access patterns.
- Avoid unnecessary log collection.
- Review backup retention regularly.
- Purchase commitments only after usage analysis.
- Get approval before deleting resources.
- Validate application performance after optimisation.
- Track actual savings using billing data.
- Never expose customer billing information in public repositories.

## 33. Validation Checklist

- [ ] Cost Management access verified
- [ ] Monthly budget configured
- [ ] Budget notifications tested
- [ ] Resource tagging verified
- [ ] Azure Policy compliance reviewed
- [ ] Azure Advisor recommendations reviewed
- [ ] VM utilisation reviewed
- [ ] Right-sizing opportunities identified
- [ ] Unattached disks reviewed
- [ ] Unused public IP addresses reviewed
- [ ] Resource Graph queries tested
- [ ] Storage usage reviewed
- [ ] Log Analytics ingestion reviewed
- [ ] Backup costs reviewed
- [ ] Reservation opportunities reviewed
- [ ] Savings plan opportunities reviewed
- [ ] Approved changes implemented
- [ ] Application performance validated
- [ ] Actual savings documented

## 34. Implementation Status

| Activity | Status |
|---|---|
| FinOps workflow | Documented |
| Cost Management strategy | Documented |
| Budget configuration | Planned |
| Resource tagging strategy | Documented |
| Azure Advisor review process | Documented |
| Right-sizing assessment | Sample Prepared |
| Resource Graph queries | Prepared |
| Azure CLI commands | Prepared |
| Reservation and savings plan strategy | Documented |
| Troubleshooting procedures | Documented |
| Monthly savings report | Sample Prepared |
| Actual Azure deployment | Pending |
| Actual cost optimisation | Pending |
| Actual savings validation | Pending |

This is an independent Azure portfolio lab.

The cost optimisation approach, queries, commands and sample reports are prepared for implementation.

Actual Azure billing data and cost savings have not yet been validated.

No employer or customer information is included in this project.

---

Author: Sathish Kumar Yegireddi
