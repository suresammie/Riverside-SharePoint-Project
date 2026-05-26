# Permissions Model — Riverside Council SharePoint

## Core Principle
All permissions are assigned via Entra ID security groups. Direct user permissions are never granted. This ensures that when staff join, move departments, or leave, access is controlled by group membership — not by individual SharePoint permission entries.

## Why Not Folder-Level Permissions (Anti-Pattern)
Breaking permission inheritance at the folder or document level is an anti-pattern because:
- It creates hidden permissions that are invisible to site owners
- It makes auditing access nearly impossible at scale
- It causes "Access Denied" errors that are difficult to trace
- It prevents clean migration and reorganisation of content
- It replicates the G:\ drive problem in SharePoint

**Rule:** Permission inheritance is broken at site level only — never at library, folder, or document level.

## Security Groups

| Group Name | Members | Access Level |
|---|---|---|
| SG-AllStaff-Riverside | All 600 staff | Read on AllStaff-News, IT-Portal, Intranet |
| SG-HR-Riverside | HR department | Full Control on HR-Portal |
| SG-Finance-Riverside | Finance department | Full Control on Finance-Portal |
| SG-Management-Riverside | Management team | Read on Finance — Budgets and Reports |
| SG-Directors-Riverside | Directors only | Read on Finance — Reports only |
| SG-IT-Riverside | IT department | Full Control on IT-Portal |
| SG-Projects-Riverside | Project members | Edit on Projects site |

## Site Permission Matrix

| Site | SG-AllStaff | SG-HR | SG-Finance | SG-Management | SG-Directors | SG-IT |
|---|---|---|---|---|---|---|
| Intranet Hub | Read | Read | Read | Read | Read | Full Control |
| HR-Portal | — | Full Control | — | — | — | Full Control |
| Finance-Portal | — | — | Full Control | Read | Read | Full Control |
| IT-Portal | Read | Read | Read | Read | Read | Full Control |
| Projects | Edit | — | Edit | Edit | Read | Full Control |
| AllStaff-News | Read | Read | Read | Read | Read | Full Control |

## Document Library Permission Matrix

### HR-Portal Libraries
| Library | SG-AllStaff | SG-HR |
|---|---|---|
| Policies-and-Procedures | Read | Full Control |
| Employee-Records | — | Full Control |
| Recruitment | — | Full Control |

### Finance-Portal Libraries
| Library | SG-Finance | SG-Management | SG-Directors |
|---|---|---|---|
| Invoices | Full Control | — | — |
| Budgets | Full Control | Read | — |
| Reports | Full Control | Read | Read |

## PowerShell — Assign Site Permissions
```powershell
# Example: Assign HR group to HR-Portal
$web = Get-SPOSite -Identity "https://christtech.sharepoint.com/sites/HR-Portal"
Set-SPOSiteGroup -Site $web.Url -Identity "SG-HR-Riverside" -PermissionLevelsToAdd "Full Control"
```
