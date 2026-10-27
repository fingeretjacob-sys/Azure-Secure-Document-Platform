Azure Secure Document Platform
Overview
The Azure Secure Document Platform is a cloud security lab that demonstrates how an Azure workload can securely access secrets and Blob Storage without storing credentials.

The solution uses a system-assigned managed identity and narrowly scoped Azure RBAC roles to provide read-only access to protected resources. It also validates least privilege by deliberately attempting an unauthorized Blob write, capturing the resulting authorization failure in Azure Monitor, and detecting the event with a custom Microsoft Sentinel analytics rule.

This project was built manually through the Azure portal to develop practical experience with Azure identity, authorization, monitoring, KQL, and security automation.

All data, identities, secrets, and documents used in this project are synthetic. No employer, customer, production, or personal data is included.

Architecture
                         Microsoft Entra ID
                                  │
                    System-Assigned Managed Identity
                                  │
                                  ▼
                           Azure Logic App
                         /                  \
                        /                    \
                       ▼                      ▼
               Azure Key Vault         Azure Blob Storage
                       │                      │
          Key Vault Secrets User    Storage Blob Data Reader
                       │                      │
                 Read secret             Read JSON blob
                     succeeds              succeeds
                                               │
                                      Attempt Blob write
                                               │
                                               ▼
                                     403 Access Denied
                                               │
                                               ▼
                                        Azure Monitor
                                               │
                                               ▼
                                    Log Analytics Workspace
                                               │
                                               ▼
                                          KQL Detection
                                               │
                                               ▼
                                     Microsoft Sentinel
                                               │
                                               ▼
                                       Security Incident
Project Objectives
The project was designed to demonstrate the following security concepts:

Authenticate an Azure workload without usernames, passwords, access keys, or embedded client secrets
Use Microsoft Entra managed identity for service-to-service authentication
Apply least-privilege Azure RBAC at the narrowest practical resource scope
Separate Azure control-plane permissions from data-plane permissions
Store application secrets in Azure Key Vault
Protect synthetic documents in a private Azure Blob container
Validate both permitted and denied operations
Send Azure resource telemetry to Log Analytics
Investigate Azure Blob activity using Kusto Query Language
Detect unauthorized write attempts using Microsoft Sentinel
Generate a security incident from a custom scheduled analytics rule
Azure Services Used
Microsoft Entra ID
Azure Resource Groups
Azure Storage
Azure Blob Storage
Azure Key Vault
Azure Logic Apps
System-assigned managed identity
Azure Role-Based Access Control
Azure Monitor
Log Analytics
Kusto Query Language
Microsoft Sentinel
Repository Structure
azure-secure-document-platform/
│
├── README.md
│
├── architecture/
│   └── architecture-diagram.png
│
├── kql/
│   ├── blob-activity.kql
│   ├── unauthorized-blob-writes.kql
│   └── allowed-vs-denied-operations.kql
│
├── sample-data/
│   ├── application-config.json
│   ├── employee-test.json
│   └── security-test.txt
│
├── sentinel/
│   └── unauthorized-blob-write-rule.md
│
└── screenshots/
    ├── logic-app-workflow.png
    ├── managed-identity.png
    ├── key-vault-rbac.png
    ├── storage-rbac.png
    ├── successful-blob-read.png
    ├── denied-blob-write.png
    ├── storage-logs.png
    ├── sentinel-analytics-rule.png
    └── sentinel-incident.png
Synthetic Test Data
The private Blob container contains only synthetic files created for security testing:

secure-data/
├── application-config.json
├── employee-test.json
└── security-test.txt
Example application-config.json:

{
  "environment": "SecureAccessLab",
  "classification": "Synthetic",
  "owner": "LabUser",
  "purpose": "Azure RBAC testing"
}
No production information, company information, credentials, customer records, or real employee data are used in the lab.

Identity and Access Design
The Azure Logic App uses a system-assigned managed identity.

Azure creates and manages this identity for the Logic App. The workflow therefore does not require a stored username, password, Storage key, client secret, or manually managed access token.

Azure Logic App
       │
       ▼
System-Assigned Managed Identity
       │
       ▼
Microsoft Entra ID
       │
       ▼
Azure RBAC authorization
Key Vault Access
The Logic App managed identity receives:

Role: Key Vault Secrets User
Scope: Lab Key Vault
This allows the workflow to retrieve the required synthetic secret without granting administrative control over the Key Vault.

The Logic App does not receive:

Owner
Contributor
Key Vault Administrator
Key Vault Secrets Officer
Blob Storage Access
The Logic App managed identity receives:

Role: Storage Blob Data Reader
Scope: secure-data container
This permits the workflow to read Blob data while preventing it from creating, modifying, or deleting Blob objects.

The assignment is applied at the container scope rather than at the subscription or resource-group level.

Logic App Workflow
The Logic App performs the following sequence:

HTTP Request Trigger
        │
        ▼
