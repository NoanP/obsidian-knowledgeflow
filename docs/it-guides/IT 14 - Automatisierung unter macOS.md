---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Automatisierung unter macOS

## Use Case

Ein eigenes geprüftes Skript regelmässig ausführen, etwa einen lokalen Bericht erzeugen. Erst den manuellen Lauf stabilisieren, danach planen. Diese Sammlung richtet selbst keinen Hintergrundjob ein.

## Welcher Mechanismus?

macOS verwendet `launchd` für Dienste und Benutzeragenten. Ein LaunchAgent gehört zur Benutzersitzung; ein Systemdaemon ist ein anderer, weitreichenderer Einsatzfall. Für persönliche Aufgaben mit einem Benutzeragenten beginnen. [Apple Developer – Launch Daemons and Agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html).

## Vorgehen

1. Skript manuell mit Testdaten ausführen; Exit-Code und Ergebnis prüfen.
2. Absolute Pfade für Skript, Eingaben, Ausgabe und Programm festlegen. Ein Hintergrundprozess übernimmt nicht automatisch deinen interaktiven Shell-Pfad.
3. In einer eigenen Property-List unter `~/Library/LaunchAgents/` Label, `ProgramArguments`, Startbedingung und Logpfade definieren. Bestehende Datei nicht überschreiben.
4. XML-Syntax mit `plutil -lint PFAD_ZUR_DATEI.plist` prüfen. Das bestätigt noch keine funktionierende Jobdefinition.
5. Die lokale `man launchd.plist` und `man launchctl` passend zur macOS-Version konsultieren; Job bewusst registrieren und einen Testlauf beobachten.
6. Vor dauerhafter Aktivierung Abbruch, doppelte Läufe und Rücknahme testen.

## Anforderungen an dein Skript

Diese Entwurfscheckliste ergänzt die Apple-Grundlagen:

- Ohne Rückfragen arbeiten oder mit klarer Fehlermeldung abbrechen.
- Keine Kennwörter in die Jobdefinition oder Logs schreiben.
- Gleichzeitige Läufe vermeiden; Teilausgaben nicht als fertigen Bericht ausgeben.
- Start-/Endzeit und aussagekräftigen Fehlerstatus protokollieren.
- Mit ausgeschaltetem Mac oder abgemeldetem Benutzer rechnen; keine minutengenaue Nachholung voraussetzen.

**Prüfung:** Ergebnisdatei und Log müssen zum erwarteten Lauf gehören. „Job registriert“ allein ist kein Erfolgsbeweis.

## Rücknahme

Nur den eigenen Job über die zur installierten Version passende `launchctl`-Verwaltung entladen; danach dessen eigene Datei nach Sicherung entfernen. Nicht systemweite Dienste bearbeiten. Auf Linux sind systemd-Timer ein eigener Mechanismus, kein direkt kopierbarer LaunchAgent.

Weiter: [[IT 06 - Robuste Skripte und Fehlerbehandlung]] · [[IT 10 - Prozesse Logs und Fehlersuche]].
