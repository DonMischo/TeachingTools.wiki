Sport, Spiele und Schulorganisation: Wettkämpfe, Sportfest, Klassenverwaltung, Kalender, Fragmente, Slideshow und Admin.

## Wettkämpfe

- Turniere als K.-o., Jeder gegen Jeden oder Paarungsturnier
- Eigene Wertung, Punkte und Rangfolge
- Matches verwalten, Ergebnisse eintragen
- Teilnehmende aus Klassen oder Schülern, mit freien Namen oder als Lehrerteam

## Sportfest

- Disziplinen Sprint, Ausdauer, Weitsprung und Ballwurf, bewertet nach DLV-Tabellen
- Ergebnisse je Klasse eintragen
- Gesamt- und Disziplinranking
- Disziplinen werden im Admin-Setup aktiviert

## Klassenverwaltung

- **Häuser:** Name, Farbe und Logo; Klassen den Häusern zuordnen
- **Klassen:** Übersicht nach Punkten
  - Klassenlehrkräfte bearbeiten ihre eigene Klasse
  - Alle anderen sehen sie nur
- **Rollen:** Klassensprecher, Schülersprecher, Haussprecher und eigene Rollen
- **Dienste:** Tafeldienst, Pflanzendienst und weitere, dazu eigene Dienste
  - Schüler von Hand oder zufällig zuweisen
- **Checklisten (Tracker):** Abhaken je Schüler, zum Beispiel für abgegebene Hausaufgaben, für Klassen oder Gruppen
- **Kurse, Wahlpflicht, A/B-Gruppen:** klassenübergreifende Gruppen mit eigener Punktevergabe
  - A/B-Gruppen lassen sich überall wählen, wo man eine Klasse wählt
- **Sitzplan:** mehrere Räume je Klasse (Klassenraum, Kunstraum …)
  - Editor auf einer Zeichenfläche
  - Export als A4-PDF
  - Auch für Kurse
- **Werkzeug-Freigaben je Klasse:** Klassenlehrkräfte können Werkzeuge für ihre Klasse freigeben oder sperren
- **Stabile Klassen-Codes:** Aus »7a« wird ein Abschlussjahrgangs-Code (z. B. `AK2031a`)
  - So bleibt die Klasse über den Jahrgangswechsel am 1. August dieselbe

## Kalender

- Schuljahreskalender mit Einzelterminen und Zeiträumen
- Sichtbarkeit nach Zielgruppe: Kollegium, Primar, Sekundar, Schulgemeinschaft, Ferien und Persönlich (nur für die eigene Person)
- Frei benannte, farbige Tags (Dienstberatung, Wandertag …)
- Ferien nach Bundesland
- ICS-Import und -Export

## Fragmente

- Pinnwände im Stil von TaskCards: Textfragmente und Recherche-Clips mit Link-Vorschau
- Export/Import ganzer Sammlungen als ZIP
  - Inhalt: `fragmente.json` + `assets/` mit allen Dateien
  - Import auch in eine bestehende Pinnwand
  - Der Server schreibt bei jeder Änderung eine JSON je Sammlung, Karte, Clipping und Anhang nach `data/fragments_backup/`
  - Gelöschtes liegt dort als `*.geloescht.json`
- Dateien aus dem Explorer auf die Pinnwand ziehen
  - Öffnet ein neues Clipping mit den Dateien und einem Titel aus dem Dateinamen
- Ein Klick auf eine freie Stelle einer Karte klappt sie auf
- Workflows tragen Material (Sims, Werkzeuge, Fragmente, Links) und Anhänge
- Anhänge als gut sichtbare Liste (Symbol je Dateityp, Name, Endung, Herunterladen)
- Fragmente-Pinnwände laden fremde Neuzugänge alle 5 s nach
- Clippings tragen
  - Bilder, PDFs und Textdokumente (md, txt, csv, rtf, doc/docx, odt, xls/xlsx, ods, ppt/pptx, odp)
  - Ein Werkzeug mit Einstellungen wie an TaskCrawler-Aufgaben (Reiter, Station, Aufgabe …)
  - Das Werkzeug öffnet sich im Vollbild
