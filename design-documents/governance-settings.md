# Governance Settings — Riverside Council SharePoint

## Site Creation Controls
End users are not permitted to create SharePoint sites. Only IT Administrators can create new sites.

### Disable Self-Service Site Creation
```powershell
Connect-SPOService -Url "https://christtech-admin.sharepoint.com"

Set-SPOTenant -DisableSelfServiceSiteCreation $true
```

## External Sharing Settings

### Tenant Level
| Setting | Value |
|---|---|
| External Sharing | Existing guests only |
| Allow guests to share items | No |
| Guest access expires after | 30 days |
| Anyone links | Disabled |

### Site Level
| Site | External Sharing Setting |
|---|---|
| Intranet | Existing guests only |
| HR-Portal | Disabled — no external sharing |
| Finance-Portal | Disabled — no external sharing |
| IT-Portal | Existing guests only |
| Projects | Existing guests only |
| AllStaff-News | Disabled — no external sharing |

### PowerShell — Set External Sharing
```powershell
# Tenant level
Set-SPOTenant -SharingCapability ExistingExternalUserSharingOnly

# HR-Portal — disable completely
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/HR-Portal" `
  -SharingCapability Disabled

# Finance-Portal — disable completely
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/Finance-Portal" `
  -SharingCapability Disabled

# IT-Portal — existing guests only
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/IT-Portal" `
  -SharingCapability ExistingExternalUserSharingOnly
```

## Storage Quotas
| Site | Quota |
|---|---|
| Intranet | 10 GB |
| HR-Portal | 10 GB |
| Finance-Portal | 10 GB |
| IT-Portal | 10 GB |
| Projects | 20 GB |
| AllStaff-News | 10 GB |

## Key Governance Rules
- No direct user permissions — groups only
- No folder-level permission inheritance breaks
- No subsites — standalone site collections only
- Versioning limit of 10 major versions on all libraries
- External sharing disabled on HR and Finance sites
- IT Admin is the only role that can create new sites
- All new sites must be associated to the Intranet hub

## Key Lesson — External Sharing Conflicts
The org-level external sharing setting was more restrictive than some site-level settings. SharePoint always applies the more restrictive of the two settings. Site-level settings cannot be less restrictive than the tenant level. Always set the tenant level first, then configure site-level settings within that boundary.
