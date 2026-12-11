---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Robuste Skripte und Fehlerbehandlung

## Use Case

Ein Skript soll Fehler sichtbar melden und keine halbfertige Ausgabe als Erfolg behandeln. Entwickle es zuerst mit Testdaten.

## Fehlerrückgaben bewusst behandeln

```bash
if cp -i ./quelle.txt ./kopie.txt; then
    printf 'Kopiervorgang beendet\n'
else
    status=$?
    printf 'Kopieren fehlgeschlagen: %s\n' "$status" >&2
    exit "$status"
fi
```

Status direkt sichern; ein späterer Befehl ersetzt `$?`. Ob eine Kopie fachlich vollständig ist, zusätzlich am Ergebnis prüfen.

`set -euo pipefail` ist kein vollständiges Sicherheitsnetz: `-u` meldet ungesetzte Variablen, `pipefail` verändert Pipeline-Rückgaben, `-e` hat Ausnahmen etwa in Bedingungen. Erwartete Fehler deshalb ausdrücklich behandeln. [GNU Bash – Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html), [Debian Bash-Builtins](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html).

## Text zeilenweise lesen

```bash
while IFS= read -r zeile || [ -n "$zeile" ]; do
    printf '%s\n' "$zeile"
done < ./eingabe.txt
```

`-r` erhält Backslashes, leeres `IFS` vermeidet das Abschneiden von Rand-Leerzeichen. Der Zusatz verarbeitet eine letzte Zeile ohne Zeilenumbruch. [ShellCheck SC2162](https://www.shellcheck.net/wiki/SC2162).

## Drei hilfreiche Prüfungen

1. `bash -n ./skript.sh`: Syntax prüfen.
2. Falls installiert: `shellcheck ./skript.sh`: typische Fehler und Portabilitätsprobleme finden.
3. In einem leeren Übungsordner normale Eingaben, fehlende Dateien und Leerzeichen testen. Echte Fehlerausgänge mitprüfen.

Variablendeklaration und fehleranfällige Befehlszuweisung getrennt schreiben, etwa `local ergebnis` und danach `ergebnis=$(befehl)`. Andernfalls kann ein Deklarationsbefehl den Fehlerstatus verdecken. [ShellCheck SC2155](https://www.shellcheck.net/wiki/SC2155).

## Vor produktiver Nutzung

- Zielpfade und Voraussetzungen vor der ersten Änderung prüfen.
- Bestehende Dateien nicht unbemerkt überschreiben; bei wichtigen Ausgaben erst separate neue Datei erzeugen und prüfen.
- Einen Dry-Run nur anbieten, wenn dieser wirklich implementiert ist; nicht einfach `--dry-run` an ein fremdes Skript hängen.
- Wiederholung, Abbruch und Rücknahme planen. Logs dürfen keine Schlüssel oder Tokens enthalten.

Diese Entwurfsregeln sind eine praktische Checkliste dieser Sammlung. Ein Linter oder Exit-Code garantiert keinen verlustfreien Ablauf.

Verwandt: [[IT 05 - Bash-Skripte schreiben]] · [[IT 10 - Prozesse Logs und Fehlersuche]] · [[IT 13 - Backup und Wiederherstellung]].
