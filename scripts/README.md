# Skripte

| Skript | Phase | Zweck |
|---|---|---|
| _folgt_ | 1 | Testbenutzer aus CSV anlegen (Microsoft Graph) |

## Voraussetzungen

- PowerShell 7
- Module: `Microsoft.Graph`, `Az`, `Microsoft.PowerShell.SecretManagement`, `Microsoft.PowerShell.SecretStore`
- Azure CLI und Bicep

```powershell
Install-Module Microsoft.Graph, Az, Microsoft.PowerShell.SecretManagement, Microsoft.PowerShell.SecretStore -Scope CurrentUser
```

## Secrets

Skripte enthalten keine Kennwörter, Tenant-IDs oder Domainnamen. Sie lesen diese Werte aus einem lokalen Tresor:

```powershell
Register-SecretVault -Name LabVault -ModuleName Microsoft.PowerShell.SecretStore -DefaultVault
Set-Secret -Name LabTenantId -Secret '<tenant-id>'
Set-Secret -Name LabDomain   -Secret '<lab-domain>'
```