Retrieve Key Vault Secret
        │
        ▼
Read application-config.json
        │
        ▼
Attempt to create unauthorized-write-test.txt
The Key Vault and Blob Storage connections use the Logic App's system-assigned managed identity.

The workflow does not use:

Storage account access keys
Shared access signatures
User credentials
Embedded client secrets
Service principal passwords
Security Validation
The project tests both successful and unsuccessful authorization scenarios.

Test 1: Retrieve Key Vault secret
Operation: Retrieve synthetic secret
Identity: Logic App managed identity
Expected result: Allowed
Actual result: Succeeded
Test 2: Read Blob content
Operation: GetBlob
Target: secure-data/application-config.json
Identity: Logic App managed identity
Expected result: Allowed
Actual result: Succeeded
Authentication: OAuth
The Blob connector returned the file as Base64-encoded content, confirming that the protected object was successfully retrieved.

Test 3: Create a Blob
Operation: PutBlob
Target: secure-data/unauthorized-write-test.txt
Identity: Logic App managed identity
Expected result: Denied
Actual result: 403 Forbidden
Error: AuthorizationPermissionMismatch
Authentication: OAuth
The failure was intentional. The managed identity only had the Storage Blob Data Reader role, which did not authorize a Blob write.

The identity's permissions were not increased to make the action succeed.

Expected Authorization Results
Resource	Operation	Expected result	Observed result
Azure Key Vault	Read secret	Allowed	Succeeded
Azure Blob Storage	Read Blob	Allowed	Succeeded
Azure Blob Storage	Create Blob	Denied	403 Forbidden
This test demonstrates that the workload can perform its required read operations without receiving unnecessary write privileges.

Monitoring Architecture
Azure diagnostic settings route resource telemetry to a dedicated Log Analytics workspace.

Azure Blob Storage
        │
        ▼
Diagnostic Settings
        │
        ▼
Log Analytics Workspace
        │
        ▼
StorageBlobLogs
Blob telemetry confirmed the following events:

GetBlob
AuthenticationType: OAuth
Result: Success

PutBlob
AuthenticationType: OAuth
StatusCode: 403
StatusText: AuthorizationPermissionMismatch
Key Vault platform metrics were also sent to the workspace and recorded in the AzureMetrics table.

KQL Queries
Recent Blob activity
StorageBlobLogs
| where AccountName == "stsecureaccessjf01"
| project
    TimeGenerated,
    AccountName,
    OperationName,
    AuthenticationType,
    StatusCode,
    StatusText,
    DurationMs
| order by TimeGenerated desc
Unauthorized Blob write attempts
StorageBlobLogs
| where AccountName == "stsecureaccessjf01"
| where OperationName == "PutBlob"
| where StatusCode == 403
| project
    TimeGenerated,
    AccountName,
    OperationName,
    AuthenticationType,
    StatusCode,
    StatusText,
    DurationMs
| order by TimeGenerated desc
Compare allowed and denied operations
StorageBlobLogs
| where AccountName == "stsecureaccessjf01"
| where OperationName in ("GetBlob", "PutBlob")
| project
    TimeGenerated,
    OperationName,
    AuthenticationType,
    StatusCode,
    StatusText
| order by TimeGenerated desc
Key Vault platform metrics
AzureMetrics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where Resource == "KV-SECUREDOCSTEST"
| project
    TimeGenerated,
    MetricName,
    Total,
    Resource
| order by TimeGenerated desc
Replace resource names in these examples if deploying the architecture in a different Azure environment.

Microsoft Sentinel Detection
Microsoft Sentinel was enabled on the existing Log Analytics workspace.

A custom scheduled analytics rule was created to identify Blob write attempts denied by Azure RBAC.

Detection name
Unauthorized Azure Blob Write Attempt
Severity
Low
Low severity was selected because the initial activity was a controlled lab validation rather than an actual compromise.

Detection query
StorageBlobLogs
| where OperationName == "PutBlob"
| where StatusCode == 403
| where StatusText == "AuthorizationPermissionMismatch"
| project
    TimeGenerated,
    AccountName,
    OperationName,
    AuthenticationType,
    StatusCode,
    StatusText,
    Uri,
    CallerIpAddress,
    ClientRequestId,
    _ResourceId
The rule generated an alert when the query returned at least one matching event.

Incident creation was enabled for alerts produced by the rule.

Detection Result
Running the Logic App produced the expected security sequence:

Get Key Vault secret
        │
        └── Succeeded

Get Blob content
        │
        └── Succeeded

Create Blob
        │
        └── Failed
            403 AuthorizationPermissionMismatch
                    │
                    ▼
              StorageBlobLogs
                    │
                    ▼
           Sentinel analytics rule
                    │
                    ▼
      Unauthorized Azure Blob Write Attempt
                    │
                    ▼
            Sentinel incident created
This validated the complete detection pipeline from workload activity through security incident generation.

