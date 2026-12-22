# Service Accounts

## Managed Service Accounts (MSA / gMSA)

None discovered (`Get-ADServiceAccount -Filter *` returned 0 accounts).

## Flagged Service-Like User Accounts

Accounts returned by `Get-ADUser` matching `PasswordNeverExpires -eq $true` or having a `ServicePrincipalName`:

| Name | SamAccountName | Enabled | PasswordNeverExpires | Description | Group Memberships |
| --- | --- | --- | --- | --- | --- |
| `Administrator` | `Administrator` | `true` | `true` | Built-in account for administering the computer/domain | `Group Policy Creator Owners`, `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `Administrators` |
| `Guest` | `Guest` | `false` | `true` | Built-in account for guest access to the computer/domain | `Guests` |
| `krbtgt` | `krbtgt` | `false` | `false` | Key Distribution Center Service Account | `Denied RODC Password Replication Group` |