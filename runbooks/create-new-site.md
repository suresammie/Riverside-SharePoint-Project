# Runbook — Create a New SharePoint Site

## Prerequisites
- SharePoint Administrator role
- Hub site must already exist before associating a new spoke
- Site name and owner confirmed before starting

## Steps

### 1. Connect
```powershell
Connect-SPOService -Url "https://christtech-admin.sharepoint.com"
```

### 2. Create the Site
```powershell
# Communication Site
New-SPOSite -Url "https://christtech.sharepoint.com/sites/SiteName" `
  -Owner "admin@christtech.co.uk" `
  -StorageQuota 10240 `
  -Title "Site Display Name" `
  -Template "SITEPAGEPUBLISHING#0"

# Team Site
New-SPOSite -Url "https://christtech.sharepoint.com/sites/SiteName" `
  -Owner "admin@christtech.co.uk" `
  -StorageQuota 10240 `
  -Title "Site Display Name" `
  -Template "STS#3"
```

### 3. Associate to Intranet Hub
```powershell
Add-SPOHubSiteAssociation `
  -Site "https://christtech.sharepoint.com/sites/SiteName" `
  -HubSite "https://christtech.sharepoint.com/sites/Intranet"
```

### 4. Assign Permissions via Security Group
```powershell
Set-SPOSiteGroup `
  -Site "https://christtech.sharepoint.com/sites/SiteName" `
  -Identity "SG-GroupName-Riverside" `
  -PermissionLevelsToAdd "Full Control"
```

### 5. Create Document Libraries
```powershell
Connect-PnPOnline -Url "https://christtech.sharepoint.com/sites/SiteName" -Interactive

New-PnPList -Title "Library Name" -Template DocumentLibrary
```

### 6. Enable Versioning
```powershell
Set-PnPList -Identity "Library Name" -EnableVersioning $true -MajorVersions 10
```

### 7. Verify
```powershell
Get-SPOSite -Identity "https://christtech.sharepoint.com/sites/SiteName" |
  Select-Object Title, Url, Template, SharingCapability
```

## Notes
- Never create subsites — always create standalone site collections
- Always associate new sites to the Intranet hub immediately after creation
- Always assign permissions via security groups — never direct user permissions
- Always enable versioning with a limit of 10 major versions
- Document the new site in the site collection design document
