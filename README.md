# Entra ID Export Tool

A comprehensive PowerShell script for exporting Entra ID (Azure AD) objects to JSON files using Microsoft Graph API.

## 📋 Overview

This tool provides a robust solution for exporting multiple Entra ID object types with complete attribute data. It includes authentication handling, error management, retry logic, and creates mapping tables for easy reference between object names and IDs.

## ✨ Features

- **Multiple Authentication Methods**: Interactive, Device Code, and Certificate-based authentication
- **Comprehensive Exports**: Users, Groups, Applications, Service Principals, Conditional Access Policies, Named Locations, and Terms of Use
- **Mapping Tables**: Automatic creation of user and group mapping tables (Name ↔ ID lookups)
- **Error Handling**: Built-in retry logic for API throttling and transient errors
- **Progress Tracking**: Real-time progress indicators and detailed logging
- **Flexible Configuration**: Customizable output paths, timestamps, and logging options

## 📦 Exported Object Types

The script exports the following Entra ID objects:

| Object Type | Description | Output File |
|------------|-------------|-------------|
| **Users** | All user accounts with full attributes | `Users.json` |
| **Groups** | All groups (Security, Microsoft 365, Distribution) | `Groups.json` |
| **Enterprise Applications** | Service principals for enterprise apps | `EnterpriseApplications.json` |
| **App Registrations** | Application registrations | `AppRegistrations.json` |
| **Conditional Access Policies** | All conditional access policies | `ConditionalAccessPolicies.json` |
| **Named Locations** | IP-based and country-based named locations | `NamedLocations.json` |
| **Terms of Use** | Terms of use agreements | `TermsOfUse.json` |
| **User Mapping Table** | Name-to-ID mapping for users | `UserMappingTable.json` |
| **Group Mapping Table** | Name-to-ID mapping for groups | `GroupMappingTable.json` |

## 🔐 Prerequisites

### Required PowerShell Modules

```powershell
# Install required Microsoft Graph modules
Install-Module -Name Microsoft.Graph.Authentication -Scope CurrentUser
Install-Module -Name Microsoft.Graph.Users -Scope CurrentUser
Install-Module -Name Microsoft.Graph.Groups -Scope CurrentUser
Install-Module -Name Microsoft.Graph.Applications -Scope CurrentUser
Install-Module -Name Microsoft.Graph.Identity.SignIns -Scope CurrentUser
```

### Required Permissions

The following Microsoft Graph API permissions are required:

**Delegated Permissions** (for Interactive/Device Code authentication):
- `User.Read.All`
- `Group.Read.All`
- `Application.Read.All`
- `Policy.Read.All`
- `Policy.Read.ConditionalAccess`
- `Agreement.Read.All`
- `Directory.Read.All`

**Application Permissions** (for Certificate authentication):
- Same as above, but granted as Application permissions in Azure AD

## 🚀 Usage

### Basic Usage

Export all objects to the current directory:

```powershell
.\Version1
```

### Interactive Authentication

Export with interactive authentication (default):

```powershell
.\Version1 -OutputDirectory "C:\EntraID-Exports" -IncludeTimestamp
```

### Device Code Authentication

Useful for headless environments or when browser-based auth isn't available:

```powershell
.\Version1 -AuthenticationMethod DeviceCode -OutputDirectory "C:\Exports" -LogFilePath "C:\Logs\export.log"
```

### Certificate-Based Authentication

For automated/unattended scenarios:

```powershell
.\Version1 `
    -AuthenticationMethod Certificate `
    -TenantId "your-tenant-id" `
    -ClientId "your-app-client-id" `
    -CertificateThumbprint "your-cert-thumbprint" `
    -OutputDirectory "C:\Exports" `
    -IncludeTimestamp
```

## 📝 Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `OutputDirectory` | String | No | Current directory | Directory path for JSON export files |
| `AuthenticationMethod` | String | No | `Interactive` | Authentication method: `Interactive`, `DeviceCode`, or `Certificate` |
| `TenantId` | String | No* | - | Azure AD Tenant ID (*required for certificate auth) |
| `ClientId` | String | No* | - | Application (Client) ID (*required for certificate auth) |
| `CertificateThumbprint` | String | No* | - | Certificate thumbprint (*required for certificate auth) |
| `IncludeTimestamp` | Switch | No | `$false` | Include timestamp in output filenames |
| `LogFilePath` | String | No | - | Path to log file (logs to console if not specified) |

## 📊 Output Format

All exports include metadata and are saved in JSON format:

```json
{
  "ExportDate": "2025-10-09T14:30:00.0000000Z",
  "ObjectType": "Users",
  "TotalCount": 150,
  "Data": [
    {
      "Id": "user-guid",
      "UserPrincipalName": "user@domain.com",
      "DisplayName": "John Doe",
      // ... all other attributes
    }
  ]
}
```

### Mapping Tables

The mapping tables provide quick lookups between names and IDs:

```json
{
  "ExportDate": "2025-10-09T14:30:00.0000000Z",
  "ObjectType": "UserMappingTable",
  "TotalUsers": 150,
  "MappingTypes": {
    "ByUserPrincipalName": 150,
    "ByDisplayName": 148,
    "ByMail": 145,
    "ById": 150
  },
  "Mappings": {
    "ByUserPrincipalName": {
      "user@domain.com": "user-guid"
    },
    "ByDisplayName": {
      "John Doe": "user-guid"
    },
    "ById": {
      "user-guid": {
        "UserPrincipalName": "user@domain.com",
        "DisplayName": "John Doe",
        "Mail": "user@domain.com"
      }
    }
  }
}
```

