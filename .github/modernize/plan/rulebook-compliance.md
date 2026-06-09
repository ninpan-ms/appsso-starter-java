## Rulebook Compliance

| Rulebook | Rule | Status | Task |
|----------|------|--------|------|
| charter.md | Java applications on AWS must migrate to Azure (Refactor strategy) | ❌ NOT COVERED | - |
| charter.md | Upgrade to Java 21 LTS | ✅ COVERED | 001-upgrade-java-21 |
| charter.md | Replace AWS SDK calls with Azure SDK equivalents | ✅ COVERED | - (no AWS SDK present in project) |
| policies.md | Use `DefaultAzureCredential` for all Azure service authentication | ❌ NOT COVERED | - |
| policies.md | Use managed identity in production environments | ❌ NOT COVERED | - |
| policies.md | Connection strings must come from environment variables | ✅ COVERED | 002-security |
| policies.md | No hardcoded keys or credentials in code | ✅ COVERED | 002-security |
| policies.md | Enable Azure Storage encryption at rest for all blob storage | ❌ NOT COVERED | - |
| policies.md | Prohibit AWS S3 SDK (use `com.azure:azure-storage-blob`) | ✅ COVERED | - (AWS S3 SDK not used in project) |
| policies.md | Prohibit AWS credentials in code | ✅ COVERED | 002-security |
| policies.md | Prohibit hardcoded connection strings | ✅ COVERED | 002-security |
| policies.md | Prohibit direct S3 API calls | ✅ COVERED | - (S3 API not used in project) |
| policies.md | All blob containers must use private access level | ❌ NOT COVERED | - |
| policies.md | Unit tests required for all migrated storage operations | ❌ NOT COVERED | - |
| policies.md | Minimum 80% code coverage on new/migrated code | ❌ NOT COVERED | - |
| policies.md | Follow Azure SDK best practices for retry and error handling | ❌ NOT COVERED | - |
| policies.md | Use async APIs where available | ❌ NOT COVERED | - |
| targets.md | Java 21 LTS as target runtime for all Java migrations | ✅ COVERED | 001-upgrade-java-21 |
| targets.md | Azure Blob Storage as replacement for AWS S3 | ❌ NOT COVERED | - |
| targets.md | `com.azure:azure-storage-blob` SDK replacing AWS S3 SDK | ❌ NOT COVERED | - |

**COVERED: 9/20  ·  NOT COVERED: 11/20**

### Notes

- Rules marked ✅ COVERED with "not used in project" indicate the prohibition is satisfied by the absence of the prohibited technology; no code change is required.
- Rules related to Azure Blob Storage (`Enable encryption at rest`, `private access`, `azure-storage-blob` SDK) are NOT COVERED because this application does not use object/blob storage. These rules become applicable only if blob storage is introduced.
- Rules related to `DefaultAzureCredential`, managed identity, and async Azure SDK usage are NOT COVERED because no Azure SDK services are currently wired in this application. These should be addressed when Azure services are integrated.
- The "migrate from AWS to Azure" rule (charter.md) is NOT COVERED because no deployment or infrastructure task was requested. A deployment task targeting Azure Container Apps or AKS would cover this rule.
- Unit test coverage and Azure SDK coding style rules are NOT COVERED in the current plan scope; they should be addressed in future tasks or as part of a deployment task.
