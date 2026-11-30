Das Lehrkraft-Werkzeugset. Standardmäßig nur für Lehrkräfte sichtbar.

## Schreibraum

- Die Klasse schreibt gemeinsam an einem Text, synchron per WebSocket
- Modi: nächste freie Zeile, Zeile hinzufügen, Wortstaffel
- Dauerhafte oder temporäre Räume mit Raum-Code

## Umfrage

- Fragetypen: Skala (auch mit Smileys), Auswahl, Mehrfachauswahl, Zahl, Freitext, Aussagen-Blöcke
- Ablauf live oder zum Selbstausfüllen
  - Mehrere Fragen pro Folie
  - Folgefragen mit Bedingung
- Diagrammart je Frage umschaltbar
- JSON-Export
- Öffentliche Ergebnisseite per QR (ohne Freitext)
- KI-Auswertung der Freitexte über eine externe KI, das Ergebnis wird wieder hochgeladen
- Umfragen für Kolleginnen und Kollegen freigeben, JSON-Vorlage und Upload
- Umfrage zurücksetzen (alle Antworten löschen, mit doppelter Rückfrage)
- Zahlenfragen zeigen ihren erlaubten Bereich und sperren das Absenden außerhalb
- Anonym-Modus (Gäste geben keinen Namen ein)
- Eigene Dauer des Gastzugangs
  - Schulvorgabe
  - 60 Minuten bis 30 Tage
  - Offen bis zum Schließen

## Exit Ticket

- Anonymes Feedback am Stundenende: Frage, optional 1 bis 5 Sterne, Ergebnisse live

## Auktion

- Die Lehrkraft bietet Items an, die Haussprecher bieten mit Hauspunkten
- Phasen: wartend, offen, abgeschlossen

## Tafelorganizer

- Beamer-Ansicht mit frei platzierbaren Widgets: Uhr, Timer mit Signalton, Stoppuhr, Arbeitsform, Notizen
- Die Anordnung wird im Browser gespeichert

## Stundenplaner

- Verlaufsplanungen mit Phasen erstellen
  - Titel, Fach, Klasse
  - Je Phase Inhalt, Methode, Material
- Materialien anhängen
  - Office-Dateien werden per LibreOffice zusätzlich als PDF abgelegt
- JSON-Import
- Planungen mit Kolleginnen und Kollegen teilen
- Je Phase bis zu 5 Methoden aus dem Methoden-Kompendium verknüpfen
  - Der Verweis öffnet die Methode
- Je Phase ein Werkzeug einbinden (`api/tool_registry.py`)
  - Spiele und Umfragen
  - Jede Simulation
  - Fragmente bis auf die einzelne Karte oder das Clipping
    - Die Pinnwand öffnet sich im Tab des Eintrags und hebt ihn hervor
  - Ein Link
- Export als Dokument (PDF, Word, LaTeX)
  - Mit Inhaltsverzeichnis, Verlaufstabelle, Phasen im Detail samt Kompendium-Methoden und nummerierten Quellen
  - Verknüpfte Caputh-, TaskCrawler- und Challenge-Inhalte erscheinen mit Aufgaben, Lösungen und ihrer Differenzierung (DDA-Stufen und Fuzzy-Regeln)
  - Läuft über pandoc und LibreOffice (`api/stundenplan_export.py`)

## Methoden-Kompendium

- Nachschlagewerk mit Methoden aus Didaktik, Pädagogik und Psychologie
  - Für Einstieg, Hauptteil und Abschluss
  - Für Einzel- und Gruppensettings mit Kindern, Jugendlichen und Erwachsenen
- Je Methode Ablauf, Varianten, Stolpersteine, Evidenzstufe, nötige Qualifikation und Quellen (DOIs geprüft)
- Dazu Grundlagenkapitel, Grafiken und ein Mythen-Check
- Persönliche Markierungen je Methode (Favorit, Einarbeiten, Brauch ich nicht) mit eigenem Filter; gespeichert im Konto
- Download als eigenständige HTML-Datei (offline lesbar, mit Suche, Filtern und Grafiken)
- Inhalte liegen als YAML in `data/methoden_kompendium/`
  - `python build.py`, `python svgs.py` und `python standalone.py` dort erzeugen JSON, Grafiken und die Offline-HTML in `frontend/public/kompendium/`

## Was kann TT

