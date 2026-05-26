# Riverside Council — SharePoint Online Site Architecture

## Overview
This repository documents the SharePoint Online Site Architecture build for Riverside Council under the `christtech.co.uk` tenant.

The project migrates 600 staff from a shared G:\ network drive to a clean, governed SharePoint Online architecture with hub and spoke site design, group-based permissions, versioning, and external sharing controls.

## Domain
- Tenant: `christtech.co.uk`
- Admin Centre: https://admin.microsoft.com
- SharePoint Admin Centre: https://christtech-admin.sharepoint.com
- User UPN format: `firstname.riverside@christtech.co.uk`

## Repository Structure
```
riverside-sharepoint/
├── README.md
├── design-documents/
│   ├── architecture-overview.md
│   ├── site-collection-design.md
│   ├── permissions-model.md
│   ├── document-library-design.md
│   ├── governance-settings.md
│   └── migration-approach.md
├── runbooks/
│   ├── create-new-site.md
│   ├── configure-site-permissions.md
│   ├── add-user-to-site.md
│   ├── restore-deleted-document.md
│   └── configure-external-sharing.md
├── troubleshooting/
│   └── troubleshooting-guide.md
└── change-record/
    └── sharepoint-architecture-change-record.md
```

## Site Architecture
```
Intranet Hub Site (christtech.sharepoint.com/sites/Intranet)
├── HR-Portal
├── Finance-Portal
├── IT-Portal
├── Projects
└── AllStaff-News
```

## Team Structure
| Member | Responsibility |
|---|---|
| Member 1 | Business Context & Planning |
| Member 2 | Hub Site & Spoke Site Creation |
| Member 3 | Permissions Model & Security Groups |
| Member 4 | HR-Portal Document Libraries |
| Member 5 | Finance-Portal Document Libraries |
| Member 6 | Versioning Configuration |
| Member 7 | Governance Settings |
| Member 8 | External Sharing Configuration |
| Member 9 | GitHub Documentation |
| Member 10 | Runbooks & Troubleshooting |

## Project Status
| Area | Status |
|---|---|
| Hub & Spoke Sites | ✅ Complete |
| Permissions Model | ✅ Complete |
| HR-Portal Libraries | ✅ Complete |
| Finance-Portal Libraries | ✅ Complete |
| Versioning | ✅ Complete |
| Governance Settings | ✅ Complete |
| External Sharing | ✅ Complete |
| Documentation | ✅ Complete |

## Last Updated
May 2026
