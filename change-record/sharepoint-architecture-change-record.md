# Change Record — SharePoint Online Architecture Build

## Change Details

| Field | Detail |
|---|---|
| Change Title | SharePoint Online Site Architecture — Riverside Council |
| Change Reference | CR-001 |
| Change Type | Standard |
| Priority | High |
| Raised By | Member 1 |
| Date Raised | May 2026 |
| Date Implemented | May 2026 |
| Implemented By | Project Team (Members 1–10) |
| Environment | Microsoft 365 — SharePoint Online |
| Tenant Domain | christtech.co.uk |

## Business Driver
Riverside Council has 600 staff storing 15 years of unorganised files on a shared G:\ network drive with no governance. The migration to SharePoint Online requires a clean architecture with strict access controls, particularly for HR and Finance content which must never be accessible to unauthorised staff. An audit is approaching.

## Scope of Change

| Item | Description | Owner |
|---|---|---|
| Hub Site | Intranet hub site created and registered | Member 2 |
| Spoke Sites | HR-Portal, Finance-Portal, IT-Portal, Projects, AllStaff-News | Member 2 |
| Hub Association | All spoke sites associated to Intranet hub | Member 2 |
| Security Groups | 7 Entra ID groups mapped to site permissions | Member 3 |
| Permissions Model | Group-based permissions, no direct user access | Member 3 |
| HR-Portal Libraries | Policies-and-Procedures, Employee-Records, Recruitment | Member 4 |
| Finance-Portal Libraries | Invoices, Budgets, Reports with tiered access | Member 5 |
| Versioning | 10 major versions enabled on all libraries | Member 6 |
| Governance | Self-service site creation disabled | Member 7 |
| External Sharing | Existing guests only at tenant; HR and Finance disabled | Member 8 |
| Documentation | GitHub repository with all design documents | Member 9 |
| Runbooks | Site creation, permissions, restore, sharing runbooks | Member 10 |

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Broken permission inheritance from G:\ migration | High | High | Audit G:\ permissions before migration; map to groups |
| Sites created as subsites instead of site collections | Medium | High | Enforce standalone site creation policy |
| External sharing conflict between tenant and site level | Medium | Medium | Set tenant level first; configure site level within boundary |
| Versioning without limit causes storage growth | High | Medium | Set 10 version limit on all libraries from day one |
| Users sharing files directly instead of using groups | High | Medium | User training and communication before go-live |

## Challenges Encountered

| Challenge | Resolution |
|---|---|
| Permission inheritance on migrated content | Ran permissions audit; reset inheritance to site level only |
| Subsites created instead of site collections | Recreated as standalone site collections |
| External sharing conflict | Set tenant level first; site level within that boundary |
| Versioning storage growth | Retrospectively set 10 version limit on all libraries |
| User confusion over Share vs group access | Documented in training and comms plan |

## Lessons Learned
- Audit G:\ permissions before migration begins — not during
- Set versioning limits from day one — never enable unlimited versioning
- Subsites are a legacy pattern — always create standalone site collections
- The permissions model document is more valuable than the technical configuration
- Train users on Share vs group access before go-live

## Rollback Plan
- Sites can be deleted from SharePoint Admin Centre if incorrectly configured
- Permission changes can be reverted by restoring group membership
- External sharing settings can be changed immediately via PowerShell
- Versioning settings can be adjusted at any time

## Sign-Off

| Role | Name | Date |
|---|---|---|
| IT Manager | | |
| SharePoint Administrator | | |
| Project Lead | | |

## Status
✅ Complete — May 2026
