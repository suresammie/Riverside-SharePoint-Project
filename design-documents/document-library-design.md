# Document Library Design — Riverside Council

## HR-Portal Libraries

| Library Name | Access | Versioning | Purpose |
|---|---|---|---|
| Policies-and-Procedures | All staff read, HR full control | 10 major versions | Company-wide HR policies |
| Employee-Records | HR only | 10 major versions | Staff personal records — GDPR sensitive |
| Recruitment | HR only | 10 major versions | Job postings, applications, interview notes |

## Finance-Portal Libraries

| Library Name | Access | Versioning | Purpose |
|---|---|---|---|
| Invoices | Finance only | 10 major versions | Supplier and client invoices |
| Budgets | Finance + Management | 10 major versions | Departmental and project budgets |
| Reports | Finance + Management + Directors | 10 major versions | Financial reports and board packs |

## Versioning Configuration
All libraries are configured with:
- Major versioning enabled
- Maximum versions retained: 10
- Minor (draft) versioning: disabled for simplicity
- Require content approval: disabled

### PowerShell — Enable Versioning
```powershell
Connect-PnPOnline -Url "https://christtech.sharepoint.com/sites/HR-Portal" -Interactive

Set-PnPList -Identity "Policies-and-Procedures" `
  -EnableVersioning $true `
  -MajorVersions 10

Set-PnPList -Identity "Employee-Records" `
  -EnableVersioning $true `
  -MajorVersions 10

Set-PnPList -Identity "Recruitment" `
  -EnableVersioning $true `
  -MajorVersions 10
```

```powershell
Connect-PnPOnline -Url "https://christtech.sharepoint.com/sites/Finance-Portal" -Interactive

Set-PnPList -Identity "Invoices" -EnableVersioning $true -MajorVersions 10
Set-PnPList -Identity "Budgets"  -EnableVersioning $true -MajorVersions 10
Set-PnPList -Identity "Reports"  -EnableVersioning $true -MajorVersions 10
```

## Key Lesson — Versioning Limits
Enabling versioning with no limit on a library containing 50,000 documents caused significant overnight storage growth. Always set a version limit from day one. Retrospectively applying a limit does not immediately delete excess versions — it only prevents new ones beyond the limit.

## Column Standards
All libraries include these default columns:
| Column | Type | Purpose |
|---|---|---|
| Title | Single line of text | Document name |
| Department | Choice | Owning department |
| Document Type | Choice | Policy / Report / Invoice / Record |
| Review Date | Date | When document should be reviewed |
| Owner | Person | Document owner |
