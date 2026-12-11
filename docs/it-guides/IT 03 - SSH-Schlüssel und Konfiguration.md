---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# SSH-Schlüssel und Konfiguration

## Use Case

Einen ausdrücklich freigegebenen Zugang mit eigenem Schlüssel und bequemem Alias verwenden. Privater Schlüssel bleibt privat; nur die `.pub`-Datei wird auf der Gegenseite hinterlegt.

## Neuen Schlüssel anlegen

Zuerst bestehende Dateien mit `ls -la ~/.ssh` prüfen. Wenn `id_ed25519_it` bereits existiert, einen anderen Namen wählen und nicht überschreiben.

```bash
ssh-keygen -t ed25519 -C "it-lernzugang" -f "$HOME/.ssh/id_ed25519_it"
ssh-keygen -lf "$HOME/.ssh/id_ed25519_it.pub"
```

Eine Passphrase im interaktiven Dialog setzen. `-lf` zeigt den Fingerprint. Die öffentliche Datei durch die zuständige Administration für den richtigen Account hinterlegen lassen; das Erzeugen allein erteilt keinen Serverzugriff. [OpenSSH ssh-keygen](https://man.openbsd.org/ssh-keygen).

## Alias konfigurieren

Diesen Block nach Prüfung in `~/.ssh/config` ergänzen, vorhandene Einträge erhalten:

```sshconfig
Host lab
    HostName server.example.invalid
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519_it
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

`IdentitiesOnly` begrenzt angebotene Identitäten. Die Alive-Einstellungen helfen bei Verbindungsüberwachung, ersetzen aber kein VPN. Spezifische Hostblöcke vor allgemeinen Defaults anordnen, da typischerweise der erste gesetzte Wert gilt. [OpenSSH ssh_config](https://man.openbsd.org/ssh_config).

## Schlüssel-Agent und Rechte

| Befehl | Funktion |
| --- | --- |
| `ssh-add -l` | Fingerprints geladener Schlüssel anzeigen. |
| `ssh-add -t 1h ~/.ssh/id_ed25519_it` | Schlüssel zeitlich begrenzt einem laufenden Agenten hinzufügen. |
| `ssh-add -d ~/.ssh/id_ed25519_it` | Diese Identität aus dem Agenten entfernen. |
| `chmod 700 ~/.ssh` | Zugriff auf den eigenen SSH-Ordner begrenzen. |
| `chmod 600 ~/.ssh/id_ed25519_it ~/.ssh/config` | Privaten Schlüssel und Konfiguration beschränken. |

Ein laufender SSH-Agent ist Voraussetzung für `ssh-add`; nicht auf jedem System automatisch vorhanden. [OpenSSH ssh-add](https://man.openbsd.org/ssh-add), [chmod](https://man.openbsd.org/chmod).

## Prüfen und Rücknahme

Mit `ssh -G lab`, dann `ssh lab` testen. Zur Rücknahme den eigenen Alias nach Sicherung entfernen und den öffentlichen Schlüssel auf dem Server gezielt widerrufen lassen. Eine lokale Datei zu löschen widerruft keine bereits eingerichtete Berechtigung.

Verwandt: [[IT 02 - SSH verbinden und Befehle]] · [[IT 09 - Dateirechte und sudo]].
