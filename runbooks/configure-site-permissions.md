# Runbook — Configure Site Permissions

## Prerequisites
- SharePoint Administrator role
- Entra ID security groups already created
- Never grant direct user permissions

## Steps

### 1. Connect
```powershell
Connect-SPOService -Url "https://christtech-admin.sharepoint.com"
```

### 2. Remove Default SharePoint Groups (Optional — Clean Slate)
```powershell
Connect-PnPOnline -Url "https://christtech.sharepoint.com/sites/SiteName" -Interactive

Remove-PnPGroup -Identity "SiteName Members"
Remove-PnPGroup -Identity "SiteName Visitors"
```

### 3. Add Security Group with Read Access
```powershell
Set-SPOSiteGroup `
  -Site "https://christtech.sharepoint.com/sites/SiteName" `
  -Identity "SG-GroupName-Riverside" `
  -PermissionLevelsToAdd "Read"
```

### 4. Add Security Group with Full Control
```powershell
Set-SPOSiteGroup `
  -Site "https://christtech.sharepoint.com/sites/SiteName" `
  -Identity "SG-GroupName-Riverside" `
  -PermissionLevelsToAdd "Full Control"
```

### 5. Verify Permissions
```powershell
Get-SPOSiteGroup -Site "https://christtech.sharepoint.com/sites/SiteName" |
  Select-Object Title, PermissionLevels
```

## Permission Levels Reference
| Level | What It Allows |
|---|---|
| Read | View pages and documents only |
| Contribute | Add and edit documents, cannot delete |
| Edit | Add, edit, delete documents |
| Full Control | Manage site, permissions, and all content |

## Notes
- Permission inheritance is broken at site level only — never break it at library, folder, or document level
- Always use security groups — adding individual users to SharePoint permissions creates an audit and governance problem
- If a user needs access to a site, add them to the relevant Entra ID security group — do not add them directly to the SharePoint site
