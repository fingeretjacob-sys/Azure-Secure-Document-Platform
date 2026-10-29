Security Design
Authentication
The Logic App uses a system-assigned managed identity.

The workflow does not store:

Storage account keys
User credentials
Client secrets
Shared access signatures
Authorization
The managed identity receives narrowly scoped data-plane roles.

Key Vault
Role: Key Vault Secrets User

Purpose: Retrieve the required synthetic lab secret.

Blob Storage
Role: Storage Blob Data Reader

Scope: secure-data container

Purpose: Read protected synthetic documents without receiving write or delete access.

Least-Privilege Validation
The permitted Blob read succeeded.

The attempted Blob write failed with:

HTTP status: 403
Error: AuthorizationPermissionMismatch
The failed operation confirmed that the managed identity did not have unnecessary write permissions.
