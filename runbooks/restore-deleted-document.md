# Runbook — Restore a Deleted Document

## Prerequisites
- Site Owner or SharePoint Administrator role
- Document deleted within the last 93 days (first and second stage recycle bin combined)

## Option A — Restore from Site Recycle Bin (User or Owner)

### Steps
1. Go to the SharePoint site where the document was deleted
2. Click the cog icon → Site contents
3. Click Recycle bin (bottom left)
4. Find the deleted document
5. Select it and click Restore
6. Document returns to its original location

## Option B — Restore from Second Stage Recycle Bin (Admin)
Items deleted from the first stage recycle bin go to the second stage for a further period.

1. Go to the SharePoint site
2. Click Recycle bin
3. Click Second-stage recycle bin (bottom of page)
4. Find and restore the document

## Option C — Restore via PowerShell
```powershell
Connect-PnPOnline -Url "https://christtech.sharepoint.com/sites/HR-Portal" -Interactive

# List items in recycle bin
Get-PnPRecycleBinItem | Select-Object Title, DirName, DeletedDate, DeletedByName

# Restore specific item by ID
Restore-PnPRecycleBinItem -Identity "<item-id>" -Force
```

## Option D — Restore Previous Version (Document Still Exists)
If the document exists but needs to be rolled back to an earlier version:

1. Go to the document library
2. Click the three dots next to the document
3. Click Version history
4. Find the version to restore
5. Click the dropdown next to that version → Restore

## Notes
- First stage recycle bin: retained for 93 days
- Second stage recycle bin: retained until storage quota is reached or 93 days total
- Versioning must be enabled to restore previous versions — all libraries have 10 major versions retained
- If the document is older than 93 days, it cannot be recovered from the recycle bin — escalate to IT Admin for backup restore
