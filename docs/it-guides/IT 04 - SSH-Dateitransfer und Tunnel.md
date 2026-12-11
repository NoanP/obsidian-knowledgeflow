---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# SSH-Dateitransfer und Tunnel

## Use Case

Eine freigegebene Datei übertragen oder eine nur auf dem Server erreichbare Testanwendung lokal öffnen. Voraussetzung: bestätigter Alias `lab` aus [[IT 03 - SSH-Schlüssel und Konfiguration]].

## Dateien mit scp übertragen

```bash
scp ./bericht.txt lab:/home/admin/eingang/
scp lab:/home/admin/eingang/antwort.txt ./antwort-neu.txt
```

Erster Befehl lädt hoch, zweiter herunter. Zielordner müssen existieren. Gleiche Dateinamen können überschrieben werden. Erst mit einer unkritischen Testdatei und neuem Zielnamen üben.

| Option | Funktion |
| --- | --- |
| `scp -P 2222 ...` | Anderer SSH-Port, grosses `P`. |
| `scp -r ./testordner lab:/home/admin/eingang/` | Ordner rekursiv kopieren. |
| `scp -i ~/.ssh/id_ed25519_it ...` | Identität auswählen. |

Moderne OpenSSH-Versionen nutzen bei `scp` standardmässig SFTP; ältere Installationen können abweichen. [OpenSSH scp](https://man.openbsd.org/scp).

## Interaktiv mit SFTP

Nach `sftp lab`:

| Befehl | Funktion |
| --- | --- |
| `pwd`, `ls` | Entfernten Ordner anzeigen. |
| `lpwd`, `lls` | Lokalen Ordner anzeigen. |
| `cd eingang`, `lcd ./testdaten` | Entfernten/lokalen Ordner wechseln. |
| `put bericht.txt` | Hochladen. |
| `get antwort.txt antwort-neu.txt` | Unter neuem Namen herunterladen. |
| `bye` | Sitzung beenden. |

Vor dem Transfer beide Arbeitsordner kontrollieren. [OpenSSH sftp](https://man.openbsd.org/sftp).

## Lokaler Tunnel

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:3000 lab
```

Danach lokal `http://127.0.0.1:8080` öffnen. Der zweite `127.0.0.1` bezeichnet die Serverperspektive: Dort muss die Anwendung auf Port 3000 laufen. `-N` startet keine entfernte Shell. Der lokale Listener ist an Loopback gebunden; `Ctrl+C` beendet den Tunnel. Ein erfolgreicher Listener beweist noch nicht, dass die Zielanwendung erreichbar ist. [OpenSSH Portweiterleitung](https://man.openbsd.org/ssh#L).

Weiter: [[IT 08 - Netzwerk DNS und HTTP]] · [[IT 13 - Backup und Wiederherstellung]].
