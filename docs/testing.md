Security Validation
Test 1: Retrieve Key Vault Secret
Expected result: Allowed

Observed result: Succeeded

Test 2: Read Blob
Operation: GetBlob

Authentication: OAuth through managed identity

Expected result: Allowed

Observed result: Succeeded

Test 3: Create Blob
Operation: PutBlob

Expected result: Denied

Observed result: 403 AuthorizationPermissionMismatch

Test 4: Log Collection
Expected result: Blob operations appear in StorageBlobLogs.

Observed result:

GetBlob recorded successfully
PutBlob authorization failure recorded successfully
Test 5: Sentinel Detection
Expected result: Denied Blob write triggers the custom analytics rule.

Observed result: Sentinel created an incident named "Unauthorized Azure Blob Write Attempt."

