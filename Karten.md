Das Kartentool zeigt selbst gehostete Karten mit Quiz, Arbeitsblättern und Lernhelfern.

## Kartennetze und Kinderatlas

### Kartennetze

- Kartennetz Equal Earth (flächentreu, Standard), Robinson, Winkel-Tripel, Mercator oder Globus
  - Globus: Kugel zum Drehen, MapLibre-Globus
- Umschaltbar im ☰-Menü der Karte und je Kartensatz gespeichert
- Maßstab als schwarz-weiße Leiste in der Karte (auch im Arbeitsblatt)
- Quellen mit Lizenz darunter

### Kinderatlas »Robinson Crusoe«

- Eigener Eintrag im Kartennetz-Menü, Robinson-Netz
- Kräftige, freundliche Länderfarben, helles Meer
- Dazu Tiere und Pflanzen dort, wo sie zu Hause sind
  - gezeichnete Illustrationen von Openclipart, CC0, oder niedliche Avatar-Kacheln wie im Maus-Führerschein, mit Namen
  - wichtige schon auf der Weltkarte, der Rest beim Heranzoomen
- Tiere und/oder Pflanzen und der Bildstil sind im ☰-Menü wählbar, je Kartensatz gespeichert
- Bewusst wenig Einzelheiten
  - kein Relief, nur große Flüsse und Hauptstädte
  - Ozeane und Kontinente groß beschriftet

## Kartenarten und Daten

### Selbst gehostete Karten

- MapLibre, Schriften und Daten auf dem eigenen Server
- Regionen: Deutschland, Thüringen, Europa, Welt und Kontinente
- Kartenarten: politisch, topographisch, stumm, Wirtschaft und physische Geografie
  - physische Geografie: Platten, Plattengrenzen, Wüsten, Köppen-Geiger-Klimazonen

### Meeresboden

- Tiefenstufen von 0 bis über 10 000 m mit Schummerung (Natural Earth)
- 13 Tiefseegräben mit größter Tiefe
- 5 mittelozeanische Rücken
- Gräben und Rücken sind anklickbare, quizfähige Linien

### Meeresströmungen und Wind

- Meeresströmungen (warm/kalt) und Windsysteme mit ITC, Druckgürteln und Monsun als animierte Linien mit Fließrichtung
- Jede Strömung und jeder Gürtel ist anklickbar (Erklärung, Hervorhebung, quizfähig)
- Monatsregler mit ▶ spielt das Jahr ab
  - ITC und Gürtel wandern.
  - Monsun und Somalistrom kehren um.
- Partikelfluss wie bei earth.nullschool (Strömungen rot/blau) aus einem Feld, das aus den Linien berechnet wird
- Wind als leuchtende Stromfäden in der Farbe seines Gürtels auf abgedunkelter Karte
  - Passat gold
  - Westwinde violett
  - polare Ostwinde blau
- ITC als leuchtendes Band

### Deutschland-Wirtschaft

- Bundes-, Landes- und Kreisstraßen (BKG DLM1000/DLM250, Bundesstraßen quizfähig)
- Bodennutzung einfach oder genau
  - CORINE 2018 mit Laub-/Nadel-/Mischwald, Wein, Obst, dichter und lockerer Bebauung …
- Bodenschätze der BGR (BSK1000)
  - Lagerstätten der Energierohstoffe und der Steine und Erden als Flächen
  - 75 benannte Abbaustellen mit Bohrturm bzw. Schlägel und Eisen

### Geologie Deutschland

- Kartenart »Geologisch«
- Erdzeitalter Präkambrium bis Quartär mit Tiefen- und Ergussgestein gesondert
- Gesteinsarten und benannte Störungen
- EGDI 1:1 Mio. (deutscher Teil BGR) über die Macrostrat-Kacheln, CC BY 4.0 (`fetch-karten.mjs --nur geologie`)

### Europa genauer

- BIP pro Kopf (KKS, EU = 100) und Bevölkerungsdichte je NUTS-2-Region (Eurostat, © EuroGeographics)
- EU/Eurozone/EFTA/Kandidaten
- Kraftwerke ab 100 MW (OPSD)
- Fernstraßen, Eisenbahn, Häfen und Flughäfen

### USA-Wirtschaft

- Schematisch wie im Schulatlas
- Landwirtschaft und Viehhaltung je Bundesstaat (Corn Belt, Weizen, Dairy Belt, Ranching, Baumwolle, Sonderkulturen)
- Manufacturing Belt und Sun Belt
- 22 Industriestandorte

### Atlas-Signaturen

Statt Farbpunkten, auch in der Legende:

- Kraftwerke mit Blitz in der Farbe des Energieträgers
  - Kernkraft mit Strahlenzeichen
  - Wasserkraft mit Wellen
