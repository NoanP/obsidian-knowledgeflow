---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Docker und Compose

## Use Case

Eine projektbezogene Testanwendung mit ihren Diensten starten, ohne deren Laufzeiten direkt auf dem Host zu installieren. Voraussetzung ist eine funktionierende Docker-Installation sowie eine verstandene Compose-Datei aus einer vertrauenswürdigen Projektquelle.

## Begriffe

Image = Vorlage; Container = gestartete Instanz; Volume = separate persistente Datenablage. Ports verbinden Host und Container. Ein Container ist kein vollständiger Sicherheitsersatz für eine virtuelle Maschine.

## In einem freigegebenen Testprojekt

```bash
docker --version
docker info
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose logs --tail 50
```

`config --quiet` prüft die Compose-Konfiguration, startet aber keine Dienste. `up -d` kann Images herunterladen, Container erstellen und Startprozesse ausführen. Deshalb zuerst die Projektdatei, Volumes und Portfreigaben prüfen. [Docker Compose](https://docs.docker.com/reference/cli/docker/compose/), [offizieller Einstieg](https://docs.docker.com/compose/gettingstarted/).

## Commands

| Befehl | Zweck |
| --- | --- |
| `docker ps` | Laufende Container. |
| `docker ps -a` | Auch gestoppte Container. |
| `docker compose logs -f web` | Logs des tatsächlichen Diensts `web` verfolgen. |
| `docker compose exec web sh` | Shell in einem laufenden Container, falls dort vorhanden. |
| `docker compose stop` | Dienste stoppen, Container behalten. |
| `docker compose start` | Vorhandene gestoppte Dienste starten. |
| `docker compose down` | Projektcontainer und zugehörige Netzwerke abbauen. |

`down` ohne `-v` entfernt benannte Volumes nicht standardmässig, ist aber **kein Backup**: Daten nur in der Container-Schreibschicht gehen beim Entfernen des Containers verloren. Externe/gebundene Speicher separat verstehen. [Docker Compose FAQ](https://docs.docker.com/compose/support-and-feedback/faq/), [Logs](https://docs.docker.com/reference/cli/docker/compose/logs/).

## Ergebnis und Fehler

Erwartete Dienste müssen in `compose ps` laufen und der gezielt vorgesehene lokale Port antworten. Bei Fehlern Logs lesen, Portkonflikte und fehlende Variablen prüfen. Nicht als Standardlösung Volumes löschen oder pauschal `prune` ausführen.

Auf dem Mac muss Docker Desktop beziehungsweise die vorgesehene Laufzeit bereit sein. Rechte- und Lizenzvorgaben des Arbeitsplatzes beachten.

Weiter: [[IT 08 - Netzwerk DNS und HTTP]] · [[IT 10 - Prozesse Logs und Fehlersuche]] · [[IT 13 - Backup und Wiederherstellung]].
