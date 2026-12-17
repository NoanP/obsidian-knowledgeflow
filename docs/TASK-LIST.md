# Kompakte Aufgabenliste (1.26)

Der Aufgabenbereich auf der Startseite öffnet eine fortlaufende Liste anstelle von Kanban-Spalten. Das Archiv verwendet dieselbe Darstellung. Eine kompakte Zeile zeigt Titel, Fälligkeit (bei Bedarf mit geplantem Zeitblock), Priorität und eine direkte Statusauswahl. Es gibt keine Ziehflächen, keinen Drag & Drop und keine Bewegung zwischen Statusspalten. Die bestehende Sortiereinstellung gilt über die gesamte Liste, ohne zusätzliche Sortierung je Status.

Ein Klick auf den Titel klappt die Details unmittelbar darunter auf. Dort stehen die bisherige Notizbearbeitung mit Speichern/Verwerfen und Konfliktprüfung, aufklappbare und abhakbare Teilaufgaben, Tags, vorhandene Wissensverknüpfungen sowie Bearbeiten, In Obsidian öffnen und Archivieren/Wiederherstellen bereit. Löschen bleibt wie bisher im Bearbeitungsdialog. Details werden erst bei Bedarf erzeugt. Offene Details bleiben bei Aktualisierungen geöffnet; ungespeicherte Notizentwürfe werden dabei erhalten und sichtbar gemacht.

Statuswechsel verwenden dieselbe Speicherfunktion wie zuvor. Erledigte Aufgaben werden gemäss der bestehenden Einstellung automatisch archiviert. Suche, gespeicherte Filter und die Einstellungen zur Sortierung gelten weiter. Wiederholtermine und Projektaufgaben bleiben im normalen Aufgabenbereich ausgeschlossen und sind in ihren bisherigen Bereichen erreichbar. Kalender, Tagesplaner, Projekte, Papierkorb und Dateiformate werden durch die neue Liste nicht verändert.

Die Oberfläche verwendet vorhandene neutrale Flächen und die konfigurierten Status-/Prioritätsfarben. Es gibt keine weitere Akzentfarbe. Schmale Ansichten ordnen dieselben Angaben in zwei Zeilen an; Datum, Priorität und Status werden nicht ausgeblendet. Die Liste hat keinen eigenen Scrollbereich und keine Seitenaufteilung: jede passende Aufgabe bleibt enthalten. Bei mehr Aufgaben als Bildschirmhöhe bleibt normales Scrollen erforderlich; die Darstellung verspricht nicht, unbegrenzt viele Aufgaben gleichzeitig lesbar anzuzeigen.

## Prüfung

Synthetische UI-Tests prüfen Sortierung und Ausschlüsse, anfangs geschlossene Details, schreibfreies Aufklappen, Statuswechsel samt automatischem Archiv, gesperrte/fehlgeschlagene Statusänderungen, Entwurfserhalt, Notiz- und Teilaufgabenbearbeitung sowie Wiederherstellen und leere Listen. Browser- und native Sichtprüfungen werden im jeweiligen Ausführungsbericht getrennt ausgewiesen.