- Bergbau mit Schlägel und Eisen (Besucherbergwerk hohl)
- Flugzeug, Anker
- USA-Industrie mit Auto, Träger, Zahnrad, Bohrturm, Chip
- Industrie- und Sonderkulturflächen mit Fabrik, Traube, Apfel, Hopfen ab Zoom 7

### Stadtmodelle

- Berlin, Paris, New York als eigene Regionen
- Amtliche Bezirke/Ortsteile, kuratiert in Zentrum, Innenstadt und Stadtrand
  - Paris mit Bürostadt La Défense
  - New York mit Parks
- Bezirks- und Borough-Grenzen

### Siedlungen

- Alle Siedlungen Deutschlands (Gemeinden und Ortsteile)
- Größenklassen-Filter in der Legende
- Ortssuche

### Flaggen

- Flaggen als Ebene, quizfähig
  - Staaten (flag-icons, MIT)
  - Bundesländer (Wikimedia Commons, gemeinfrei)
- Die Bilddateien heißen nach einem Hash, damit die Quizkarte den Ländercode nicht verrät.

### Quellen

- Offene Daten mit Quellenangabe auf der Karte:
  - BKG (dl-de/by-2.0)
  - BGR (GeoNutzV)
  - Natural Earth
  - Open Power System Data
  - CORINE
  - Bird PB2002
  - Beck et al. 2023
- Übersicht unter Admin → Quellen

## Kartensätze und Arbeitsblätter

### Kartensätze

- Objekte auswählen und nummerieren (1 2 3, a b c, A B C, I II III)
- Mit Namen auf dem Server speichern und teilen
- Liegen zwei Nummern fast aufeinander (Berlin als Stadt und als Land), rücken sie auseinander

### Arbeitsblatt

- Als PDF, DOCX, ODT oder LaTeX mit der Karte auf Seite 1, leer oder mit Lösung
- Die Karte füllt den freien Platz von Seite 1 (schmale Ränder, Quellen in 6 pt).
- Seitenformat »A4 hoch« / »A4 quer« im ☰-Menü gibt der Karte das Verhältnis der Seite.
  - Das Blatt ist immer hochkant.
  - Eine Karte im Querformat wird um 90° gedreht, Titel und Aufgabe bleiben aufrecht.
- Tabellen zweispaltig
  - Jedes Thema steht in eigener Spalte, außer es passt noch zum vorigen in die Spalte.
  - Themen länger als eine Spalte laufen ohne Umbruch weiter.
- Schrift
  - Im PDF Atkinson Hyperlegible (im API-Image, `api/fonts/`, SIL OFL)
  - In DOCX/ODT Arial
- Knopf ⤢ passt die Region wieder ein

## Eigene Ebenen

- Eigene Ebenen als GeoJSON, KML, KMZ oder GPX (nur Lehrkräfte)
- JSON-Vorlage mit `aktiv` je Objekt zum Filtern, auch per KI

## Quiz, Erkunden und Üben

### Kartenquiz

- Per Code/QR: Nummern benennen oder Orte finden
- Geprüft auf dem Server, Hauspunkte je Klasse
- Einbettbar in Caputh und TaskCrawler
- Beim Benennen ein Objekt antippen (auf der Karte oder in der Liste)
  - Die Karte zoomt hin.
  - Darüber öffnet sich das Antwortfeld: Eingabe oder Wortbank mit allen Namen, auch schon benutzten.
  - »Alle kontrollieren« prüft alles Ausgefüllte auf einmal.
- Die Quizkarte behält die Färbung der Kartenart

### Erkunden per Code

- Ganzes Kartentool per Code/QR zum Erkunden (Ebenen, Kartenart, Kartennetz, Ortssuche)
- Auch für Gäste
- Ohne Kartensätze, Upload und Export

### Erfolge

Erfolge je Kartensatz:

- Anteil richtig
- ohne Fehlversuch
- bestimmte Objekte
- Serie
- auf Zeit
- benennen *und* finden
- Fehler aufgeholt
- an mehreren Tagen geübt
- alle anderen

### Lernhelfer »🎯 Üben«

- Fuzzy-Regeln aus Trefferverlauf und Pause bestimmen, was als Nächstes kommt
  - Unsicheres als Auswahl mit Ablenkern (frühere Verwechslungen, Nachbarorte, ähnliche Namen)
  - Sicheres als freie Eingabe
- Der Lernstand bleibt über Sitzungen erhalten.
- Die Lehrkraft sieht, was in der Klasse noch wackelt.
- Eingeloggte üben geteilte Kartensätze auch ohne Code (»🎯 Kartensätze üben« in der Kartenansicht).
- »Automatisch weiter« spart den Klick auf »Weiter« (richtig 1 s, falsch 2,5 s Zeit für die Lösung)
