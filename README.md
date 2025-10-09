## Entra ID (Azure AD) Object Exporter

Export Entra ID (Azure Active Directory) objects to JSON using Microsoft Graph with robust authentication, retry logic, progress logging, and standardized output files.

- **Script**: `Version1` (PowerShell script)
- **Exports**: Users, Groups, Enterprise Applications (Service Principals), App Registrations, Conditional Access Policies, Named Locations, Terms of Use
- **Extras**: User/Group mapping tables, rich logging, throttling retries

### Features
- **Multiple auth methods**: Interactive, Device Code, and Certificate-based
- **Full-fidelity JSON**: Includes all available properties for each object type
- **Resilient**: Handles throttling (429) and transient 5xx errors with retries
- **Structured outputs**: Timestamped filenames (optional) and consistent metadata
- **Progress + logs**: Console progress with optional file logging

### Prerequisites
- **PowerShell**: PowerShell 7+ (`pwsh`) recommended; Windows PowerShell 5.1 works
- **Modules**: Microsoft Graph modules
  - Install once (current user scope):

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser -Repository PSGallery -Force
# or install only the used subsets
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser -Force
Install-Module Microsoft.Graph.Users -Scope CurrentUser -Force
Install-Module Microsoft.Graph.Groups -Scope CurrentUser -Force
Install-Module Microsoft.Graph.Applications -Scope CurrentUser -Force
Install-Module Microsoft.Graph.Identity.SignIns -Scope CurrentUser -Force
```

- **Permissions (Graph)**: Grant the following as Application or Delegated, matching your auth method
  - `User.Read.All`, `Group.Read.All`, `Application.Read.All`, `Policy.Read.All`, `Policy.Read.ConditionalAccess`, `Agreement.Read.All`, `Directory.Read.All`
- **Directory Roles**: An appropriate role (e.g., Global Reader) with read permissions for the above

### Quickstart
1. Open a PowerShell session with network access to Microsoft Graph
2. Ensure the Microsoft Graph modules are installed (see above)
3. Choose an output directory (created if missing)
4. Run the script with your preferred auth method

Examples:

- **Interactive**
```powershell
pwsh -File ./Version1 -OutputDirectory ./exports -AuthenticationMethod Interactive -IncludeTimestamp
```

- **Device code**
```powershell
pwsh -File ./Version1 -OutputDirectory ./exports -AuthenticationMethod DeviceCode -IncludeTimestamp -LogFilePath ./logs/export.log
```

- **Certificate-based (service principal)**
```powershell
pwsh -File ./Version1 \
  -OutputDirectory ./exports \
  -AuthenticationMethod Certificate \
  -TenantId "<your-tenant-guid>" \
  -ClientId "<your-app-client-id>" \
  -CertificateThumbprint "<your-cert-thumbprint>" \
  -IncludeTimestamp
```

> Note: On Windows, you can also run: `.\
Version1` with the same parameters.

### Parameters
- **`-OutputDirectory`**: Directory path where JSON files are written. Default: current directory
- **`-AuthenticationMethod`**: `Interactive` | `DeviceCode` | `Certificate`. Default: `Interactive`
- **`-TenantId`**: Tenant ID (required for certificate auth; optional otherwise)
- **`-ClientId`**: App registration (client) ID (required for certificate auth)
- **`-CertificateThumbprint`**: Thumbprint for certificate auth (in local cert store)
- **`-IncludeTimestamp`**: Switch to append a timestamp to each filename
- **`-LogFilePath`**: Optional log file path; writes both to console and file when supplied

### What gets exported
For each object type, a JSON file is created with the following metadata envelope:

```json
{
  "ExportDate": "2025-01-01T12:34:56.789Z",
  "ObjectType": "Users",
  "TotalCount": 123,
  "Data": [ { /* object 1 */ }, { /* object 2 */ } ]
}
```

- **Files** (without timestamp) look like:
  - `Users.json`
  - `Groups.json`
  - `EnterpriseApplications.json`
  - `AppRegistrations.json`
  - `ConditionalAccessPolicies.json`
  - `NamedLocations.json`
  - `TermsOfUse.json`
  - `UserMappingTable.json`
  - `GroupMappingTable.json`

When `-IncludeTimestamp` is used, filenames become e.g. `Users_20250101_123456.json`.

### Mapping tables
- `UserMappingTable.json`: Quick lookups for users (by UPN, DisplayName, Mail, and by ID)
- `GroupMappingTable.json`: Quick lookups for groups (by DisplayName, Mail, and by ID)

These are produced if Users/Groups were successfully exported.

### Logging and progress
- Console output includes informative, warning, error, and success messages with timestamps
- `-LogFilePath` enables file logging alongside console output
- Progress bars are shown for each export step

### Resiliency and throttling
- Requests are wrapped with retry logic for 429 and 5xx responses
- Honors `Retry-After` header when present; otherwise uses configurable delay

### Troubleshooting
- **Login window doesn’t appear**: Use `-AuthenticationMethod DeviceCode`
- **Insufficient privileges**: Ensure all required Graph permissions are granted and, for application permissions, admin consent is applied
- **Throttling (429)**: The script retries automatically; consider running off-peak or narrowing scope
- **Modules not found**: Reinstall `Microsoft.Graph` modules with `Install-Module` and restart PowerShell
- **Certificate auth issues**: Verify the certificate is in the expected store and thumbprint matches; confirm app and cert credentials are valid and permissions granted

### Development notes
- Single-file script with the following functional areas:
  - Logging utilities (`Write-Log`, `Write-ProgressLog`)
  - Authentication (`Connect-MicrosoftGraphAPI`, `Test-GraphConnection`)
  - Resilient Graph calls (`Invoke-GraphAPIWithRetry`)
  - JSON export helpers (`Export-ToJson`, `New-ExportFileName`)
  - Mapping table builders (`New-UserMappingTable`, `New-GroupMappingTable`, `Export-MappingTables`)
  - Export routines for each object type
  - Orchestration entrypoint (`Start-EntraIDExport`) invoked at the end of the script
- To consume functions from another script, you can dot-source this file and comment out the final `Start-EntraIDExport` invocation.

### Security
- This script only reads from Microsoft Graph; it does not create, update, or delete tenant objects
- Exported JSON may contain sensitive identifiers; store outputs securely

### Versioning
- Script version: `1.0.0`

### License
Add a `LICENSE` file (e.g., MIT) or specify your licensing terms here.

### Contributing
- Open issues and pull requests with a clear description and reproduction steps
- Keep edits focused; include before/after behavior in the PR description
