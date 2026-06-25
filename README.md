# AD Learning Path 20 — Delegate OU Administration

## Objective
Grant a lab operator limited management rights inside `OU=Workstations` without granting domain-wide administration.

## Prerequisites
- Workstations and Groups OUs
- Dedicated operator group
- Test operator account
- RSAT installed

## Setup
1. Create `GG-OU-Workstations-Operators`.
2. Open AD Users and Computers and run the Delegation of Control Wizard on the Workstations OU.
3. Select only the computer-management tasks required by the exercise.
4. Sign in with the test operator account and manage a disposable computer object inside the OU.
5. Confirm the same account cannot manage objects in other OUs.
6. Record the OU ACL and group membership.

```powershell
$DomainDN = (Get-ADDomain).DistinguishedName
New-ADGroup -Name 'GG-OU-Workstations-Operators' -GroupScope Global `
    -GroupCategory Security -Path "OU=Groups,$DomainDN" `
    -Description 'Lab workstation OU operators'

dsacls.exe "OU=Workstations,$DomainDN"
```

## Validation
Run with the delegated test account:
```powershell
New-ADComputer -Name 'CL-DELEGATION-TEST' `
    -Path 'OU=Workstations,DC=corp,DC=lab'
Get-ADComputer CL-DELEGATION-TEST
```
Verify an operation outside `OU=Workstations` is not permitted.

## Evidence
Store the task list, group membership, OU ACL, successful in-scope test, unsuccessful out-of-scope test, screenshots, troubleshooting, and final result under `evidence/`.

## Troubleshooting
- Rights not active: sign out and back in, then verify group membership and the target OU.
- Unexpected rights: inspect inherited entries and repeat the wizard with a narrower task selection.
- Wrong target: confirm the distinguished name before testing.

## Security notes
Use groups for delegation, limit the scope to the required OU, and review custom delegation regularly.

## Cleanup
Remove the disposable test computer. Remove the lab delegation and operator group only when the exercise is complete.

## References
- Microsoft Learn: Delegation of Control Wizard
- Microsoft Learn: Active Directory permissions

## Next activity
`AD-Learning-Path-21-Create-an-SMB-File-Share`
