Architecture
Solution Flow
The Azure Secure Document Platform uses a Logic App with a system-assigned managed identity to access protected Azure resources.

Logic App | +-- Azure Key Vault | Role: Key Vault Secrets User | +-- Azure Blob Storage Role: Storage Blob Data Reader

Azure Blob diagnostic logs are sent to Log Analytics.

A Microsoft Sentinel scheduled analytics rule detects denied Blob write attempts and creates a security incident.

Monitoring Flow
Logic App | v Azure Blob Storage | v StorageBlobLogs | v KQL analytics rule | v Microsoft Sentinel incident
