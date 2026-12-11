---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Git im Alltag

## Use Case

Eigene Skripte und Konfigurationen nachvollziehbar ändern, Änderungen prüfen und bei Bedarf gezielt rückgängig machen. Git ist Versionsverwaltung; GitHub ist ein möglicher Server dafür.

## Täglicher Ablauf

In einer eigenen Arbeitskopie, nach Prüfung des richtigen Ordners:

```bash
git status --short
git switch -c dokumentation-it
git diff
git add -- dateiliste.sh
git diff --staged
git commit -m "Dateiliste dokumentieren"
```

Nur beabsichtigte Dateien vormerken, insbesondere keine privaten Schlüssel oder `.env`. `add` übernimmt den aktuellen Inhalt in den Index; spätere Änderungen sind damit nicht automatisch vorgemerkt. [Pro Git – Änderungen aufzeichnen](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository).

## Commands

| Befehl | Zweck |
| --- | --- |
| `git status` | Arbeitskopie und Index prüfen. |
| `git diff` | Nicht vorgemerkte Unterschiede. |
| `git diff --staged` | Vorgemerkte Unterschiede. |
| `git log --oneline -n 10` | Letzte Commits. |
| `git remote -v` | Entfernte Repositoryadressen prüfen. |
| `git fetch origin` | Remote-Referenzen aktualisieren; Arbeitsdateien nicht zusammenführen. |
| `git switch main` | Bestehenden Branch wechseln. |
| `git pull --ff-only` | Nur ohne Zusammenführungscommit vorwärts aktualisieren. |
| `git push -u origin dokumentation-it` | Eigenen Branch veröffentlichen, wenn dies gewünscht ist. |

Vor Upload auf vertrauliche Daten prüfen. Branchwechsel und Pull benötigen einen passenden lokalen Zustand. Quellen: [Git-Referenz](https://git-scm.com/docs/git), [git switch](https://git-scm.com/docs/git-switch).

## Rücknahme ohne pauschalen Datenverlust

- `git restore --staged -- dateiliste.sh`: Aus dem Index nehmen, Arbeitsinhalt behalten. Ohne `--staged` hat `restore` eine andere, potenziell verwerfende Wirkung. [git restore](https://git-scm.com/docs/git-restore).
- `git stash push -u -m "Zwischenstand"`: Änderungen samt unversionierten, aber nicht ignorierten Dateien zwischenlagern. Mit `git stash list` und `git stash show -p` prüfen; mit `git stash apply` wieder anwenden. Anwendung kann Konflikte erzeugen. [git stash](https://git-scm.com/docs/git-stash).
- `git revert COMMIT_SHA`: Nach Prüfung einen neuen Gegencommit für einen ausgewählten Commit erzeugen. Kein pauschales Umschreiben gemeinsamer Historie. [git revert](https://git-scm.com/docs/git-revert).

## Erfolgskriterium

Der Commit enthält genau die geprüften Dateien. Bei Konflikten Inhalt klären und bewusst auflösen; nicht blind „ours/theirs“ übernehmen.

Weiter: [[IT 05 - Bash-Skripte schreiben]] · [[IT 13 - Backup und Wiederherstellung]].
