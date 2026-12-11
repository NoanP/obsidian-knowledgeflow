---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Pakete und Updates verwalten

## Use Case

Ein fehlendes Werkzeug gezielt installieren oder den Stand kontrolliert aktualisieren. Nicht bei jedem Problem die gesamte Umgebung neu installieren.

## Homebrew auf dem Mac

| Befehl | Funktion |
| --- | --- |
| `brew --version` | Paketmanager-Version. |
| `brew list --versions` | Installierte Pakete samt Stand. |
| `brew info jq` | Informationen zum konkreten Paket. |
| `brew outdated` | Veraltete Pakete anzeigen. |
| `brew update` | Homebrew-Paketinformationen aktualisieren. |
| `brew upgrade jq` | Das ausgewählte Paket aktualisieren; nötige Abhängigkeiten können mitbetroffen sein. |
| `brew install jq` | Fehlendes Paket installieren. |
| `brew doctor` | Diagnosehinweise prüfen, nicht blind jede Empfehlung ausführen. |

`brew update` und `brew upgrade` sind unterschiedliche Schritte. Formulae betreffen häufig Kommandozeilenwerkzeuge, Casks häufig Anwendungen. Quelle: [Homebrew brew-Manpage](https://docs.brew.sh/Manpage).

## Praktischer Updateablauf

1. Aktuelle Version, Projektanforderung und vorhandene Konfiguration notieren.
2. Relevante Änderungen der benötigten Zielversion beim Hersteller lesen.
3. Daten und Konfiguration sichern.
4. Möglichst gezielt aktualisieren, dann genau den verwendeten Arbeitsablauf testen.
5. Bei Problemen zuerst Diagnose und Rückweg prüfen; nicht alle Pakete pauschal entfernen.

Einzelne Projekte können bestimmte Node-/pnpm-/Python-Versionen erwarten. „Neueste Version“ ist nicht automatisch die passende Projektversion. Venvs isolieren Python-Bibliotheken; sie lösen keine beliebigen Systemabhängigkeiten. Siehe [[IT 12 - Python-Umgebungen und JSON]].

## Erfolgskriterium

Nicht nur die Versionsnummer, sondern auch der eigentliche Einsatz funktioniert, beispielsweise das Projekt startet oder die benötigte Datei wird korrekt verarbeitet. Die Wahl und das Testprotokoll in der Projektnotiz festhalten.

Programme aus einem Paketmanager bleiben ausführbarer Fremdcode. Herstelleridentität und gewünschtes Paket überprüfen; Installationszeilen aus fremden Dokumenten nicht ungeprüft ausführen.

Verwandt: [[IT 13 - Backup und Wiederherstellung]] · [[IT 10 - Prozesse Logs und Fehlersuche]].