## 🛠️ Advanced Features

### Retry Logic

The script automatically handles API throttling (429) and transient server errors (5xx):
- Maximum retry attempts: 5 (configurable)
- Default retry delay: 30 seconds
- Respects `Retry-After` header from API responses

### Progress Tracking

Real-time progress information is displayed during execution:
- Overall progress across all export types
- Individual progress for each object type
- Colored console output for different log levels:
  - ⚪ **INFO**: White
  - 🟡 **WARNING**: Yellow
  - 🔴 **ERROR**: Red
  - 🟢 **SUCCESS**: Green
  - 🔵 **DEBUG**: Cyan

### Logging

Comprehensive logging to console and optional file:
- Timestamps for all operations
- Detailed error messages with stack traces
- Export statistics (count, file size)
- Authentication details (tenant, account, scopes)

## 🔧 Configuration

Default configuration can be modified in the `$script:Config` section:

```powershell
$script:Config = @{
    GraphApiVersion = 'v1.0'           # Microsoft Graph API version
    BatchSize = 999                     # Pagination batch size
    MaxRetryAttempts = 5                # Maximum retry attempts for throttling
    RetryDelaySeconds = 30              # Retry delay in seconds
}
```

## 📖 Examples

### Example 1: Quick Export

Export everything with default settings:

```powershell
.\Version1
```

### Example 2: Production Export with Logging

```powershell
.\Version1 `
    -OutputDirectory "D:\EntraID-Backups\$(Get-Date -Format 'yyyy-MM-dd')" `
    -IncludeTimestamp `
    -LogFilePath "D:\Logs\entra-export-$(Get-Date -Format 'yyyy-MM-dd').log"
```

### Example 3: Automated Export via Service Principal

```powershell
.\Version1 `
    -AuthenticationMethod Certificate `
    -TenantId "12345678-1234-1234-1234-123456789012" `
    -ClientId "87654321-4321-4321-4321-210987654321" `
    -CertificateThumbprint "ABC123DEF456..." `
    -OutputDirectory "\\network-share\EntraID-Exports" `
    -IncludeTimestamp `
    -LogFilePath "\\network-share\Logs\export.log"
```

### Example 4: Multi-Tenant Export Script

```powershell
# Export from multiple tenants
$tenants = @(
    @{ TenantId = "tenant-1-guid"; Name = "Production" }
    @{ TenantId = "tenant-2-guid"; Name = "Development" }
)

foreach ($tenant in $tenants) {
    Write-Host "Exporting $($tenant.Name)..." -ForegroundColor Cyan
    .\Version1 `
        -TenantId $tenant.TenantId `
        -OutputDirectory "C:\Exports\$($tenant.Name)" `
        -IncludeTimestamp
}
```

## 🔍 Troubleshooting

### Common Issues

#### Issue: "Authentication failed"
**Solution**: Ensure you have the required permissions and the correct authentication method for your scenario.

#### Issue: "Module not found"
**Solution**: Install the required Microsoft Graph modules:
```powershell
Install-Module -Name Microsoft.Graph.Authentication -Force
Install-Module -Name Microsoft.Graph.Users -Force
Install-Module -Name Microsoft.Graph.Groups -Force
Install-Module -Name Microsoft.Graph.Applications -Force
Install-Module -Name Microsoft.Graph.Identity.SignIns -Force
```

#### Issue: "Request throttled"
**Solution**: The script automatically handles throttling. If exports are consistently failing:
- Reduce the `BatchSize` in configuration
- Increase `RetryDelaySeconds`
- Run exports during off-peak hours

#### Issue: "Insufficient privileges"
**Solution**: Verify that the account or service principal has all required permissions listed in the Prerequisites section.

#### Issue: "No objects found in tenant"
**Solution**: This may be expected if certain object types don't exist. Check the log for warnings about missing objects.

## 🔒 Security Considerations

1. **Sensitive Data**: Exported files contain sensitive information. Store them securely.
2. **Certificate Storage**: Protect certificate private keys when using certificate authentication.
3. **Log Files**: Log files may contain sensitive information. Implement appropriate access controls.
4. **Credentials**: Never hardcode credentials or certificate thumbprints in scripts.
5. **Cleanup**: Delete old exports according to your data retention policies.

## 📜 License

This script is provided as-is for educational and professional use.

## 👤 Author

PowerShell Graph API Specialist

## 📅 Version History

- **Version 1.0.0** - Initial release
  - Multi-object type exports
  - Multiple authentication methods
  - Mapping table generation
  - Comprehensive error handling and logging

## 🤝 Contributing

Suggestions and improvements are welcome. Consider the following when contributing:
- Maintain backward compatibility
- Add comprehensive error handling
- Update documentation for new features
- Test with multiple authentication methods

## 📞 Support

For issues or questions:
1. Review the Troubleshooting section
2. Check the detailed logs (use `-LogFilePath` parameter)
3. Verify all prerequisites are met
4. Ensure Microsoft Graph permissions are correctly configured

## 🔗 Related Resources

- [Microsoft Graph API Documentation](https://docs.microsoft.com/en-us/graph/)
- [Microsoft Graph PowerShell SDK](https://docs.microsoft.com/en-us/powershell/microsoftgraph/)
- [Entra ID (Azure AD) Documentation](https://docs.microsoft.com/en-us/azure/active-directory/)
- [Graph API Permissions Reference](https://docs.microsoft.com/en-us/graph/permissions-reference)