- Workflows: Ablauf in einem Markdown-Feld
  - Das Feld formatiert beim Tippen (Überschriften, Schritte, Aufgaben-Checkboxen; Quelltext umschaltbar)
  - Dazu Bild oder D2-Diagramm wie in der Diagramm-Werkstatt
  - Ein KI-Prompt baut das Diagramm aus dem Text
  - »In der Diagramm-Werkstatt bearbeiten« öffnet es dort
- Art je Sammlung: Standard oder Materialsammlung
  - Eine Materialsammlung löscht nur ein Admin
  - Sammlungen mit Kategorien (aus dem Curriculinator) ordnen Karten und Clippings nach Klasse und Unterrichtseinheit ein
  - Filterchips zeigen nur eine Klasse oder Einheit
  - Neue Einträge übernehmen den aktiven Filter
  - Einordnen heißt: erst die Kategorie (Tab) wählen, dann Klasse und Einheit
  - Der Tab »Schnipsel« heißt in Materialsammlungen »Allgemein« und hat keine Aufteilung
- Zugriff pro Sammlung in drei Stufen: lesen, beitragen, verwalten
  - Vergeben an Lehrkräfte, Klassen oder A/B-Gruppen
- Gäste treten per QR bei
- Tabs innerhalb einer Sammlung

## Startseiten-Slideshow

- Kiosk-Ansicht für den Bildschirm im Schulflur
- Inhalte: hochgeladene Bilder, PDFs und Videos, externe Links, Termine aus dem Kalender, Wochenspruch, Hauspunkte und Uhr
- Die Uhr erscheint nach jeweils zwei anderen Folien
- Dateien lassen sich durch neue ersetzen
  - Dauer, Zielgruppe, Zeitfenster und Platz bleiben
- Zeitfenster heften einen Eintrag fest, solange das Fenster läuft
- Inhalte je nach Zielgruppe
- Warnungen bei kaputten oder überlappenden Einträgen

## Admin

| Bereich | Funktion |
|---------|----------|
| **Schülerdaten** | CSV-Import mit Vorschau und Diff · Änderungen bestätigen · Zugänge generieren · Export · Klassen rücken zum 1. August von selbst weiter (7a → 8a), auch vor dem nächsten Import |
| **Lehrerdaten** | Konten und Lehrerrollen verwalten |
| **Schülerkarten** | Felder wählen · Klassen filtern · Drucklayout · PDF-Export |
| **Werkzeug-Freigaben** | Je Werkzeug und Fähigkeit (Öffnen, Hosten, Erstellen, Hochladen) und je Zielgruppe (Lehrkraft, Schüler) erlauben oder sperren |
| **Admin-Rechte** | Einzelne Admin-Bereiche (Schülerdaten, Lehrerdaten, Generatoren, Style Pack, Kalender-Einstellungen, Slideshow) an Lehrerrollen oder einzelne Lehrkräfte vergeben |
| **Aufgaben-Generatoren** | Eigene Übungsthemen anlegen, deklarativ und ohne ausführbaren Code |
| **Slideshow** | Startseiten-Rotation pflegen |
| **Darstellung** | Farbschema · Icon-Stil (Fantasy / Cyberpunk / Emoji) · Hell/Dunkel |
| **Style Pack** | ZIP mit `logo.svg`, `icons/<name>.svg` und `colors.json` hochladen |
| **Schuleinstellungen** | Dauer des Gastzugangs · welche Schülerdaten angezeigt werden (z. B. Geschlecht für den Sitzplan) |
| **Quellen** | Fremde Daten, Bilder, Schriften und Programmbibliotheken mit Lizenz, nach Werkzeug; ⚠ bei ungeklärten Rechten |
