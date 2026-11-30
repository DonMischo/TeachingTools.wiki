TaskCrawler läuft im eigenen Tempo, die Lehrkraft sieht den Fortschritt live.

## Ansichten

Die Ansicht ist wahlweise eine der folgenden:

- Folien
- Isometrisches Gebäude
  - Abschnitt = Stockwerk
  - Aufgabe = Zimmer
  - Tür = Treppenhaus
  - Objekte wie Computer oder Kuckucksuhr dienen als Stationen
- Verlies
  - Ebenen hinab im Fackelschein
  - animierte Monster und Wächter
- Ebene mit verschlossenen Türen
- 3D-Welt
  - gemalte Landschaft im Pinselstil zum freien Durchlaufen, Kamera über der Schulter
  - Der Stil bestimmt die Welt:
    - Wald
    - Garten mit Hecken, Kieswegen und Lauben
    - Höhle mit Monstern und Boss am Tor
    - möbliertes Gebäude im gewählten Baustil
    - dazu Winterwald, Oase und Leuchtpilzwald
  - Die Karten wachsen weit und luftig aus der Regelmaschine.
  - Eine Karte zeigt den Abschnitt.
  - Ein Umschalter zeigt dieselbe Welt in 2D von oben (Kronen und Mauern um die Figur ausgeschnitten).
  - Bäume, Felsen und Büsche sind Blender-Modelle (`blender -b --factory-startup --python scripts/welten/baue.py -- frontend/public/modelle/welten`).
  - Erklärungen baut man als Info-Splitter aus Erz ab.
  - Malfilter in drei Stufen für schwächere Geräte.
  - Steuerknüppel auf Tablets.

### Kämpfe und Minispiele in der 3D-Welt

- Jede Aufgabe ist dort ein kleiner Kampf gegen ein Monster, mit diesen Mechaniken:
  - Konter im richtigen Moment
  - Ausweichen mit Reaktionszeit
  - Kombo
  - Schildblock oder Schwachstelle
  - beim Boss am Tor Runen merken oder Kräftemessen
  - beim Erz ein Takt für doppelte Hiebe
- Die Schwierigkeit ist wählbar und oben in der Seitenleiste umstellbar.
- Das Spiel kann je Aufgabe und Tür das Minispiel festlegen (`"minispiel"`, sonst reihum).
- Das Spiel kann die Kämpfe ganz abschalten (`"gebaeude": {"minispiele": false}`, auch im Editor).
- Auch Erklärungen und Beispiele können statt Erz ein Sammelspiel bekommen.
  - Das sind dieselben Geschicklichkeitsspiele ohne Gegner, z. B. Morse-Folge am Telegraphen.
- Verlorene Minispiele müssen wiederholt werden.
- Es gibt 15 Erfolge für die Minispiele, auch auf /erfolge.

## Stile

TaskCrawler gibt es in 22 Stilen:

- Klassisch
- Beton
- Glas & Neon
- Gartenpalast
- Verlies
- Burg
- Holzhütte
- Eispalast
- Wüstentempel
- Raumstation
- Lavahöhle
- Steinzeithöhle
- Antiker Tempel
- Mittelalter
- Gotik
- Viktorianisch
- Retro
- Wald
- Tropfsteinhöhle
- Winterwald
- Oase
- Leuchtpilzwald

Weitere Angaben zu den Stilen:

- Auf Wunsch kann je Abschnitt ein anderer Stil gelten (`"stile"`, z. B. eine Zeitreise durch die Epochen).
- Jeder Stil hat eigene Oberflächen (Fels, Mauerwerk, Dielen, Fischgrät, Marmor, Fachwerk, Tapete, 70er-Teppich …).
- Höhlen bestehen aus unregelmäßigen Felsbrocken mit Tropfsteinen.
- In der Lavahöhle gibt es glühende Risse in Boden und Wänden.
- Weitere Merkmale: Säulen im Tempel, Turmspitzen in der Gotik, Zinnen auf der Burg.
- Legt das Spiel Ansicht oder Stil fest, gibt es dafür keine Auswahl, sonst wählen die Schüler selbst.

## Spielfigur

- Die Spielfigur ist zum Aussuchen:
  - Klassen: Normal, Krieger, Magier, Priester, Rapper, Rocker, Metalhead
  - männlich/weiblich
  - vier Hauttöne
  - oder eines der 30 Avatar-Tiere als 3D-Figur
- Die Avatar-Tiere:
  - alle im Pokémon/Palworld-Stil mit Anime-Gesichtern und Toon-Look
  - gebaut per Skript in Blender: `blender -b --factory-startup --python scripts/avatare/baue.py -- frontend/public/modelle/avatare`