Key Security Decisions
Managed identity instead of stored credentials
The workload uses a system-assigned identity issued through Microsoft Entra ID. No reusable application password or Storage key is embedded in the workflow.

Data-plane roles instead of broad Contributor access
The Logic App receives data access roles for the specific operations it needs. It does not receive general Contributor or Owner permissions.

Container-level Storage scope
The Blob reader assignment is scoped to the secure-data container rather than the subscription or resource group.

Private Blob data
The Blob container uses private access and does not permit anonymous public access.

Synthetic data only
All files and secret values were created for the lab. No production or employer information was used.

Positive and negative testing
The project validates not only that authorized access succeeds, but also that unauthorized modification is denied.

Centralized investigation
Azure Monitor and Log Analytics provide a central location for investigating Blob operations and authorization failures.

Detection based on observable behavior
Microsoft Sentinel creates an incident from an actual denied PutBlob operation recorded in StorageBlobLogs.

Troubleshooting Notes
The Blob picker did not display the files
When the Azure Blob Storage connector used managed-identity authentication, the designer's Blob picker did not display the Blob objects.

The Blob path was entered manually:

/secure-data/application-config.json
The Storage account endpoint was specified at the account level:

https://stsecureaccessjf01.blob.core.windows.net
The subsequent Get blob content action succeeded.

Blob content appeared as Base64
The Blob connector returned an object similar to:

{
  "$content-type": "application/octet-stream",
  "$content": "<Base64-encoded content>"
}
This indicated that the connector successfully retrieved the file as binary content.

Create Blob returned 403
The Create Blob action returned:

403 Forbidden
AuthorizationPermissionMismatch
This was expected because the managed identity had Storage Blob Data Reader, not a role that permitted Blob creation.

Key Vault audit records were not immediately available
Key Vault platform metrics successfully appeared in AzureMetrics. The Blob authorization telemetry required for the primary detection scenario successfully appeared in StorageBlobLogs.

The validated Sentinel rule therefore uses the Blob authorization event as its detection source.

Security Considerations
Before publishing an Azure lab:

Do not publish secret values
Do not commit Azure credentials
Do not publish Storage account keys
Do not publish signed request URLs
Do not include real company or customer data
Redact subscription IDs
Redact tenant IDs
Redact managed-identity object IDs
Redact client request IDs
Redact caller IP addresses where appropriate
Review screenshots for browser profiles, email addresses, bookmarks, and internal systems
Confirm that sample files contain only synthetic information
Remove or sanitize Azure resource names if they disclose internal naming conventions
Skills Demonstrated
Azure cloud administration
Microsoft Entra workload identity
Managed identity configuration
Azure RBAC
Least-privilege architecture
Azure Key Vault
Azure Blob Storage
Logic App workflow design
Credential-free service authentication
Control-plane and data-plane access concepts
Azure Monitor diagnostic settings
Log Analytics
Kusto Query Language
Security-event investigation
Microsoft Sentinel analytics rules
Alert and incident generation
Positive and negative security testing
Technical troubleshooting
Cloud security documentation
Portfolio Outcome
This project demonstrates an end-to-end Azure security workflow:

Secure resource design
        ↓
Credential-free authentication
        ↓
Least-privilege authorization
        ↓
Controlled access validation
        ↓
Centralized resource logging
        ↓
KQL-based threat detection
        ↓
Microsoft Sentinel incident
The most important result was not simply that the Logic App could access Azure resources.

The project proved that:

Required read operations were allowed.
Unnecessary write operations were denied.
The denial was captured in Azure Monitor.
KQL identified the authorization failure.
Microsoft Sentinel converted the event into a security incident.
Future Improvements
Potential future phases include:

Create a Sentinel automation rule
Attach a Logic App playbook to the Sentinel incident
Add structured incident enrichment
Add a human-approved response workflow
Configure alert grouping and suppression
Add Azure Policy checks for Storage and Key Vault
Restrict resource networking through private endpoints
Add a virtual network and private DNS zones
Replace manual deployment with Terraform
Add GitHub Actions for Terraform formatting and validation
Store Terraform state securely in Azure Storage
Add architecture decision records
Add cost-management documentation
Add automated teardown procedures
Resume Description
Azure Secure Document Platform | Personal Cloud Security Project

Designed and implemented a security-focused Azure environment using Microsoft Entra managed identities, Azure RBAC, Key Vault, Blob Storage, and Logic Apps. Applied least-privilege data access by granting a workload read-only access to protected secrets and documents, then validated that unauthorized Blob writes were blocked with a 403 authorization failure. Centralized Blob telemetry in Log Analytics, developed KQL investigations, and created a custom Microsoft Sentinel analytics rule that generated an incident from denied OAuth-authenticated write activity.

Disclaimer
This project is an independent learning and portfolio lab.

All data and credentials used in the environment are synthetic. The project does not contain or represent an employer's production architecture, internal documentation, customer information, security controls, or confidential data.
