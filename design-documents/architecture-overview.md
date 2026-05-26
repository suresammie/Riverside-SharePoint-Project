# Architecture Overview — Riverside Council SharePoint Online

## Business Context
Riverside Council has 600 staff storing files on a shared G:\ network drive with 15 years of unorganised content and no governance. The migration to SharePoint Online requires a clean hub and spoke architecture with strict permission controls. HR and Finance files must never be accessible to non-authorised staff.

## Design Principles
- Hub and spoke model — one Intranet hub with five department spoke sites
- Group-based permissions only — no direct user permissions ever
- Permission inheritance broken at site level only — never at folder or document level
- Versioning enabled on all libraries with a 10 major version limit
- External sharing restricted to existing guests only
- End users cannot create new sites

## Hub and Spoke Architecture

```
Intranet Hub Site
christtech.sharepoint.com/sites/Intranet
│
├── HR-Portal
│   christtech.sharepoint.com/sites/HR-Portal
│
├── Finance-Portal
│   christtech.sharepoint.com/sites/Finance-Portal
│
├── IT-Portal
│   christtech.sharepoint.com/sites/IT-Portal
│
├── Projects
│   christtech.sharepoint.com/sites/Projects
│
└── AllStaff-News
    christtech.sharepoint.com/sites/AllStaff-News
```

## Site Types
| Site | Type | Purpose |
|---|---|---|
| Intranet | Communication Site (Hub) | Organisation-wide news and navigation |
| HR-Portal | Communication Site (Spoke) | HR policies, records, recruitment |
| Finance-Portal | Communication Site (Spoke) | Invoices, budgets, financial reports |
| IT-Portal | Communication Site (Spoke) | IT documentation and support |
| Projects | Team Site (Spoke) | Cross-department project collaboration |
| AllStaff-News | Communication Site (Spoke) | All-staff announcements |

## Key Design Decisions
- All sites are standalone site collections — never subsites. Subsites are a legacy pattern that prevents independent permission management and hub association.
- Navigation is managed at the hub level — spoke sites inherit hub navigation automatically
- All permissions are assigned via Entra ID security groups — this ensures joiners and leavers are handled by group membership, not individual site permission grants

## Tenant Details
| Field | Value |
|---|---|
| Tenant | christtech.co.uk |
| SharePoint URL | christtech.sharepoint.com |
| Admin Centre | https://christtech-admin.sharepoint.com |
| Staff Count | 600 |