- Die ganze Feature-Liste ([`features.yml`](https://github.com/DonMischo/TeachingTools/blob/main/features.yml)) als Seite unter `/tools/ueberblick`
  - Suche über Namen und Funktionen (mehrere Wörter grenzen ein)
  - Bereiche als Chips
  - Einträge zum Auf- und Zuklappen
- »Für KI kopieren« legt die angezeigte Auswahl als Markdown mit kurzer Anleitung in die Zwischenablage, je Eintrag auch einzeln
- Download als Markdown-Datei
- Die API liest `features.yml` direkt (schreibgeschützt eingebunden, `/api/ueberblick`), Änderungen erscheinen ohne Neubau

## Curriculinator

- Schulinternes Curriculum gegen alten und neuen Lehrplan, dreispaltig je Klassenblock
  - Alte Lehrplan-Karten
  - Eigene Themen (G/R/H/LB/GE, Wochen)
  - Neue Karten
- Abgleich alt ↔ neu je Karte
  - Status: identisch, geändert mit Wort-Diff, verschoben, neu, entfällt
  - Getrennt für Real- und Hauptschulniveau
  - Konflikte am Thema
  - Offene neue Inhalte je Block
  - Wochensumme gegen verfügbare Wochen
- Themen per Ziehen zwischen Klassen verschieben, Karten zuordnen, fehlende Niveaus ergänzen
- Ein gemeinsamer Stand je Fachschaft (Änderungen per Operation, `api/curriculum_ops.py`)
- Gastbeitritt per QR
- Material an Unterrichtseinheiten und Karten
  - Simulationen
  - Werkzeuge (TaskCrawler, Caputh …)
  - Fragmente (Pinnwand, Karte, Clipping)
  - Links
  - Dieselbe Auswahl wie im Stundenplaner
  - Werkzeuge mit Klassenbindung fragen beim Öffnen nach der Klasse
  - Je Plan lässt sich eine Fragmente-Sammlung festlegen (für alle, die den Plan bearbeiten), dann stehen nur deren Karten und Clippings zur Auswahl
  - »🗂️ Sammlung anlegen« legt eine Materialsammlung für alle Lehrkräfte an
    - Tabs Unterrichtsmaterial und Leistungskontrollen
    - Klassen und Unterrichtseinheiten des Plans als Kategorien
  - »↻ Kategorien abgleichen« zieht später neue Einheiten nach
- Werkzeugleiste nur mit Filtern, alle Aktionen im ☰-Menü
- »Alte Karten entfernen« nimmt die alten Lehrpläne samt Abgleich aus einem Plan (rückgängig machbar)
- Zeile »Tests & Klassenarbeiten« je Unterrichtseinheit
  - Erst nur ein Name
  - Später mit einer Fragmente-Karte, einem Clipping oder Link verknüpfen
- Export der Endfassung (`api/curriculum_export.py`)
  - Als DOCX und PDF (A4 quer, alle Klassen oder eine)
  - Als SVG je Klasse
  - Das DOCX wird direkt geschrieben, weil pandoc keine Zellfarben kann
  - Das PDF macht LibreOffice daraus
- KI-Prompt für Lehrplanvergleich und Zuordnung
  - Erfasst eine oder beide Schularten in einem JSON, mit oder ohne alten Plan
- Vorlagen als JSON (`tt-curriculum/1`, Aufbau in `data/curriculum/SCHEMA.md`)
- Startvorlagen in `frontend/public/curriculum/`
  - Thüringer Mathe-Lehrpläne (RS 2011, GY 2018 → Erprobungsfassungen 2026, mit Abgleich)
    - Die neuen Pläne RS + GY sind zu einer dreifach differenzierten Karte je Kompetenz zusammengeführt, R/G nur mit ihrem Zusatz
  - Physik (RS + GY 2026, Kl. 7–10)
  - Medienbildung und Informatik (RS + GY 2026, Kl. 5–10)
  - Physik sowie Medienbildung und Informatik jeweils ohne alten Plan und mit leeren Unterrichtseinheiten je Lernbereich

## Main Character

- Lebenssimulation für Abschlussklassen
  - Fünf Werte (Wissen, Zielgerichtet, Style, Miteinander, Energie) Woche für Woche bis zum Abschluss 2028
  - Jeder Wert mit eigenem Wachstum und Verfall
  - Das NPC hält immer denselben Plan und bleibt stehen
- Zehn Klassen auf den fünf Figuren des Bildes (je Figur zwei, z. B. Nerd ↔ Gamer) plus NPC
- Vorführen am Beamer mit Klassenwechsel mitten im Lauf (Tasten 1–6, Leertaste, R)
- Fragebogen mit zwölf Alltagsszenen schlägt Klasse, Talente (ungleiches Wachstum je Wert) und Stärken vor
- Im Charakterbogen frei wählbar: Klasse, beliebig viele Stärken und Baustellen, eigener Wochenplan
- Baustellen schrumpfen mit Einsatz
- Zeugnis als PDF (`frontend/src/lib/mainCharacterZeugnis.ts`)
  - Was man gut kann
  - Geschaffte Baustellen
  - Zwei Tipps für mehr Fokus
- Beitritt per Code/QR auch für Gäste
- Die Klassenübersicht zeigt nur Anzahlen je Klasse und den Klassen-Schnitt ab drei Figuren
- Fragebogen, Spitzname, Stärken und Baustellen bleiben im Browser (`api/routers/main_character.py`)
- Rechnung in `frontend/src/lib/mainCharacter.ts`, Fragebogen in `frontend/src/lib/mainCharacterFragebogen.ts`

## Snap

- Blockbasiertes Programmieren (Snap!, Berkeley) direkt in der Seite, komplett lokal, ohne Internet und ohne Konto
- Programme werden in TT gespeichert
- Lehrkraft-Programme mit Klasse werden zu Vorlagen, die die Klasse als eigene Kopie speichert
- **Einrichtung:**
  - Beim ersten Start des Frontend-Containers wird Snap! v12.0.6 nach `frontend/public/snap` geladen (~90 MB, nicht im Repo)
  - Ohne Internet startet die App trotzdem, nur Snap! fehlt dann
  - Von Hand nachholen: `npm run fetch:snap` in `frontend/`

## Offline-Dateien

- Ausgewählte Werkzeuge lassen sich als einzelne HTML-Datei herunterladen und ohne Server nutzen (Build mit `npm run build:standalone`)
- Herunterladen darf nur, wer das Werkzeug auch benutzen darf
