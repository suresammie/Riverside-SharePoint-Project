# Troubleshooting Guide — SharePoint Online

## Issue 1: Access Denied Error

**Symptom:** User receives "Access Denied" when trying to open a site or document.

**Cause A:** User is not in the correct security group.
**Fix:**
1. Identify which group controls access to that site (see permissions-model.md)
2. Check if the user is a member of that group
```powershell
Connect-MgGraph -Scopes "Group.Read.All", "User.Read.All"
$userId = (Get-MgUser -Filter "UserPrincipalName eq 'user@christtech.co.uk'").Id
Get-MgUserMemberOf -UserId $userId | Select-Object Id
```
3. Add the user to the correct group if missing

**Cause B:** Unique permissions exist on a folder or document that override the site permission.
**Fix:** Check for broken permission inheritance on the item. Remove unique permissions and restore inheritance.

**Cause C:** User's group membership has not propagated to SharePoint yet.
**Fix:** Ask user to sign out and sign back in. SharePoint caches permissions — a fresh session picks up new group membership.

---

## Issue 2: Broken Permission Inheritance

**Symptom:** Users have access to files they should not, or cannot access files they should.

**Cause:** Permission inheritance was broken at a folder or document level — either during migration or by an end user clicking Share.

**Fix:**
1. Go to the library or folder
2. Click the three dots → Manage access
3. Click Stop sharing or Reset to parent permissions
4. Verify the correct group permissions now apply

**Prevention:** Educate users on the difference between Share (creates unique permissions) and using proper group-based access. Disable the Share button for non-owners where possible.

---

## Issue 3: Sharing Link Issues

**Symptom:** User tries to share a file externally but the option is greyed out or returns an error.

**Cause A:** External sharing is disabled at the site level (HR-Portal and Finance-Portal are disabled by design).
**Fix:** Explain to the user that external sharing is disabled on this site for security reasons. If sharing is genuinely needed, raise a change request.

**Cause B:** Tenant-level external sharing is more restrictive than the site-level setting.
**Fix:** Check tenant setting first
```powershell
Get-SPOTenant | Select-Object SharingCapability
```
The site cannot be less restrictive than the tenant. Adjust tenant setting if appropriate.

---

## Issue 4: Versioning — Cannot Restore Previous Version

**Symptom:** User cannot find a previous version of a document.

**Cause A:** Versioning was not enabled when the document was first created.
**Fix:** Versioning cannot recover versions that predate its enablement. Only versions created after versioning was enabled are available.

**Cause B:** The version limit of 10 has been reached and older versions were automatically deleted.
**Fix:** Only the 10 most recent major versions are retained by design. Older versions are permanently deleted. Advise user and restore the closest available version.

**How to restore:**
1. Navigate to the document
2. Click three dots → Version history
3. Click the dropdown next to the version → Restore

---

## Issue 5: Hub Site Association Failing

**Symptom:** Cannot associate a site to the Intranet hub.

**Cause:** The site was created as a subsite rather than a standalone site collection.
**Fix:** Subsites cannot be associated to hub sites. The subsite must be recreated as a standalone site collection.

```powershell
# Verify site is a standalone site collection (not a subsite)
Get-SPOSite -Identity "https://christtech.sharepoint.com/sites/SiteName" |
  Select-Object Url, Template
```

If the site URL contains a path beyond `/sites/SiteName/subsitename` it is a subsite and must be recreated.

---

## Issue 6: Storage Growing Unexpectedly

**Symptom:** SharePoint storage quota being consumed faster than expected.

**Cause:** Versioning was enabled without a limit, or files with many versions were migrated.

**Fix:** Set version limits on all libraries
```powershell
Connect-PnPOnline -Url "https://christtech.sharepoint.com/sites/SiteName" -Interactive
Set-PnPList -Identity "Library Name" -EnableVersioning $true -MajorVersions 10
```

Note: Setting a limit does not immediately delete excess versions. It only prevents new versions beyond the limit. Old excess versions must be manually trimmed using the SharePoint Version History Trimming feature in the SharePoint Admin Centre.

---

## Propagation Time Reference

| Action | Expected Time |
|---|---|
| Security group membership to SharePoint access | 5–15 minutes |
| External sharing setting change | Near immediate |
| Hub site association | Near immediate |
| Versioning limit change | Immediate for new versions |
| Site creation | 5–10 minutes |
