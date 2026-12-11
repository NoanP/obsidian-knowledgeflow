---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# SSH verbinden und Befehle

## Use Case

Einen eigenen oder ausdrücklich freigegebenen Server verwalten. Ersetze `admin` und `server.example.invalid` durch bestätigte Zugangsdaten. Die Beispieldomain ist absichtlich nicht erreichbar. Ein SSH-Client allein startet keinen SSH-Server.

## Erster Zugang

1. Adresse, Benutzer, Port und vorgesehenen Host-Fingerprint von der zuständigen Person beziehen.
2. `ssh admin@server.example.invalid` starten.
3. Beim Erstkontakt den angezeigten Host-Fingerprint über den unabhängigen bekannten Kanal vergleichen. Erst dann bestätigen.
4. Nach erfolgreicher Anmeldung mit `hostname` und `whoami` das Ziel prüfen; mit `exit` abmelden.

SSH verschlüsselt die Verbindung und kann entfernte Befehle ausführen. Die Hostprüfung nicht deaktivieren. [OpenSSH ssh](https://man.openbsd.org/ssh).

## Wichtige Commands

| Befehl | Funktion |
| --- | --- |
| `ssh -V` | Lokale Version anzeigen. |
| `ssh admin@server.example.invalid` | Anmeldung starten. |
| `ssh -p 2222 admin@server.example.invalid` | Anderen Port verwenden. |
| `ssh -i ~/.ssh/id_ed25519_it admin@server.example.invalid` | Schlüsseldatei wählen. |
| `ssh -v admin@server.example.invalid` | Verbindungsdiagnose ausgeben. |
| `ssh -G lab` | Wirksame Konfiguration für Alias `lab` anzeigen. |
| `ssh lab 'hostname; whoami'` | Zwei lesende Befehle auf dem Ziel ausführen. |
| `ssh -o ConnectTimeout=5 lab` | Verbindungsaufbau zeitlich begrenzen. |
| `exit` | Entfernte Shell verlassen. |

## Fehlerbild → nächster Schritt

- **Timeout:** VPN, Adresse und Port prüfen → [[IT 08 - Netzwerk DNS und HTTP]].
- **Connection refused:** Ziel erreichbar, aber dort eventuell kein passender Dienst.
- **Permission denied:** Benutzer und Schlüssel prüfen → [[IT 03 - SSH-Schlüssel und Konfiguration]].
- **Host identification changed:** Stoppen und Änderung klären; nicht blind bekannte Hostschlüssel löschen.

Diagnoseausgaben vor Weitergabe auf interne Namen und Pfade prüfen. Dateitransfer und Tunnel: [[IT 04 - SSH-Dateitransfer und Tunnel]].
