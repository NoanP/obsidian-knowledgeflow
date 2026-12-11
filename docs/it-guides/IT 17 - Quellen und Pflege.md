---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Quellen und Pflege

## Recherchegrundlage

Recherche und redaktioneller Stand: **11. Dezember 2026**. Diese Auswahl erklärt Werkzeuge direkt anhand ihrer Projekt- beziehungsweise Herstellerdokumentation. Suchtreffer aus Foren wurden nicht als Grundlage für sicherheitsrelevante Befehle verwendet. Keine persönlichen Serveradressen, Schlüssel oder Vault-Inhalte wurden zur Recherche hochgeladen.

| Themen | Primärquellen / offizielle Projektquellen |
| --- | --- |
| SSH | [OpenSSH-Manpage-Übersicht](https://www.openssh.org/manual.html), [ssh](https://man.openbsd.org/ssh), [ssh-keygen](https://man.openbsd.org/ssh-keygen), [ssh_config](https://man.openbsd.org/ssh_config), [ssh-add](https://man.openbsd.org/ssh-add) |
| Transfers | [scp](https://man.openbsd.org/scp), [sftp](https://man.openbsd.org/sftp) |
| Bash | [GNU Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html), [Debian Bash-Manpage](https://manpages.debian.org/trixie/bash/bash.1.en.html), [Debian Bash-Builtins](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html) |
| Skriptprüfung | [ShellCheck SC2086](https://www.shellcheck.net/wiki/SC2086), [SC2162](https://www.shellcheck.net/wiki/SC2162), [SC2155](https://www.shellcheck.net/wiki/SC2155) |
| Git | [Git-Referenz](https://git-scm.com/docs/git), [Pro Git](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository), [switch](https://git-scm.com/docs/git-switch), [restore](https://git-scm.com/docs/git-restore), [stash](https://git-scm.com/docs/git-stash), [revert](https://git-scm.com/docs/git-revert) |
| Netzwerk | [ISC BIND/dig](https://bind9.readthedocs.io/en/stable/manpages.html), [nc](https://man.openbsd.org/nc), [curl](https://curl.se/docs/manpage.html) |
| Dateien und Prozesse | OpenBSD-Manpages für [find](https://man.openbsd.org/find), [grep](https://man.openbsd.org/grep), [chmod](https://man.openbsd.org/chmod), [ps](https://man.openbsd.org/ps), [kill](https://man.openbsd.org/kill) |
| Linux-Dienste | systemd-Projekt: [systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl), [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl) |
| Container | Docker: [Compose-Referenz](https://docs.docker.com/reference/cli/docker/compose/), [Einstieg](https://docs.docker.com/compose/gettingstarted/), [FAQ](https://docs.docker.com/compose/support-and-feedback/faq/), [Logs](https://docs.docker.com/reference/cli/docker/compose/logs/) |
| Python | Python-Projekt: [venv](https://docs.python.org/3/library/venv.html), [json](https://docs.python.org/3/library/json.html) |
| Sicherung | Samba/rsync-Projekt: [rsync-Manpage](https://rsync.samba.org/ftp/rsync/rsync.1) |
| macOS-Automatisierung | [Apple Developer – Launch Daemons and Agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html) (Archivdokumentation, lokale Manpages für aktuelle Verwaltung verwenden) |
| Paketverwaltung | [Homebrew-Manpage](https://docs.brew.sh/Manpage) |

## Prüfungsumfang und Grenzen

Die Inhalte wurden redaktionell auf klare Plattformzuordnung, nachvollziehbare Platzhalter und konsistente interne Links geprüft. Vollständige Bash-Beispielskripte werden separat syntaktisch und mit eigenen kleinen Testfällen geprüft. Anmeldungen, Schlüsselgenerierung, Serverzugriffe, Installationen, Containerstarts und Hintergrundjobs sind nicht Teil dieser Dokumentationserstellung.

Einige direkte GNU-/Apple-Seiten waren beim Abruf nicht vollständig zugänglich. Für Bash wurden deshalb zusätzlich die offiziellen Distributions-Manpages und die ShellCheck-Projektdokumentation verwendet; für launchd die klar gekennzeichnete Apple-Archivquelle. Keine fehlenden Inhalte als erfolgreich gelesen behauptet.

## Spätere Pflege

Vor einer produktiven Änderung lokale Version und Hilfe prüfen, bei unbekannten Optionen den Herstellerlink konsultieren. Bei wesentlichen Änderungen `stand` und die betroffene Befehlsreferenz aktualisieren. Neue Erfahrungen in eigenen Notizen festhalten; allgemeine Anleitungen und geheime Konfiguration getrennt halten.

Zur Übersicht: [[IT 00 - IT-Wissen - Start hier]].
