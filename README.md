# Microsoft-Lab

Eine private Testumgebung mit Entra ID, Microsoft 365, Intune und Azure. Sie läuft teils in der Cloud, teils auf eigener Hardware (Proxmox) und ist vollständig dokumentiert und per Skript reproduzierbar.

Ziel: praktische Erfahrung mit den Werkzeugen, die in IT-Administration und Service Desk täglich gebraucht werden – begleitend zu den Microsoft-Zertifizierungen SC-900, AZ-900 (abgeschlossen), SC-300, AZ-104 und AZ-700.

## Aufbau

| Bereich | Umgebung |
|---|---|
| Cloud | Entra-ID-Tenant, Azure-Abonnement mit Budget-Alarm |
| Lokal | Proxmox VE: Domänencontroller (Windows Server) und Windows-11-Client |
| Automatisierung | PowerShell (Microsoft Graph, Az-Modul), Bicep |

Architekturdiagramm: folgt in [`diagrams/`](diagrams/)

## Phasen

| Phase | Inhalt | Zertifikat | Status |
|---|---|---|---|
| 0 | Vorbereitung: Tenant, Azure-Abo, Budget, Domain, Hypervisor | – | in Arbeit |
| 1 | Entra ID und Identitätsschutz: MFA, Conditional Access, PIM | SC-300 | geplant |
| 2 | Hybride Identität: Active Directory → Entra ID | SC-300, AZ-104 | geplant |
| 3 | Geräteverwaltung mit Intune und Autopilot | MD-102 | geplant |
| 4 | Azure-Infrastruktur: RBAC, Policy, VMs, Speicher, Monitoring | AZ-104 | geplant |
| 5 | Netzwerk: Hub-and-Spoke, Private Endpoints, VPN zum Homelab | AZ-700 | geplant |

Details zu jeder Phase: [`docs/`](docs/)

## Ordner

- `docs/` – eine Seite pro Phase: was eingerichtet wurde, warum, welche Probleme auftraten und wie sie gelöst wurden
- `scripts/` – PowerShell- und Bicep-Dateien zum Aufbauen und Abbauen
- `diagrams/` – Architektur- und Netzpläne

## Hinweise

- Alle Benutzer und Daten sind erfunden.
- Tenant-IDs, Domainnamen, Kennwörter und andere Secrets sind nicht im Repo enthalten; Skripte lesen sie zur Laufzeit aus einem lokalen Tresor (PowerShell SecretManagement).