- Alle Avatare haben Skelett und Bewegungen (Idle, Gehen, Rennen, Angriff, Treffer, Jubel, Tod):
  - Die Menschen bekommen sie aus Quaternius' »Universal Animation Library« (CC0, `UAL_GLB` zeigt beim Bauen auf `UAL1_Standard.glb`).
    - Gewänder schwingen als Ganzes.
    - Der Magier zaubert mit der freien Hand.
  - Die Tiere bekommen sie aus eigenen Skelett-Bausteinen je Körperbau:
    - Vierbeiner
    - Vögel mit Flügelschlag
    - Schwimmer mit Schwanzflosse
    - Krake mit Tentakeln
    - Krabbe mit Scheren
- Die Figur läuft im Gebäude, jubelt in der Vorschau und greift im Bosskampf an.
- Beim ersten Betreten fragt der TaskCrawler danach, das Tier vom Beitritt wird übernommen.
- Die Auswahl hat eine drehende Vorschau und gilt auf dem Gerät für alle Gebäude.

## Ergebnissicherung

- Jede Folie kann einen Merksatz tragen (`"ergebnissicherung"`).
- Am Ende gibt es alle Merksätze als gestaltetes PDF nach Abschnitten (Formeln als lesbarer Text).
- Der Server liefert das PDF erst nach dem Spiel aus.
- Die Lehrkraft lädt dasselbe PDF jederzeit im Live-Dashboard (»📄 Ergebnissicherung (PDF)«) zum Drucken oder Austeilen.
- Die Textfassung (📄 Text) bleibt neben jeder 2.5D-Ansicht wählbar, auch wenn das Spiel sie festlegt.

## Stationsobjekte

- Es gibt 39 Stationsobjekte.
- Darunter sind Medien durch die Zeit:
  - Höhlenmalerei
  - Tontafel
  - Schriftrolle
  - Handschrift
  - Druckerpresse
  - Zeitung
  - Telegraf
  - Kurbeltelefon
  - Röhrenradio
  - Filmprojektor
  - Röhrenfernseher
  - Großrechner
  - Laptop
  - Smartphone
  - Tablet
  - Kopfhörer
  - Bildbearbeitung
  - KI-Rechenzentrum
- Das Objekt spricht selbst (»☎️ Das Telefon klingelt …«, »📻 Aus dem Radio tönt es …«).
- Ohne Angabe wechseln die Objekte reihum statt überall Tafel und Schreibtisch.

## Beispiel Zeitreise der Medien

- Beispiel »Zeitreise der Medien« in sechs Epochen bis zu Photoshop, Deepfakes und KI.
- Als 3D-Welt mit Epochen-Stilen und passendem Minispiel an jeder Aufgabe und jeder Info.
- Mit freiwilligen 🌍-Aufgaben am Globus ohne Codeschnipsel:
  - Orakelknochen
  - Quipu
  - Jikji
  - Maya-Codices
  - Telenovela
  - Emoji
  - M-Pesa

## Vorlage und Import

- Es gibt eine schlanke und eine interaktive Vorlage.
- Die Vorlage hat eine Nachschlageliste `_katalog` mit Ansichten, Stilen, Objekten, Werkzeugen und ihren Parametern.
- Beim Herunterladen ist der Katalog nach Fach kürzbar, damit der Prompt auch für kostenlose KI-Modelle kurz bleibt.
- Die KI soll Anleitung und Katalog nicht zurückschicken.
- Import als `.json`/`.zip`, Vorlage mit Beispiel für jeden Baustein.
- Nachträglich per Formular bearbeitbar, Bilder direkt hochladen (JSON nur im Expertenmodus).

## Aufgaben und Spielmechanik

- Aufgaben können eine Simulation als Werkzeug öffnen, festgelegt auf genau diese Aufgabe (z. B. Gleichungswaage mit einer Gleichung).
- Aufgaben vergeben Codeschnipsel, die an der Tür zusammengesetzt werden.
- Serverseitige Anpassung der Schwierigkeit (Fuzzy-DDA): Hinweise, Zeitlimits, leichtere Aufgaben je nach Verlauf.
- Aufgaben aus den Aufgaben-Generatoren, eingebettete Lückentexte und Zeitstrahlen.

## Krabbler gegen Durchklicken

Gilt für TaskCrawler, Challenge (Normal), Bingo und Lückentext.

- Nach einer falschen Antwort krabbeln Drahtgitter-Käfer über den Bildschirm, sperren Maus und Tastatur und spucken Wörter von der Seite aus (nach »Crawlers« von rybinfx).
- Die Sperre dauert 10 s und wächst mit jedem weiteren Fehler binnen einer Minute um 5 s bis höchstens 45 s.
- Ab dem dritten Fehler steht ein Mutmacher mit der Fehlerzahl in der Mitte, um den die Käfer kreisen.
- Im TaskCrawler steht darunter der Text der letzten Erklärung bzw. des letzten Beispiels zum Nachlesen (`frontend/src/lib/krabbler.ts`, Aufruf `krabbeln({ info })`).
- Erklärtexte und Aufgaben (Frage, Antworten, Beispiel, Hinweise) im TaskCrawler lassen sich mit 🔊 vorlesen (Stimme des Browsers).
