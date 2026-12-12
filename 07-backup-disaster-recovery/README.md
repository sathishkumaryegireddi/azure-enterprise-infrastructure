
# Azure Backup and Disaster Recovery

![Azure](https://img.shields.io/badge/Azure-Backup-0078D4?style=for-the-badge)
![Azure](https://img.shields.io/badge/Azure-Site_Recovery-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Design_Documented-blue?style=for-the-badge)

## 1. Objective

The main purpose of this module is to protect Azure Virtual Machines from data loss and recover applications during unexpected failures.

For this project, I have planned Azure Backup for VM recovery and Azure Site Recovery for disaster recovery.

## 2. Business Scenario

Consider an application running on two Azure Virtual Machines.

There may be situations where:

- Important files are deleted accidentally.
- The operating system gets corrupted.
- An application update fails.
- A virtual machine becomes unavailable.
- Data is affected by ransomware.
- An entire Azure region becomes unavailable.

High availability alone cannot protect against all these situations.

A proper backup and disaster recovery plan is required to recover the application and its data.

## 3. Proposed Architecture

```mermaid
flowchart TD
    subgraph PRIMARY["Primary Region - Central India"]
        VM1["vm-web-dev-001"]
        VM2["vm-web-dev-002"]
        RSV["Backup Recovery Services Vault"]
        POLICY["Daily Backup Policy"]

        VM1 --> RSV
        VM2 --> RSV
        POLICY --> RSV
    end

    RSV --> RP[Recovery Points]
    RP --> RESTORE[VM or File Recovery]

    subgraph SECONDARY["DR Region - South India"]
        DRVAULT["Site Recovery Services Vault"]
        REPLICA[Replica Managed Disks]
        DRVM[Failover Virtual Machines]
        DRVAULT -. Manages Replication .-> REPLICA
        REPLICA --> DRVM
    end

    VM1 -. ASR Replication .-> REPLICA
    VM2 -. ASR Replication .-> REPLICA
```

This is the proposed architecture.

Actual backup configuration, replication and recovery testing are pending.

## 4. High Availability vs Backup vs Disaster Recovery

| Feature | Purpose |
|---|---|
| High Availability | Keep the application available during individual component failures |
| Azure Backup | Recover deleted, corrupted or lost data |
| Disaster Recovery | Recover workloads in another location during a major failure |
| Azure Site Recovery | Replicate supported workloads and manage failover and failback |

All three are important for business continuity.

## 5. RPO and RTO

### Recovery Point Objective (RPO)

RPO defines how much data loss the business can accept, measured in time.

For example, if the RPO is 24 hours, the business can accept a maximum of 24 hours of data loss.

### Recovery Time Objective (RTO)

RTO defines how quickly the application should be recovered after a failure.

For example, if the RTO is 2 hours, the application should be restored within 2 hours.

### Proposed Recovery Targets

| Recovery Method | Target RPO | Target RTO |
|---|---|---|
| Daily VM Backup | 24 Hours | 4 Hours |
| Azure Site Recovery | 15 Minutes | 2 Hours |

These are proposed business targets, not guaranteed Azure recovery times.

Actual RPO and RTO must be measured during recovery testing.

## 6. Recovery Services Vault

Recovery Services Vault is used to manage backup and disaster recovery for supported workloads.

For this project, I have planned separate vaults for backup and disaster recovery.

### Backup Vault Configuration

| Component | Configuration |
|---|---|
| Resource Group | rg-enterprise-dev-001 |
| Vault Name | rsv-backup-dev-001 |
| Region | Central India |
| Storage Redundancy | Geo-Redundant Storage |
| Soft Delete | Enabled |
| Monitoring | Enabled |
| Backup Policy | policy-vm-daily-dev |

### Disaster Recovery Vault Configuration

| Component | Configuration |
|---|---|
| Resource Group | rg-enterprise-dr-001 |
| Vault Name | rsv-asr-dr-001 |
| Region | South India |
| Source Region | Central India |
| Target Region | South India |

Region support, replication requirements and pricing must be checked before implementation.

## 7. Backup Storage Redundancy

| Type | Description |
|---|---|
| LRS | Stores backup copies within a single physical location in the primary region |
| ZRS | Stores backup copies across availability zones in the primary region |
| GRS | Replicates backup data to the paired Azure region |

For this design, I have selected GRS to provide additional protection against regional failures.

Cross Region Restore must be reviewed and configured separately if required.

Storage redundancy should be selected before configuring backup protection.

## 8. Proposed Backup Policy

| Setting | Configuration |
|---|---|
| Policy Name | policy-vm-daily-dev |
| Policy Type | Standard |
| Backup Frequency | Daily |
| Backup Time | 11:00 PM |
| Time Zone | India Standard Time |
| Daily Retention | 30 Days |
| Instant Restore Snapshot Retention | 2 Days |
| Weekly Retention | Not Configured |
| Monthly Retention | Not Configured |
| Yearly Retention | Not Configured |

The backup schedule and retention period can be changed based on business requirements.

For production workloads, retention should follow the organisation's backup and compliance policies.

## 9. Azure Portal - Create Recovery Services Vault

1. Log in to the Azure Portal.
2. Search for Recovery Services vaults.
3. Click Create.
4. Select the correct subscription.
5. Select rg-enterprise-dev-001.
6. Enter rsv-backup-dev-001.
7. Select Central India as the region.
8. Click Review + create.
9. Create the vault.
10. Review backup storage redundancy before enabling protection.
11. Review soft delete and security settings.

## 10. Azure Portal - Create Backup Policy

1. Open the Recovery Services Vault.
2. Go to Backup policies.
3. Click Add.
4. Select Azure Virtual Machine as the workload.
5. Select the required policy type.
6. Enter the backup policy name.
7. Configure the daily backup schedule.
8. Configure the retention period.
9. Review the policy settings.
10. Save the policy.

## 11. Azure Portal - Enable VM Backup

1. Open the Recovery Services Vault.
2. Go to Backup.
3. Select Azure as the workload location.
4. Select Virtual Machine as the workload.
5. Select the backup policy.
6. Select vm-web-dev-001 and vm-web-dev-002.
7. Click Enable backup.
8. Check the backup configuration status.
9. Trigger an initial backup if required.
10. Monitor the backup job until completion.

## 12. Azure CLI Configuration

Prerequisites:

- Azure CLI installed
- Authorised Azure subscription
- Existing resource group
- Existing virtual machines
- Required backup permissions
- Approved deployment budget

### Create Recovery Services Vault

```bash
az backup vault create \
  --resource-group rg-enterprise-dev-001 \
  --name rsv-backup-dev-001 \
  --location centralindia
```

### Configure Geo-Redundant Storage

```bash
az backup vault backup-properties set \
  --resource-group rg-enterprise-dev-001 \
  --name rsv-backup-dev-001 \
  --backup-storage-redundancy GeoRedundant
```

This should be configured before enabling backup protection.

### List Available Backup Policies

```bash
az backup policy list \
  --resource-group rg-enterprise-dev-001 \
  --vault-name rsv-backup-dev-001 \
  --output table
```

### Enable Backup for VM-01

The custom backup policy must already exist.

```bash
az backup protection enable-for-vm \
  --resource-group rg-enterprise-dev-001 \
  --vault-name rsv-backup-dev-001 \
  --vm vm-web-dev-001 \
  --policy-name policy-vm-daily-dev
```

### Enable Backup for VM-02

```bash
az backup protection enable-for-vm \
  --resource-group rg-enterprise-dev-001 \
  --vault-name rsv-backup-dev-001 \
  --vm vm-web-dev-002 \
  --policy-name policy-vm-daily-dev
```

### Check Protected Backup Items

```bash
az backup item list \
  --resource-group rg-enterprise-dev-001 \
  --vault-name rsv-backup-dev-001 \
  --backup-management-type AzureIaasVM \
  --output table
```

### Check Backup Jobs

```bash
az backup job list \
  --resource-group rg-enterprise-dev-001 \
  --vault-name rsv-backup-dev-001 \
  --output table
```

The commands are prepared for this lab and must be validated before execution.

## 13. On-Demand Backup

An on-demand backup can be taken whenever an additional recovery point is required.

For example, before:

- Operating system patching
- Application upgrades
- Major configuration changes
- Critical maintenance activities

### Azure Portal Steps

1. Open the Recovery Services Vault.
2. Go to Backup items.
3. Select Azure Virtual Machine.
4. Select the required VM.
5. Click Backup Now.
6. Select the required retention date.
7. Start the backup.
8. Monitor the backup job.

Before starting a major change, I would confirm that the required backup has completed successfully.

## 14. Types of VM Restore

| Restore Option | Use Case |
|---|---|
| Create New VM | Recover a VM as a separate virtual machine |
| Restore Disks | Recover managed disks for further recovery activities |
| Replace Existing | Replace supported disks of an existing VM |
| File Recovery | Recover individual files and folders |
| Cross Region Restore | Recover supported backup data in the paired region when configured |

Restore options depend on the VM configuration, backup type and service support.

## 15. Azure Portal - Restore Virtual Machine

1. Open the Recovery Services Vault.
2. Go to Backup items.
3. Select Azure Virtual Machine.
4. Select the required VM.
5. Click Restore VM.
6. Select the required recovery point.
7. Select the restore option.
8. Enter the target VM details.
9. Select the target resource group and network.
10. Configure additional restore settings if required.
11. Start the restore operation.
12. Monitor the restore job.
13. Validate the recovered VM.

For this lab, I prefer restoring the VM into an isolated test environment.

This avoids affecting the existing application.

## 16. File Recovery

File Recovery is useful when only a few files or folders need to be restored.

There is no need to restore the entire VM in such cases.

### Recovery Steps

1. Open the protected VM under Backup items.
2. Select File Recovery.
3. Select the required recovery point.
4. Download the recovery script.
5. Run the script on a supported recovery machine.
6. Access the mounted recovery disks.
7. Copy the required files.
8. Verify the recovered files.
9. Unmount the recovery disks.

The recovery script and its credentials must be handled securely.

## 17. Azure Site Recovery

Azure Site Recovery is used to replicate supported workloads to another location.

If the primary region becomes unavailable, the replicated workloads can be recovered in the target region.

### Proposed DR Configuration

| Component | Configuration |
|---|---|
| Source Region | Central India |
| Target Region | South India |
| Source Resource Group | rg-enterprise-dev-001 |
| Target Resource Group | rg-enterprise-dr-001 |
| Target VNet | vnet-enterprise-dr-001 |
| Target VNet Address Space | 10.1.0.0/16 |
| Target Web Subnet | 10.1.1.0/24 |
| Replication | Azure-to-Azure |
| Recovery Point Retention | 24 Hours |
| Application Consistent Snapshot | Every 4 Hours |

The target network address space is different from the source network to avoid IP address conflicts.

Actual replication support and recovery policy settings must be validated.

## 18. Azure Portal - Enable Site Recovery

1. Create the required DR resource group.
2. Create the target virtual network.
3. Create the Recovery Services Vault in the target region.
4. Open the vault.
5. Go to Site Recovery.
6. Select Azure-to-Azure replication.
7. Select the source subscription and region.
8. Select the source virtual machines.
9. Configure the target region and resource group.
10. Select the target virtual network.
11. Configure the cache storage account and replication settings.
12. Review the replication policy.
13. Enable replication.
14. Monitor initial replication.
15. Verify replication health.

Required network connectivity and permissions must be available before enabling replication.

## 19. Disaster Recovery Operations

### Test Failover

Test Failover is used to verify whether the replicated VM can be recovered successfully.

It should be performed using an isolated test virtual network.

The existing production workload and ongoing replication should not be interrupted.

After validation, the test failover resources must be cleaned up.

### Failover

Failover is used to recover the workload in the target region during a disaster.

The required recovery point must be selected based on availability and business requirements.

### Commit Failover

After validating the recovered workload, the failover can be committed.

The selected recovery point cannot be changed after committing the failover.

### Reprotect

Reprotect is used to enable replication in the reverse direction after failover.

### Failback

Failback is used to move the workload back to the original region after it becomes available.

## 20. Disaster Recovery Workflow

```mermaid
flowchart TD
    A[Primary Region Failure]
    A --> B[Assess Impact and Confirm DR Activation]
    B --> C[Select Recovery Point]
    C --> D[Initiate Failover]
    D --> E[Start Workloads in DR Region]
    E --> F[Validate Application and Data]
    F --> G[Update Traffic Routing and DNS]
    G --> H[Commit Failover]
    H --> I[Reprotect Workloads]
    I --> J[Primary Region Available]
    J --> K[Perform Controlled Failback]
    K --> L[Validate and Restore Replication]
```

Azure Site Recovery does not automatically recover every application dependency.

Network security, load balancing, DNS, application configuration and traffic routing must also be included in the DR plan.

## 21. Backup and DR Security

- Enable soft delete for backup protection.
- Review vault immutability settings.
- Use Multi-User Authorisation where required.
- Restrict backup and restore permissions.
- Avoid unnecessary administrative access.
- Review backup deletion operations.
- Monitor backup and replication failures.
- Protect recovery scripts and credentials.
- Use separate access controls for backup administrators.
- Perform regular recovery testing.

Security features should be reviewed carefully before enabling irreversible settings.

## 22. Real-Time Troubleshooting Scenarios

### Scenario 1 - Azure VM Backup Failed

I would check:

- Backup job error details
- VM power state and availability
- Azure VM Agent status
- Backup extension status
- Snapshot-related errors
- Required network connectivity
- Backup policy configuration
- Recent configuration changes

After identifying the issue, I would take corrective action and retry the backup.

### Scenario 2 - Backup Extension Failure

I would check:

- Azure VM Agent health
- Extension provisioning status
- Guest operating system logs
- Available disk space
- Required service connectivity
- Extension error messages

I would avoid removing or reinstalling extensions without checking the impact.

### Scenario 3 - Recovery Point Not Available

I would check:

- Last successful backup
- Backup schedule
- Backup retention policy
- Backup job history
- Whether the recovery point has expired
- Whether backup protection was stopped

### Scenario 4 - VM Restore Failed

I would check:

- Restore job error details
- Target resource group permissions
- Regional resource availability
- VM size availability
- Subscription quota
- Disk encryption requirements
- Target network configuration

### Scenario 5 - ASR Replication Health Is Critical

I would check:

- Replication error details
- Source VM availability
- Cache storage account connectivity
- Network connectivity
- Mobility service or replication extension status
- Disk data change rate
- Target region resource availability

### Scenario 6 - Application Not Working After Failover

I would check:

- VM boot status
- Application service status
- Target VNet and subnet
- NSG and firewall rules
- DNS configuration
- Load Balancer configuration
- Application dependencies
- Database connectivity

A successful VM failover does not always mean the application is working correctly.

## 23. Monitoring and Alerts

The following areas will be monitored:

| Monitoring Area | Purpose |
|---|---|
| Backup Job Status | Identify successful and failed backups |
| Last Successful Backup | Check backup availability |
| Recovery Points | Verify available recovery options |
| Replication Health | Identify replication issues |
| RPO | Monitor replication delay |
| Restore Job Status | Track recovery operations |
| Backup Alerts | Identify backup-related issues |

Azure Business Continuity Center and Azure Monitor can be used to review supported backup and disaster recovery operations.

## 24. FinOps Considerations

- Review backup protected instance charges.
- Review backup storage consumption.
- Select retention based on business requirements.
- Avoid unnecessary long-term recovery points.
- Review GRS and Cross Region Restore costs.
- Review Azure Site Recovery replication charges.
- Review replica disk and cache storage charges.
- Remove temporary test failover resources.
- Review network data transfer charges.
- Follow the approved cleanup procedure after testing.

Azure Backup and Azure Site Recovery may generate charges even when the source VM is deallocated.

## 25. Validation Checklist

- [ ] Recovery Services Vault created
- [ ] Storage redundancy configured
- [ ] Backup policy created
- [ ] Backup enabled for both VMs
- [ ] Initial backup completed
- [ ] On-demand backup tested
- [ ] Recovery points verified
- [ ] File recovery tested
- [ ] VM restore tested
- [ ] Restored application validated
- [ ] DR network configured
- [ ] Site Recovery replication enabled
- [ ] Replication health verified
- [ ] Test failover completed
- [ ] Actual RPO and RTO measured
- [ ] Test failover resources cleaned up
- [ ] Monitoring and alerts verified
- [ ] Backup and DR costs reviewed

## 26. Implementation Status

| Activity | Status |
|---|---|
| Backup architecture | Documented |
| Recovery Services Vault configuration | Planned |
| Backup policy | Prepared |
| Azure CLI commands | Prepared |
| VM restore procedure | Documented |
| File recovery procedure | Documented |
| Disaster recovery architecture | Documented |
| Site Recovery configuration | Planned |
| Troubleshooting procedures | Documented |
| Actual Azure deployment | Pending |
| Backup and restore testing | Pending |
| Disaster recovery testing | Pending |

This is an independent Azure portfolio lab.

The configuration steps and commands are prepared for implementation. Actual backup, restore and disaster recovery testing have not yet been completed.

No employer or customer information is included in this project.

---

Author: Sathish Kumar Yegireddi
