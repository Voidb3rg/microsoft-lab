# Phase 0 – Vorbereitung

Ziel: alle Konten, Grenzen und die lokale Hardware stehen, bevor die erste Übung beginnt.

## Ergebnis

- [x] Azure-Konto und Entra-ID-Tenant (Entra ID Free)
- [x] Eigenes Admin-Konto im Tenant (Globaler Administrator + Besitzer am Abonnement), MFA mit Microsoft Authenticator
- [x] Budget 20 €/Monat mit Warnungen bei 50 % und 90 % (tatsächlich) sowie 100 % (Prognose)
- [ ] Eigene Domain im Tenant verifiziert (TXT-Eintrag beim DNS-Anbieter)
- [ ] Repo mit Grundstruktur
- [ ] Proxmox-Host aktualisiert, Backups auf NAS
- [ ] VMs DC01 und CLIENT01 angelegt

## Entscheidungen

| Thema | Entscheidung | Warum |
|---|---|---|
| Lizenz | Entra ID Free als Basis, Testversionen (P2, M365 Business Premium) gezielt pro Phase | Testzeiträume sind kurz, also erst starten, wenn sie gebraucht werden |
| Admin-Konto | Eigenes Konto im Tenant statt des Microsoft-Kontos, mit dem das Abo angelegt wurde | Das Registrierungskonto ist im Tenant nur ein externes Konto; das stört später bei Conditional Access |
| Domain | Separate Lab-Domain statt der privaten Domain | Kein Risiko für echte Dienste und E-Mail |
| AD-Domäne | Unterdomäne der Lab-Domain statt `.local` | Gleicher UPN-Suffix lokal und in Entra ID, kein Umbenennen bei der Synchronisierung |
| Hypervisor | Proxmox VE auf eigenem Rechner (4 Kerne, 16 GB RAM, SSD) | Snapshots, vTPM für Windows 11, nur bei Bedarf eingeschaltet |
| Kosten | Budget-Alarm vor der ersten Ressource; Ressourcengruppe pro Übung | Kosten bleiben sichtbar, Übungen lassen sich vollständig löschen |

## Was ich gelernt habe

- **Entra-Rollen und Azure-RBAC sind getrennt.** Der Globale Administrator verwaltet den Tenant, hat aber nicht automatisch Zugriff auf das Azure-Abonnement. Dafür braucht es eine eigene Rollenzuweisung (z. B. Besitzer) über die Zugriffssteuerung (IAM).
- **Ein privates Microsoft-Konto gehört erst nach abgeschlossener Azure-Registrierung zu einem Tenant.** Vorher landet die Anmeldung im allgemeinen Verzeichnis für Privatkonten, und Admin-Portale verweigern den Zugriff.

## Probleme und Lösungen

| Problem | Ursache | Lösung |
|---|---|---|
| Anmeldung am Entra Admin Center schlug fehl: „Benutzerkonto ist im Mandanten ‚Microsoft Services‘ nicht vorhanden“ | Azure-Registrierung noch nicht abgeschlossen, daher noch kein eigener Tenant | Registrierung unter signup.azure.com abschließen, danach über portal.azure.com anmelden |
