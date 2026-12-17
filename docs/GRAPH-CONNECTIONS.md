# Kategorieverbindungen und freigegebene Inhaltsverbindungen (1.27)

Der Synapsenraum zeigt zwei getrennte Ebenen:

- **Gestrichelte Linien in der Kategoriefarbe:** Zugehörigkeit zum tatsächlichen übergeordneten Themenordner. Pro dargestellter Kategorie erscheint ein grösserer, beschrifteter Kategoriepunkt. Jeder sichtbar zugeordnete Eintrag erhält genau eine Mitgliedschaftslinie. Ein Kategoriepunkt ist ein Ordner, keine zusätzliche Wissensnotiz. Seine Auswahl zeigt enthaltene Einträge; sie öffnet keine erfundene Datei.
- **Durchgezogene Linien:** vorhandene Notiz-/Quellenbezüge und ausdrücklich freigegebene Inhaltsverbindungen. Gleiche Farbe, räumliche Nähe oder gemeinsamer Ordner belegen keine inhaltliche Beziehung.

Die Zähler trennen Notizen, Inhaltsverbindungen, Kategorieverbindungen und Kategorien. Unter „Netz erkunden → Ansicht & Filter“ lassen sich Kategorieverbindungen abschalten und Verbindungstypen getrennt betrachten. Filter berücksichtigen weiterhin nur vorhandene sichtbare Endpunkte. Die bestehende exklusive Farbzuordnung aller Dokumente bleibt erhalten. Kategoriepunkte sind von Dokumentpunkten durch Grösse und dauerhafte Beschriftung unterscheidbar. Das Modell bleibt räumlich drehbar, verschiebbar und zoombar; Filtern und Auswählen setzen die Kamera nicht zurück.

## Vorschläge prüfen und freigeben

1. „Netz erkunden → Verknüpfungen vorschlagen“ öffnen oder eine Notiz auswählen und den gleichnamigen Knopf verwenden.
2. Die Ausgangsnotiz wählen. Vorschläge sind für dargestellte importierte Quellen, veröffentlichte Wissensnotizen und ausdrücklich ausgewählte Themenordner möglich. Inbox-Notizen, Entwürfe, archivierte Einträge und nicht ausgewählte Ordner bleiben ausgeschlossen.
3. Gemeinsame Wörter/DE-EN-Begriffsgruppen und die exakten Textstellen beider Einträge prüfen. Der lokale Vergleich ist eine begrenzte Heuristik und keine Bestätigung semantischer Übereinstimmung. Keine Cloud, Sprachmodellabfrage oder Hintergrundfreigabe.
4. Gewünschte Kandidaten einzeln auswählen. Nichts ist vorausgewählt. „Auswahl als Vorschau prüfen“ friert die ausgewählten Textfassungen ein.
5. In der separaten Freigabevorschau die Textstellen erneut prüfen, die Bestätigung aktivieren und „Verbindungen verbindlich freigeben“ wählen. Ohne diesen Schritt entstehen keine neuen Inhaltsverbindungen.

Maximal 400 Kandidaten, insgesamt 2 Mio. vollständige Kandidatenzeichen, erste 20.000 Textzeichen je Eintrag und acht Vorschläge je Ausgangsnotiz. Ausgelassene Einträge/weitere Treffer werden benannt. Eine Vorschau läuft nach 15 Minuten ab. Gespeicherte Verknüpfungen und vorhandene Notizlinks werden nicht erneut vorgeschlagen. Für strukturierte Chat-Quellen wird die vorhandene Transkriptdarstellung mit ihrer Zweigauswahl verwendet; sie wird nicht als freie JSON-Wortsammlung verglichen.

## Speicherung und Rücknahme

Originale, importierte Quellsnapshots und ihre Wissensfreigaben werden nicht verändert. Eine bestätigte Beziehung liegt separat unter `KnowledgeFlow/Wissen/Verbindungen/<Paar-Hash>.md`. Sie gehört nur zum Graphen, nicht zum Wissensbestand, zu Suchbelegen oder KI-Quellen. Ein Klick auf „Freigeben“ erzeugt ausserdem einen versiegelten Schreibplan unter `Aenderungen` und einen Eintrag unter `Protokoll`.

Die Freigabe prüft beide Originaldateien und die aktuelle Ordnerauswahl erneut. Geänderte oder entfernte Endpunkte blockieren die Übernahme. Paaridentitäten sind unabhängig von der Richtung; wiederholte identische Übernahmen erzeugen keine Duplikate. Unvollständige Freigaben erscheinen im Änderungsprotokoll und werden erst nach einer ausdrücklich geprüften Wiederherstellung sichtbar. Eine Wiederherstellung verwendet die eingefrorenen Textfassungen und Ausgaben, ohne neue Vorschläge zu berechnen. Teilweise gespeicherte Ausgaben werden bei Konflikten nicht automatisch gelöscht.

Ein späterer Notizwechsel löst eine sichtbare Meldung über veränderte Freigaben aus. Die bestehende Beziehung bleibt zwischen weiterhin dargestellten Einträgen erhalten und wird nicht stillschweigend neu bestätigt. Wird ein Endpunkt aus dem Graphbereich entfernt, verschwindet die zugehörige Linie aus der Ansicht. Das Ändern von Dateipfaden migriert diese separaten Paaridentitäten derzeit nicht automatisch. Eine eigene Oberfläche zum Widerruf gespeicherter Paarbeziehungen ist noch nicht enthalten; die Metadateien sind separat von allen Originalen gesichert und bearbeitbar. Eine vollständige Rückkehr zum bisherigen Design ist über das Pluginbackup bzw. BRAT 1.26.0 möglich, vor neuen Freigaben. Nach neuen Freigaben müssen auch deren Verbindungs-, Änderungs- und Protokolldateien gesichert und aus dem aktiven Bestand herausgenommen werden, weil ältere Pluginversionen den neuen Journaltyp nicht kennen. Originalnotizen sind davon nicht betroffen.

Bis zu 1.000 gespeicherte Paarbeziehungen werden geladen; ungültige Metadaten und Grenzen werden sichtbar gemeldet. Die vorhandenen Grenzen für Notizen und Darstellungsfilter bleiben bestehen. Es werden weder alle Notizen zwangsläufig inhaltlich verbunden noch künstliche Brücken zwischen unabhängigen Themen erzeugt.
