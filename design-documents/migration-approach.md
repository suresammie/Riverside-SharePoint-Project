# Migration Approach — G:\ Drive to SharePoint Online

## Overview
Riverside Council is migrating 15 years of unorganised files from a shared G:\ network drive to SharePoint Online. The migration must map content to the new hub and spoke architecture while establishing clean group-based permissions.

## Migration Phases

### Phase 1 — Audit (Before Migration)
Audit the G:\ drive before any migration begins:
- Map all existing folder structures
- Identify who has access to what (permissions audit)
- Flag sensitive content: HR records, Finance documents, personal data
- Identify duplicate and obsolete files for deletion before migration
- Document the mapping from G:\ folders to SharePoint libraries

### Phase 2 — SharePoint Build
Build the full SharePoint architecture before migrating any content:
- Create all sites and associate to hub
- Configure all permissions using security groups
- Create all document libraries with correct columns
- Enable versioning on all libraries
- Configure governance settings

### Phase 3 — Migration
Migrate content in this order:
1. IT-Portal — lowest risk, test the migration process
2. AllStaff-News — general content, low sensitivity
3. Projects — project files
4. Finance-Portal — sensitive, migrate last within Finance
5. HR-Portal — most sensitive, migrate last

### Phase 4 — Validation
After each site migration:
- Verify file counts match source
- Test permissions — confirm HR staff can access HR-Portal, Finance cannot
- Test that all-staff can read Policies-and-Procedures but not Employee-Records
- Check versioning is working
- Remove G:\ drive access for migrated content

## G:\ to SharePoint Mapping

| G:\ Folder | SharePoint Site | Library |
|---|---|---|
| G:\HR\Policies | HR-Portal | Policies-and-Procedures |
| G:\HR\Staff Records | HR-Portal | Employee-Records |
| G:\HR\Recruitment | HR-Portal | Recruitment |
| G:\Finance\Invoices | Finance-Portal | Invoices |
| G:\Finance\Budgets | Finance-Portal | Budgets |
| G:\Finance\Reports | Finance-Portal | Reports |
| G:\IT | IT-Portal | Documents |
| G:\Projects | Projects | Documents |
| G:\AllStaff | AllStaff-News | Documents |

## Migration Tool
Use SharePoint Migration Tool (SPMT) or Microsoft 365 Migration Manager for bulk content migration.

## Key Lesson
Audit existing permissions on the G:\ drive before migration, not during. Mapping ad-hoc folder permissions to a clean group-based model takes weeks if discovered late. Every unique folder permission on the G:\ drive must be consciously mapped to a group in SharePoint — or deliberately removed.
