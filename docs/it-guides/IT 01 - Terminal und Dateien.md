---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Terminal und Dateien

## Use Case

Du möchtest dich in Projektordnern orientieren, Dateien finden und Logdateien untersuchen. Beginne in einem eigenen Übungsordner, statt produktive Dateien zu verschieben.

**System:** macOS und Linux. Terminal ist das Fenster; die Shell interpretiert Befehle. Welche Varianten installiert sind, zeigt die jeweilige lokale Hilfe, etwa `man find`. `$HOME` ist dein Benutzerordner. Pfade mit Leerzeichen in Anführungszeichen setzen.

## Anwendung

```bash
mkdir -p "$HOME/it-uebung"
cd "$HOME/it-uebung" || exit 1
pwd
printf 'Start\nFehler beim Test\n' > beispiel.log
```

Diese Schritte erstellen einen Ordner und überschreiben darin eine eventuell vorhandene `beispiel.log`. Zum Wiederholen einen neuen Übungsordner wählen.

| Befehl | Funktion |
| --- | --- |
| `pwd` | Aktuellen Ordner anzeigen. |
| `ls -lah` | Dateien einschliesslich versteckter Einträge anzeigen. |
| `cd ..` | Eine Ebene nach oben wechseln. |
| `mkdir -p notizen/test` | Ordner samt fehlenden Eltern anlegen. |
| `cp -i beispiel.log kopie.log` | Kopieren; vor Überschreiben nachfragen. |
| `mv -i kopie.log archiv.log` | Umbenennen/verschieben; vor Überschreiben nachfragen. |
| `less beispiel.log` | Seitenweise lesen; mit `q` verlassen. |
| `tail -n 30 beispiel.log` | Letzte 30 Zeilen lesen. |
| `grep -n 'Fehler' beispiel.log` | Treffer mit Zeilennummer suchen. |
| `find . -type f -name '*.md'` | Markdown-Dateien unter dem aktuellen Ordner finden. |

`*.md` beim `find`-Muster zitieren, damit die Shell es nicht vorzeitig auflöst. `grep` liefert bei keinem Treffer Status 1; das ist nicht dasselbe wie ein defekter Aufruf. Quellen: [OpenBSD find](https://man.openbsd.org/find), [OpenBSD grep](https://man.openbsd.org/grep).

## Ergebnis kontrollieren

`pwd`, `ls -l` und der Dateiinhalt müssen zum gewählten Übungsordner passen. Die Beispiele benötigen kein `sudo`. GNU- und BSD-Werkzeuge können bei zusätzlichen Optionen voneinander abweichen.

Weiter: [[IT 05 - Bash-Skripte schreiben]] · [[IT 09 - Dateirechte und sudo]] · [[IT 10 - Prozesse Logs und Fehlersuche]].
