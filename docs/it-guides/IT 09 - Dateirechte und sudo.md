---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Dateirechte und sudo

## Use Case

Verstehen, warum ein Skript nicht gestartet oder eine Datei nicht gelesen werden kann. Zuerst Eigentümer und Rechte prüfen, statt überall Schreibrechte zu vergeben.

## Rechte lesen

`ls -l ./skript.sh` zeigt unter anderem Eigentümer, Gruppe und Rechte. `r`, `w`, `x` stehen bei Dateien für Lesen, Schreiben und Ausführen. Bei Ordnern bedeutet `x` insbesondere Durchqueren; für das Erstellen/Entfernen von Einträgen sind die Ordnerrechte entscheidend.

| Befehl | Wirkung |
| --- | --- |
| `id` | Eigene Benutzer-/Gruppenzuordnung. |
| `ls -ld ./ordner` | Rechte des Ordners selbst. |
| `chmod u+x ./skript.sh` | Ausführungsrecht des Eigentümers hinzufügen. |
| `chmod 600 ./privater-schluessel` | Nur Eigentümer darf lesen/schreiben. |
| `chmod 700 ./privater-ordner` | Nur Eigentümer darf zugreifen. |
| `chmod 644 ./textdatei` | Eigentümer liest/schreibt, andere lesen. |

Ziffern: Lesen=4, Schreiben=2, Ausführen=1; etwa 6=4+2. `chmod` ändert Rechte, nicht Eigentum. Keine pauschalen rekursiven Rechteänderungen an bestehenden Datenbeständen. [OpenBSD chmod](https://man.openbsd.org/chmod).

## Anwenden und prüfen

1. Fehlermeldung, Zielpfad und Eigentümer ansehen.
2. Ist nur das Ausführungsrecht eines eigenen Skripts betroffen, gezielt `chmod u+x` verwenden.
3. Erneut `ls -l` prüfen und nur dieses Skript testen.
4. Besteht der Fehler weiter, auch Elternordner, ACLs, Datenschutzfreigaben oder einen schreibgeschützten Datenträger berücksichtigen. Die einfache Unix-Rechteanzeige erklärt nicht jedes macOS-Zugriffsproblem.

`sudo` führt einen einzelnen Befehl mit anderer, typischerweise administrativer Identität aus; es ist kein allgemeiner Fehlerbehebungsmodus. Nur den konkret benötigten Verwaltungsbefehl und sein Ziel vorher verstehen. „Permission denied“ allein begründet keinen umfassenden Root-Lauf.

## Rücknahme

Vor einer Rechteänderung den Ausgangswert notieren und gezielt wiederherstellen. Nicht fremde Sicherheitsvorgaben durch eine vermeintliche Standardzahl ersetzen. Private SSH-Schlüssel nie für andere lesbar machen.

Weiter: [[IT 03 - SSH-Schlüssel und Konfiguration]] · [[IT 05 - Bash-Skripte schreiben]].
