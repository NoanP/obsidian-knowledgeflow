---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Bash-Skripte schreiben

## Use Case

Mehrere wiederkehrende Terminalschritte nachvollziehbar zusammenfassen. Beispiel: Eine Markdown-Dateiliste eines ausgewählten Ordners ausgeben, ohne Originaldateien zu verändern.

## Beispielskript

Als `dateiliste.sh` in einem Übungsordner speichern:

```bash
#!/bin/bash
# Gibt Markdown-Dateien aus; verändert keine Inhalte.
set -u
ordner=${1:-.}
if [ ! -d "$ordner" ]; then
    printf 'Kein Ordner: %s\n' "$ordner" >&2
    exit 2
fi
find "$ordner" -type f -name '*.md' -print
```

`$1` ist das erste Argument. `${1:-.}` nimmt ersatzweise den aktuellen Ordner. `if` prüft die Voraussetzung; `exit 2` kennzeichnet ungültige Eingabe. Mit `>&2` geht die Fehlermeldung auf den Fehlerkanal. Ausführung explizit über Bash, unabhängig von deiner interaktiven Shell:

```bash
bash -n dateiliste.sh
bash dateiliste.sh ./testdaten
```

`bash -n` prüft Syntax, führt nichts aus und beweist keine fachliche Korrektheit. Alternativ nach `chmod u+x dateiliste.sh` direkt `./dateiliste.sh ./testdaten` starten. Ein aufgerufenes Bash-Skript braucht beim Start mit `bash` kein Ausführungsrecht.

## Häufige Bausteine

| Ausdruck | Bedeutung |
| --- | --- |
| `name="Wert mit Leerzeichen"` | Variable zuweisen, ohne Leerzeichen um `=`. |
| `printf '%s\n' "$name"` | Wert kontrolliert ausgeben. |
| `"$@"` | Alle übergebenen Argumente als einzelne Argumente weiterreichen. |
| `for datei in "$@"; do ...; done` | Über Argumente laufen; `...` durch echte Befehle ersetzen. |
| `if [ -f "$datei" ]; then ...; fi` | Reguläre Datei prüfen. |
| `befehl > ausgabe.txt` | Standardausgabe umleiten; vorhandene Datei überschreiben. |
| `befehl >> ausgabe.txt` | Ausgabe anhängen. |
| `befehl 2> fehler.txt` | Fehlerausgabe umleiten. |

Variablen in Argumentposition zitieren, damit Leerzeichen und Wildcards keine zusätzlichen Argumente erzeugen. Quellen: [Debian Bash-Manpage](https://manpages.debian.org/trixie/bash/bash.1.en.html), [ShellCheck SC2086](https://www.shellcheck.net/wiki/SC2086), [find](https://man.openbsd.org/find).

## Erfolgskriterium

Ein Test mit vorhandenem Ordner liefert nur Dateipfade; ein Test mit fehlendem Ordner endet mit Status 2. Dateinamen mit Leerzeichen testen. Je nach Betriebssystem stehen unterschiedliche Bash-Versionen bereit; Version mit `bash --version` prüfen.

Weiter: [[IT 06 - Robuste Skripte und Fehlerbehandlung]] · [[IT 07 - Git im Alltag]].
