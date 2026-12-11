---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Python-Umgebungen und JSON

## Use Case

Ein kleines Auswertungsskript mit projektbezogenen Bibliotheken betreiben und Konfigurationsdaten prüfen, ohne die globale Python-Umgebung umzubauen.

## Eigene Umgebung

In einem eigenen Übungsprojekt, nur wenn `.venv` dort noch nicht als fremde Umgebung verwendet wird:

```bash
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip --version
.venv/bin/python -c 'import sys; print(sys.executable)'
```

Der explizite Pfad verhindert Verwechslungen mit einer bereits aktiven anderen Umgebung. Optional `source .venv/bin/activate`; danach beendet `deactivate` die Aktivierung. Eine Venv ist nicht als portable Kopie für andere Macs gedacht. Nach Umzug besser reproduzierbar neu erstellen. [Python venv](https://docs.python.org/3/library/venv.html).

Abhängigkeiten nur bei Bedarf aus der geprüften Projektdefinition installieren, etwa `.venv/bin/python -m pip install -r requirements.txt`. Dieser Schritt lädt und installiert Fremdpakete; er ist keine reine Dateiprüfung.

## JSON prüfen und formatieren

```bash
python3 -m json.tool ./konfiguration.json
```

Ungültiges JSON erzeugt eine Fehlermeldung. Der Befehl ohne Ausgabedatei zeigt die formatierte Fassung und überschreibt die Quelle nicht. Nur überschaubare vertrauenswürdige Eingabemengen verarbeiten; ein Syntaxerfolg bestätigt kein Anwendungsschema. [Python json](https://docs.python.org/3/library/json.html).

Eigenes kleines Lese-Beispiel:

```python
import json
from pathlib import Path

pfad = Path("konfiguration.json")
daten = json.loads(pfad.read_text(encoding="utf-8"))
if not isinstance(daten, dict):
    raise SystemExit("Erwartet wird ein JSON-Objekt")
print("Schlüssel:", ", ".join(sorted(daten)))
```

## Ergebnis und Rücknahme

`sys.executable` muss zur richtigen Umgebung gehören. Neue Pakete in dieser Umgebung beeinflussen nicht automatisch andere Venvs. Das Entfernen einer eigens erstellten, nicht mehr verwendeten Venv entfernt keine Projektquellen; vorher aber lokale Sonderdaten darin ausschliessen. Keine bestehende System-Python-Installation als Bereinigung löschen.

Verwandt: [[IT 15 - Pakete und Updates verwalten]] · [[IT 05 - Bash-Skripte schreiben]].
