# Site Collection Design — Riverside Council

## Site Collections

| Site Name | URL | Type | Hub Association | Owner |
|---|---|---|---|---|
| Intranet | /sites/Intranet | Communication Site | Hub Root | IT Admin |
| HR-Portal | /sites/HR-Portal | Communication Site | Intranet Hub | HR Manager |
| Finance-Portal | /sites/Finance-Portal | Communication Site | Intranet Hub | Finance Manager |
| IT-Portal | /sites/IT-Portal | Communication Site | Intranet Hub | IT Admin |
| Projects | /sites/Projects | Team Site | Intranet Hub | IT Admin |
| AllStaff-News | /sites/AllStaff-News | Communication Site | Intranet Hub | IT Admin |

## Creation Order
Sites must be created in this order:
1. Intranet Hub Site — must exist before any spoke can be associated
2. HR-Portal
3. Finance-Portal
4. IT-Portal
5. Projects
6. AllStaff-News
7. Associate all spoke sites to the Intranet hub

## PowerShell — Create Sites

### Connect
```powershell
Connect-SPOService -Url "https://christtech-admin.sharepoint.com"
```

### Create Hub Site
```powershell
New-SPOSite -Url "https://christtech.sharepoint.com/sites/Intranet" `
  -Owner "admin@christtech.co.uk" `
  -StorageQuota 10240 `
  -Title "Riverside Council Intranet" `
  -Template "SITEPAGEPUBLISHING#0"

Register-SPOHubSite -Site "https://christtech.sharepoint.com/sites/Intranet"
```

### Create Spoke Sites
```powershell
$spokeSites = @(
  @{ Url="https://christtech.sharepoint.com/sites/HR-Portal";       Title="HR Portal";       Template="SITEPAGEPUBLISHING#0" },
  @{ Url="https://christtech.sharepoint.com/sites/Finance-Portal";  Title="Finance Portal";  Template="SITEPAGEPUBLISHING#0" },
  @{ Url="https://christtech.sharepoint.com/sites/IT-Portal";       Title="IT Portal";       Template="SITEPAGEPUBLISHING#0" },
  @{ Url="https://christtech.sharepoint.com/sites/Projects";        Title="Projects";        Template="STS#3" },
  @{ Url="https://christtech.sharepoint.com/sites/AllStaff-News";   Title="AllStaff News";   Template="SITEPAGEPUBLISHING#0" }
)

foreach ($site in $spokeSites) {
  New-SPOSite -Url $site.Url -Owner "admin@christtech.co.uk" `
    -StorageQuota 10240 -Title $site.Title -Template $site.Template
  Write-Host "Created: $($site.Title)"
}
```

### Associate Spokes to Hub
```powershell
$spokes = @(
  "https://christtech.sharepoint.com/sites/HR-Portal",
  "https://christtech.sharepoint.com/sites/Finance-Portal",
  "https://christtech.sharepoint.com/sites/IT-Portal",
  "https://christtech.sharepoint.com/sites/Projects",
  "https://christtech.sharepoint.com/sites/AllStaff-News"
)

foreach ($spoke in $spokes) {
  Add-SPOHubSiteAssociation -Site $spoke `
    -HubSite "https://christtech.sharepoint.com/sites/Intranet"
  Write-Host "Associated: $spoke"
}
```

## Key Lesson
Hub site association requires sites to be standalone site collections. Two departments were initially created as subsites and had to be recreated as standalone site collections before they could be associated with the hub.
