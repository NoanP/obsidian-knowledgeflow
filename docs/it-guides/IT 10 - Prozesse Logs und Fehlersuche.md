---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Prozesse, Logs und Fehlersuche

## Use Case

Ein Programm reagiert nicht oder ein Dienst startet nicht. Ziel ist eine belegbare Diagnose mit möglichst kleinen Eingriffen.

## Erst beobachten

| Befehl | Zweck |
| --- | --- |
| `ps -ax` | Prozesse auflisten. |
| `ps -p 12345 -o pid,ppid,etime,command` | Einen tatsächlich vorher ermittelten Prozess ansehen. |
| `top` | Laufende Ressourcennutzung betrachten; mit `q` verlassen. |
| `tail -n 100 ./anwendung.log` | Letzte Logzeilen. |
| `tail -f ./anwendung.log` | Neue Einträge verfolgen; `Ctrl+C` beendet nur das Verfolgen. |
| `grep -n -i 'error' ./anwendung.log` | Fehlerhinweise mit Zeilenposition finden. |

`12345` ist eine zu ersetzende Beispiel-PID. Prozessargumente und Logs können vertrauliche Informationen enthalten. [OpenBSD ps](https://man.openbsd.org/ps), [grep](https://man.openbsd.org/grep).

## Linux mit systemd – nicht macOS

```bash
systemctl status beispiel.service
journalctl -u beispiel.service --since '30 minutes ago' --no-pager
```

Den tatsächlichen Dienstnamen einsetzen. Je nach Rechten fehlen Einträge. `systemctl status` kann bei einem inaktiven/fehlerhaften Dienst einen von null verschiedenen Status liefern. Lesende Prüfung zuerst; Neustart ist eine separate Änderung mit möglicher Unterbrechung. [systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl), [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl).

## Prozess gezielt beenden

Bei einem eigenen, geprüften Prozess zuerst die normale Beenden-Funktion verwenden. Falls erforderlich `kill -TERM PID` mit der zuvor bestätigten PID. TERM erlaubt eine geordnete Reaktion; nicht sofort SIGKILL einsetzen. Ein Dienstmanager kann einen Prozess wieder starten. [OpenBSD kill](https://man.openbsd.org/kill).

## Kleines Diagnoseprotokoll

- Erwartetes und tatsächliches Verhalten.
- Zeitpunkt, letzte Änderung, Programmversion und Betriebssystem.
- Genaue Fehlermeldung und reproduzierbarer minimaler Test.
- Eine Änderung, ihr Ergebnis und eine Rücknahmemöglichkeit.

Bei macOS zusätzlich Aktivitätsanzeige und Konsole verwenden; für geplante eigene Prozesse siehe [[IT 14 - Automatisierung unter macOS]].

Verwandt: [[IT 08 - Netzwerk DNS und HTTP]] · [[IT 11 - Docker und Compose]].
