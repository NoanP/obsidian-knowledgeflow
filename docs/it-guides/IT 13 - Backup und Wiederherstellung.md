---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Backup und Wiederherstellung

## Use Case

Vor einer Konfigurationsänderung eine prüfbare Kopie erzeugen und die Wiederherstellung üben. Eine Synchronisation allein ist kein unabhängiger Rückweg: Löschungen und Fehler können mit synchronisiert werden.

## Einfacher Übungsablauf mit rsync

`./testdaten/` enthält nur Übungsdateien. Ein **neues leeres Ziel** ausserhalb des Quellordners wählen:

```bash
mkdir ./sicherung-neu
rsync -avn ./testdaten/ ./sicherung-neu/
rsync -av ./testdaten/ ./sicherung-neu/
```

`-n` ist die Vorschau, `-a` Archivmodus, `-v` ausführliche Ausgabe. Der abschliessende Slash an der Quelle bedeutet „Inhalt dieses Ordners“. Keine `--delete`-Option verwenden. Bei einem bereits gefüllten Ziel kann auch dieser Ablauf vorhandene Dateien aktualisieren. [Offizielle rsync-Manpage](https://rsync.samba.org/ftp/rsync/rsync.1).

## Wiederherstellung testen

```bash
mkdir ./wiederhergestellt-neu
rsync -av ./sicherung-neu/ ./wiederhergestellt-neu/
diff -r ./testdaten ./wiederhergestellt-neu
```

`diff` ohne Unterschiede endet mit Status 0. Zusätzlich wichtige Dateien mit der vorgesehenen Anwendung öffnen. Der Übungstest belegt Text-/Dateiinhalte im gewählten Umfang, keine vollständige Systemwiederherstellung.

## Praktischer Sicherungsplan

Festhalten: Welche Daten, wohin, wie oft, wie lange aufbewahren, wer kann lesen, wann wurde zuletzt erfolgreich wiederhergestellt? Für wichtige Daten getrennte Versionen und ein vom Arbeitsgerät unabhängiges Ziel vorsehen.

Bei Datenbanken und laufenden Anwendungen zuerst deren konsistenten Export-/Backupweg nutzen. Kopieren geöffneter Dateien kann einen unbrauchbaren Zwischenstand erfassen. Auch Zugriffsschlüssel in Backups schützen.

`rsync -a` garantiert auf macOS allein keine vollständige Sicherung sämtlicher ACLs, erweiterten Attribute, Systemzustände oder Cloud-Platzhalter. Die installierte Version mit `rsync --version` prüfen. Für einen vollständigen Mac ein dafür geeignetes Systembackup verwenden; diese Übung ist eine Dateikopie.

## Erfolgskriterium

Mindestens eine Datei aus einer Sicherung in einen **anderen** Ordner zurückholen und erfolgreich verwenden. Erst dann den Rückweg als geprüft betrachten. Die Testordner bei Bedarf später gezielt im Finder entfernen, keine pauschalen Aufräumbefehle.

Verwandt: [[IT 07 - Git im Alltag]] · [[IT 04 - SSH-Dateitransfer und Tunnel]].
