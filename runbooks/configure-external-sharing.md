# Runbook — Configure External Sharing

## Prerequisites
- SharePoint Administrator role
- Tenant-level setting must be configured before site-level settings
- Site-level settings cannot be less restrictive than the tenant level

## Step 1 — Set Tenant Level External Sharing
```powershell
Connect-SPOService -Url "https://christtech-admin.sharepoint.com"

Set-SPOTenant -SharingCapability ExistingExternalUserSharingOnly
```

## Step 2 — Configure Per-Site External Sharing

```powershell
# HR-Portal — Disabled
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/HR-Portal" `
  -SharingCapability Disabled

# Finance-Portal — Disabled
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/Finance-Portal" `
  -SharingCapability Disabled

# IT-Portal — Existing guests only
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/IT-Portal" `
  -SharingCapability ExistingExternalUserSharingOnly

# Projects — Existing guests only
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/Projects" `
  -SharingCapability ExistingExternalUserSharingOnly

# AllStaff-News — Disabled
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/AllStaff-News" `
  -SharingCapability Disabled

# Intranet — Existing guests only
Set-SPOSite -Identity "https://christtech.sharepoint.com/sites/Intranet" `
  -SharingCapability ExistingExternalUserSharingOnly
```

## Step 3 — Verify
```powershell
Get-SPOSite -Limit All |
  Select-Object Title, Url, SharingCapability |
  Sort-Object Title
```

## Sharing Capability Values Reference
| Value | Meaning |
|---|---|
| Disabled | No external sharing at all |
| ExistingExternalUserSharingOnly | Only previously invited guests |
| ExternalUserSharingOnly | Any authenticated external user |
| ExternalUserAndGuestSharing | Anyone including anonymous |

## Key Lesson
The org-level external sharing setting always wins when it is more restrictive than the site-level setting. If the tenant is set to ExistingExternalUserSharingOnly, a site cannot be set to ExternalUserAndGuestSharing. Configure the tenant level first, then configure site levels within that boundary.
