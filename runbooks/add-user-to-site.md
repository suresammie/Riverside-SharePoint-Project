# Runbook — Add User to a Site

## Prerequisites
- User Administrator role in Entra ID
- Know which security group controls access to the target site

## Process
Users are never added directly to SharePoint sites. Access is granted by adding the user to the relevant Entra ID security group.

## Steps

### 1. Identify the Correct Security Group
| If user needs access to | Add them to |
|---|---|
| HR-Portal | SG-HR-Riverside |
| Finance-Portal | SG-Finance-Riverside |
| Finance Budgets and Reports (read) | SG-Management-Riverside |
| Finance Reports only (read) | SG-Directors-Riverside |
| IT-Portal | SG-IT-Riverside |
| Projects | SG-Projects-Riverside |
| All sites (read) | SG-AllStaff-Riverside |

### 2. Add User to Security Group via PowerShell
```powershell
Connect-MgGraph -Scopes "Group.ReadWrite.All", "User.Read.All"

$groupId = (Get-MgGroup -Filter "DisplayName eq 'SG-HR-Riverside'").Id
$userId  = (Get-MgUser -Filter "UserPrincipalName eq 'firstname.riverside@christtech.co.uk'").Id

New-MgGroupMember -GroupId $groupId -DirectoryObjectId $userId
Write-Host "User added to group — SharePoint access will propagate within minutes"
```

### 3. Verify Group Membership
```powershell
Get-MgGroupMember -GroupId $groupId | ForEach-Object {
  Get-MgUser -UserId $_.Id | Select-Object DisplayName, UserPrincipalName
}
```

## Notes
- SharePoint access propagates within a few minutes of group membership change
- If user still cannot access after 15 minutes, ask them to sign out and sign back in
- Never add a user directly to a SharePoint site — always use the security group
- Document the access request and approval in the change record
