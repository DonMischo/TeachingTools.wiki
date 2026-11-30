Alle Simulationen sind für Schüler offen und haben einen eigenen Beitritts-Code mit QR.

## Sonnensystem

### 3D-Modell
- 3D-Modell mit echten Bahnen und Daten (JPL Horizons).
- Satelliten und Lagrangepunkte.

### Flugmodus
- Flugmodus mit Autopilot, Overdrive und 31 Forschungsaufträgen.
- Mit Sitzungscode fliegen alle im selben All.
- Jedes Schiff wird prozedural aus dem Spielernamen gebaut.
- Schiffe sind als Ziel wählbar.
- Zusammenstöße inklusive.
- **Vorbild:** [SpaceshipGenerator](https://github.com/a1studmuffin/SpaceshipGenerator) von Michael Davies (MIT).

### Satellitenmodelle
- Erkennbare Modelle von:
  - ISS
  - Tiangong
  - Hubble
  - Chandra
  - Sentinel-2
  - GPS
  - Meteosat

### Weitere Inhalte
- Kodex als PDF.
- 35 Erfolge.
- Größen- und Entfernungsvergleich.
- Kepler-Gesetze.
- Magnetfeld mit Sonnensturm.
- Eine Galerie mit rund 90 Bildern.
- Hintergrundmusik in Endlosschleife, abschaltbar.

## Stromkreise

### Bauen und Bedienung
- Schaltungen auf einem Raster bauen und zusehen, wie der Strom fließt.
- **Vorbild:** Bedienung nach dem [Circuit Simulator](https://github.com/pfalstad/circuitjs1) von Paul Falstad (GPL-2.0), alles neu geschrieben.
- Bauen:
  - setzen oder aufziehen
  - Leitungen ziehen (ein Anschluss mitten auf einer Leitung verbindet)
  - verschieben mit mitwandernden Leitungen
  - drehen
  - Rückgängig

### Bauteile
- Batterie
- Wechselspannung
- Lämpchen
- Widerstand
- Motor
- LED (fünf Farben)
- Diode
- Schalter
- Umschalter
- Sicherung
- Kondensator
- Spule
- Transformator
- Strom- und Spannungsmesser

### Berechnung
- Gerechnet wird mit dem Knotenpotenzialverfahren (MNA) Schritt für Schritt.
- Kondensator, Spule und Trafo nach der Trapezregel.
- Dioden per Newton mit Spannungsbegrenzung.
- Lämpchen, LEDs und Sicherungen brennen bei zu viel Strom durch und lassen sich austauschen.
- Der Motor läuft mit Gegenspannung hoch.

### Darstellung und Messen
- Strompunkte in technischer Stromrichtung oder als Elektronen.
- Leitungen nach Potenzial eingefärbt.
- Zeitlupe bis ×500.
- Messgeräte zeigen bei Wechselstrom Effektivwerte.
- Oszilloskop für Spannung und Strom jedes Bauteils.

### Zwei Ansichten
- Schaltplan mit DIN-Schaltzeichen.
- Realistisch wie im Experimentierkasten (Glühwendel, Farbringe, Propeller, Multimeter).

### Beispiele, Speichern und Sitzung
- 16 Beispiele vom ersten Stromkreis bis zum Brückengleichrichter.
- Speichern und Öffnen als JSON (beim Öffnen geprüft).
- Die Lehrkraft gibt die aktuelle Schaltung samt Arbeitsauftrag an ihre Sitzung.
- Wer per Code/QR beitritt, startet mit einer eigenen Kopie.

### Wassermodell
- Dritte Ansicht **Wassermodell**.
- Fass auf dem Turm, Rohre, Ventile und Rückrohr mit Pumpe (ein Ventil, Reihe, parallel mit Knotenregel).
- Ein Regler blendet die elektrische Bedeutung darüber ein (Batterie, Widerstände, Ströme, Potenziale).
- Analogie-Karten markieren die passende Stelle im Bild.

## Druck und Strömung

### Grundlagen
- Wasser und Luft in Behältern, Rohren und Zylindern.
- Gerechnet wie ein Stromkreis (Knotenrechnung mit Gesamtdruck p + ρgh).
- Rohre nach Hagen-Poiseuille und auf Wunsch turbulent.
- Pumpen mit Kennlinie.
- Rückschlagventil.
- Offene Behälter.
- Druckkessel und Gaspolster (Boyle).
- Zylinder (Pascal).
- Wasser oder Luft.
- Der Löser kennt dafür auch einen Druckminderer.
- Jede Station mit Versuchen samt Leitfrage und einem Hinweis, wie weit die Analogie zum Stromkreis trägt.

### Stationen nach Stufen
- Kl. 7/8 Druck:
  - Tauchen
  - Wasserturm & Röhren
  - Hydraulische Presse
  - Luftdruck
- Kl. 9/10 Strömung:
  - Rohrnetz
  - Venturi
- Technik & Beruf:
  - Heizkreis
  - Hausanschluss
  - Druckluft
- Dazu ein Baukasten.
- Alle Stationen sind fertig.

### Tauchen
- Taucherin zum Ziehen.
- Schweredruck in fünf Flüssigkeiten.
- Druckpfeile.
- Schrumpfender Ballon.
- Hydrostatisches Paradoxon.

### Wasserturm & Röhren
- Spiegelausgleich live.
- Haus mit Stockwerken und Hähnen.
- Stromkreis einblendbar.

### Hydraulische Presse
- Wagenheber mit Pumphebel zum Ziehen und Ölvorrat.
- Arbeit bleibt gleich.
- Luftblase wie in der Bremse.

### Luftdruck
- Saugrohr mit Kolbenpumpe zum Selbstziehen.
- 10-m-Grenze.
- Torricelli.
- Berg-Orte.
- Saugheber, der bei zu hoher Mauer abreißt.

### Rohrnetz
- Pumpenkreislauf mit bis zu drei Zweigen und Engstelle.
- Wasser turbulent oder Öl laminar mit r⁴.
- Pumpen- und Anlagenkennlinie mit Betriebspunkt.
- Stromkreis einblendbar.

### Venturi
- In 3D mit drehbarer Kamera.
- Teilchen nach Druck gefärbt.
- Kontinuität und Bernoulli mit Steigrohren.
- Wasserstrahlpumpe.
- Kavitation.
- Zerstäuber.

### Heizkreis
- Drei Heizkörper.
- Thermostatventile mit Voreinstellung.
- Hydraulischer Abgleich per Knopf.
- Wärmeleistung je Raum.

### Hausanschluss
- Netzdruck.
- Zähler.
- Rückflussverhinderer.
- Druckminderer.
- Steigleitung mit sechs Zapfstellen.

### Druckluft
- Kompressor mit Druckschalter.
- Kessel.
- Druckregler.
- 3/2-Wegeventil.
- Drosseln.
- Zylinder mit Feder und Last.
- Schaltzeichen nach DIN ISO 1219 einblendbar.

### Baukasten
- Eigene Rohrnetze auf dem Raster bauen (derselbe Editor wie bei den Stromkreisen).
- 13 Teile von Pumpe bis Zylinder.
- Wasser, Öl oder Luft.
- Höhe zählt (1 Kästchen = 0,5 m).
- Druckfarben und Fließstriche.
- Sieben Beispiele.
- Speichern/Öffnen als JSON.
- Die Lehrkraft gibt ein Rohrnetz samt Auftrag an die Sitzung.

## Periodensystem

### Raster
- Alle 118 Elemente im Tafelwerk-Raster.
- Felder:
  - Ordnungszahl oben links
  - relative Atommasse oben rechts
  - Symbol mittig (Farbe = Aggregatzustand, * = radioaktiv)
  - Name darunter
  - Elektronegativität und Dichte unten
- Perioden links, Gruppen oben (arabisch, Hauptgruppen auch römisch).
- Fläche nach Kategorie, dazu eine Legende.
- Quadratische Felder, die sich in die verfügbare Breite einpassen (ohne Rollbalken), mit Zoom für die Projektion.
- Formeln sind korrekt gesetzt:
  - Summenformeln und Reaktionen mit tiefgestellten Indizes
  - die Elektronenkonfiguration mit Hochzahlen

### Suche und Filter
- Suche über Namen, Symbol oder Ordnungszahl.
- Filter je Kategorie.

### Steckbrief
- Foto der Stoffprobe (Wikimedia Commons, Urheber und Lizenz am Bild).
- Angaben:
  - Atommasse
  - Zustand
  - Schmelz- und Siedepunkt in °C
  - Dichte
  - Elektronegativität
  - Elektronenkonfiguration
  - Oxidationszahlen
  - Jahr der Entdeckung
- Dazu ein Kurztext zu Wesen, Vorkommen und Verwendung.
- Die acht Hauptgruppennamen (Alkalimetalle bis Edelgase) stehen im Steckbrief.
- Die Elektronenkonfiguration kommt aus den gemessenen PubChem-Daten, also samt Ausnahmen (Chrom 3d⁵ 4s¹).
- Der Kern in Klammern wird nach Madelung ergänzt.

### PSE-Rallye
- Aufgaben zum Anklicken im Raster:
  - Ordnungszahl
  - Atommasse
  - Name
  - Symbol
  - Hauptgruppe (»klick ein Halogen an«)
  - die Kreuzung aus Periode und Hauptgruppe
- Drei Schwierigkeitsbereiche.
- 3/2/1 Punkte je nach Versuch.
- Bis zu drei Sterne je Runde.
- 19 Erfolge (Stand im Browser).

### Gleichungswaage
- Die typischen Reaktionen der Schulelemente stehen unausgeglichen dabei.
- Sie öffnen mit einem Klick die **Gleichungswaage** im Chemiemodus (`?reaktion=…`).

### Atommodelle
- Die fünf Modelle des Unterrichts nacheinander:
  - Teilchenmodell (Dalton 1808)
  - Kern-Hülle-Modell (Rutherford 1911)
  - Schalenmodell (Bohr 1913)
  - Energiestufenmodell (Bohr/Sommerfeld)
  - Orbitalmodell (Schrödinger 1926)
- Bei jedem steht, was es erklärt und wo es aufhört; genau diese Lücke schließt das nächste.
- Die Bilder bewegen sich (drehende Schalen, zitternder Kern aus Protonen und Neutronen, atmende Orbitale).
- Alles in CSS, anhaltbar und still, wenn das Gerät »Bewegung reduzieren« sagt.
- Das Element kommt aus dem Raster.
- Voreingestellt ist **Bor**: drei Außenelektronen, die alle in Bindungen gehen, und darum ein Elektronensextett statt eines Oktetts.

### Bindungslabor
- Bis zu acht Atome werden zusammengesteckt.
- Die geteilten Elektronenpaare pendeln sichtbar zwischen den Außenschalen.
- Unter jedem Atom steht seine Elektronenbilanz (grün mit Haken bei erfülltem Oktett bzw. Duett, sonst rot).
- Zwölf Vorlagen von BF₃ bis CCl₄.
- Übrige Bindigkeit wird zu Doppel- und Dreifachbindungen (CO₂, N₂).
- Geht eine Kombination nicht auf, sagt das Labor warum, statt etwas Falsches zu zeichnen.

### Daten und Quelle
- **Quelle:** Kenndaten von [PubChem](https://pubchem.ncbi.nlm.nih.gov/periodic-table/) (NCBI, gemeinfrei), geholt mit `scripts/fetch-pse.mjs`.
- Bilder liegen im Repo, es geht nichts nach außen.

## Atommodelle

### Die fünf Modelle
- Wie stellt man sich ein Atom vor?
- Die fünf Modelle des Unterrichts nacheinander:
  - Teilchenmodell (Dalton 1808)
  - Kern-Hülle (Rutherford 1911)
  - Schalen (Bohr 1913)
  - Energiestufen (Bohr/Sommerfeld)
  - Orbitale (Schrödinger 1926)
- Bei jedem steht, was es erklärt und wo es aufhört; genau diese Lücke schließt das nächste.
- Dieselbe Ansicht steckt als Reiter im **Periodensystem**.
- Hier ist sie eine eigene Simulation mit vier Reitern und einem kleinen Raster nur zum Auswählen.
- Voreingestellt ist **Bor**: dreibindig, und damit ein Elektronensextett statt eines Oktetts.

### Bindungslabor
- Bis zu acht Atome werden zusammengesteckt.
- Jedes Atom hat seine Farbe, jedes seiner Elektronen trägt sie.
- Ein bindendes Paar besteht aus je einem Elektron beider Partner.
- Drei Darstellungen:
  - **bewegt**: beide Elektronen ziehen um beide Kerne (eine halbe Runde versetzt: ist das eine hier, ist das andere drüben).
  - **statisch**: das Paar liegt zwischen den Kernen wie im Heft.
  - **Übertragung**: dieselbe Verbindung als Ionenbindung.
- Bei Übertragung:
  - Der unedlere Partner gibt seine Außenelektronen ganz ab.
  - Sie sitzen danach in *seiner* Farbe auf der Schale des anderen.
  - Pfeile zeigen die Zahl der Elektronen.
  - Die Ladungen stehen am Ion.
  - Die Ionenschreibweise steht in Klammern.
- Die Bilanz bleibt dabei ehrlich:
  - Bor gibt seine drei Elektronen ab und hat danach **zwei**.
  - Das ist die Konfiguration des Heliums, ein volles Duett, kein Oktett.
  - Acht bekommt Bor nur, wenn ein fremdes Elektronenpaar dazukommt (BF₄⁻, F₃B–NH₃).
- Darunter dieselbe Verbindung als **Valenzstrichformel**, mit rotem Ausrufezeichen, wo das Oktett nicht aufgeht.
- 27 Vorlagen in drei Gruppen:
  - Bor und Nachbarn
  - Elemente
  - Moleküle von HCl bis CS₂
- Salze fehlen bewusst, die halten keine gemeinsamen Elektronenpaare.
- Alles in CSS animiert, anhaltbar und still bei »Bewegung reduzieren«.

### Lewis-Labor
- Die Elementsymbole stehen mit ihren Außenelektronen als Punkte und lassen sich frei verschieben.
- Kommen sich zwei nahe:
  - Ihre einzelnen Elektronen drehen sich zueinander.
  - Sie zittern und ziehen die Atome wie Magnete heran.
  - Je eins von beiden springt als bindendes Paar in die Mitte.
- Doppel- und Dreifachbindungen entstehen nacheinander.
- Freie Paare weichen aus.
- Ein Zähler je Atom prüft Oktett bzw. Duett.
- Die Molekülliste nennt Formel, Name und Siedepunkt.
- **Teilladungen** δ+/δ− aus der Elektronegativität (das bindende Paar rückt zum stärker ziehenden Atom).
- 23 fertige Moleküle zum Einsetzen, anorganisch und organisch, von Wasser bis Essigsäure.
- **Kräfte zwischen Molekülen:**
  - Wasserstoffbrücken, Dipol-Dipol und Van der Waals wirken als echte Kräfte und erscheinen als Linien.
  - Mit dem Regler für Wärmebewegung sieht man, dass Wasser zusammenhält, während Methan auseinanderdriftet.

### Teilchenmodell
- Zeigt 55 Stoffe bei frei wählbarer Temperatur:
  - −273 bis 4000 °C
  - Heizplatte und getöntes Gefäß
  - Phasenleiste mit Schmelz- und Siedepunkt
- Jedes Teilchen hat seine eigene Temperatur:
  - Warme schwingen heftiger.
  - Wärme wandert per Wärmeleitung von Teilchen zu Teilchen.
  - Am absoluten Nullpunkt steht alles still.
- Schmelzen und Sieden sind ein Vorgang mit Haltepunkt (die Temperatur bleibt stehen, bis die Umwandlungswärme aufgenommen ist).
- Wer ins Gefäß drückt, erhitzt oder kühlt die Teilchen dort.
- Die Flüssigkeit liegt kompakt und ungeordnet und wälzt sich nahe am Siedepunkt über dem Brenner um (Konvektion, mit »Wärme zeigen« sichtbar).
- Wahlweise:
  - als reines Kugelmodell (eine Kugelsorte je Stoff, eigene Farbe und Größe)
  - mit Atomen: im Gitter schwingend, flüssig verschiebbar, als Gas frei fliegend
- Verdunsten unter dem Siedepunkt (Dampfdruck).
- Lösen nach dem Konzentrationsgefälle am Kristall (Umrühren hilft).
- Ein Gasdruck aus der kinetischen Gastheorie.

### Diffusion & Osmose
- Farbstoff in Wasser.
- Duft in Luft.
- Membran mit steigendem Pegel.
- Konzentrationsprofil und -karte.

### Trennen
- Destillation mit geheiztem Kolben und gekühlter Vorlage:
  - Wein → Alkohol
  - Salzwasser
  - Benzin aus Erdöl
- Filtration: Der Filter hält Feststoffe zurück, Flüssiges und Gelöstes lässt er aber durch.

### Mischen
- Mischen hinter einer Trennwand:
  - Diffusion
  - Öl auf Wasser nach Dichte
  - Salz und Zucker lösen sich bis zur Sättigung

### Reaktionen
- Reaktionen im Teilchenbild:
  - Knallgas
  - Methan
  - Magnesium
  - Eisen + Schwefel
  - Salmiak-Nebel
  - Kalkbrennen
  - Haber-Bosch
  - u. a.
- Gezündet per Funke oder Hitze.
- Mit Atombilanz für die Massenerhaltung.

## Strukturformeln

### Eingabe
- IUPAC-Namen eintippen, die Strukturformel entsteht beim Tippen.
- Unterstützt werden:
  - Alkane, Alkene und Alkine (auch mehrfach: Buta-1,3-dien)
  - Ringe
  - Halogenalkane
  - Alkohole
  - Aldehyde
  - Ketone
  - Carbonsäuren
  - Ester
  - Amine
  - Reste als Vorsilben (2,3-Dimethylbutan)
  - Trivialnamen (Benzol, Essigsäure, Aceton, Glycerin)

### Vier Darstellungen
- **Kugel-Stab-Modell** in 3D zum Drehen:
  - Atome als Kugeln in CPK-Farben
  - Mehrfachbindungen als mehrere Stäbe
  - Bindungswinkel nach VSEPR gerechnet und gemessen angezeigt
  - PNG-Export
  - three.js, nur bei Bedarf geladen
- **Valenzstrichformel gerade** (Schulform):
  - Hauptkette waagerecht auf einer Linie
  - Abzweigungen senkrecht
  - alle Bindungen gerade
  - Atome auf einem Gitter, damit sich nichts überdeckt
- **Valenzstrichformel** mit den echten 120°-Winkeln.
- **Skelettformel**.

### Weitere Funktionen
- Alle H-Atome.
- Freie Elektronenpaare.
- Drehen und spiegeln.
- SVG-Export.
- Summenformel (Hill), molare Masse und Zahl der C-Atome.
- Die H-Atome werden aus der Bindigkeit gerechnet, nicht gezählt.

### Quelle
- **Vorbild:** [strukturformelzeichner.de](https://www.strukturformelzeichner.de) (nur angesehen, eigener Code).

## Baumleben

### Überblick
- Ein Baum vom Samen bis zum Humus in fünf Reitern:
  - Lebenslauf
  - Im Baum
  - Fotosynthese
  - Bäume bestimmen
  - Sei ein Baum

### Lebenslauf
- Fünf Baumarten:
  - Rotbuche
  - Stieleiche
  - Fichte
  - Waldkiefer
  - Hänge-Birke
- Standort: Freistand, Waldrand oder Unterstand, mit Boden und Niederschlag.
- Das ganze Baumleben wird vorausberechnet und mit der Zeitleiste abgespielt:
  - entweder durch alle Jahreszeiten
  - oder im Jahressprung bei fester Jahreszeit
- Darstellung:
  - natürlich (Himmel nach Sonnenstand, Bodenprofil, Schnee, Nachbarbäume)
  - oder als Schema
- Tag und Nacht auf eigener Uhr.
- Lebensphasen:
  - Keimung (epigäisch/hypogäisch)
  - Sämling
  - Jungbaum
  - Mannbarkeit mit Mastjahren
  - Altbaum
  - stehendes und liegendes Totholz
  - Humus mit neuem Keimling
- Die Bäume wachsen prozedural:
  - Laubbäume per Raumkolonisierung in einer mitwachsenden Kronenhülle (Runions, Lane & Prusinkiewicz 2007)
  - Nadelbäume als Quirle (nach Weber & Penn 1995)
  - Astdicke nach dem Pfeifenmodell
  - Knospenschicksal als Markow-Kette nach dem Licht (wie in Modellen von Renton, Guédon u. a.)
  - Blattstellung über den Goldenen Winkel
  - Selbstreinigung der unteren Äste
  - Herbstfärbung je Blatt
- Wurzeln als Pfahl-, Herz- oder Flachwurzel.
- Dazu:
  - Wasserhaushalt
  - Nährsalze
  - CO₂-Speicher
  - Bewohner je Phase
  - Jahresringe mit Dürre- und Mastjahren

### Im Baum
- Stoffströme in Xylem und Phloem.
- Mykorrhiza.
- Wasserpotential.
- Stammquerschnitt.
- Spaltöffnungs-Rechner.

### Fotosynthese
- Für die Oberstufe.
- Inhalte:
  - Blatt und Chloroplast
  - Spektren und Engelmann
  - Lichtreaktion mit Z-Schema
  - Calvin-Zyklus
  - Einflussfaktoren
  - Wasserpest-Versuch
  - Quiz

### Bäume bestimmen
- 30 Arten mit Foto des ganzen Baums von Wikimedia Commons.
  - Nachweis am Bild.
  - Nahaufnahmen zusätzlich.
  - Skript `scripts/fetch-baum-habitus.mjs`.
- Botanische Tafel im Steckbrief:
  - meist gemeinfrei: Thomé, Sturm, Köhler
  - Skript `scripts/fetch-baum-blaetter.mjs`
- Blattschema auf den Karten.
- Großansicht mit Zoom.
- Bestimmungsschlüssel.
- Quiz.

### Sei ein Baum
- Spiel nach dem Vorbild von Forest Shuffle.
- Standort wählen:
  - Buchenwald
  - Auwald
  - Hochmoor
  - Kiefernheide
  - Bergwald
- Dann eine dort typische Art (auch Waldkiefer und Schwarzerle).
- Die Aktionen folgen dem Lebensabschnitt (Sämling, Jungbaum, mannbar, Altbaum).
- Baumbild aus dem Lebenslauf-Generator mit DLA-Wurzeln und Pilzgeflecht.
- Krüppelwuchs nach Verbiss oder Wipfelbruch.
- Früher Tod für Lichtbaumarten im Schatten.
- Mindestens 1 Zucker je Runde.
- Gemeinschaften zwischen Bewohnern:
  - Marienkäfer + Blattläuse
  - Specht + Nachmieter
  - auch Konkurrenz
- Pflanzen wie Efeu, Heidelbeere, Farn.
- Larven und ihre Erwachsenen:
  - Engerling und Maikäfer
  - Raupen je Baumart und Nachtfalter
- Säugetiere rund um den Baum:
  - Reh
  - Wildschwein
  - Dachs
  - Fuchs
  - Rötelmaus
  - Siebenschläfer
- Das Totholz zerfällt in sechs Stufen mit je zwei Runden:
  - Käfer, Pilze, Amphibien und Zersetzer ziehen ein.
  - Am Ende wächst ein neuer Keimling auf dem Moderholz.
- Der Zufall setzt den Baum in:
  - einen Forst: Fällung mit der Umtriebszeit der Art (z. B. Fichte 80–100, Buche 120–140, Eiche 180–240 Jahre), danach nur noch Stubben
  - einen Naturwald: lebt bis zum Tod
- Am Ende vergleicht eine Statistik Forst und Naturwald je Art:
  - Lebensdauer
  - Biomasse geerntet/im Wald geblieben
  - Bewohner
  - Totholz-Arten und -Jahre
  - Biodiversität
  - Arten-Jahre

## Fraktales Wachstum

### Prinzip
- Diffusionsbegrenzte Aggregation.
- Teilchen irren zufällig umher und bleiben am Haufen hängen.
- Daraus wachsen Äste wie bei Korallen und Eisblumen.

### Funktionen
- 2D bis 250 000 und 3D bis 500 000 Teilchen live (three.js-Punktwolke).
- Haftwahrscheinlichkeit.
- Keim: Punkt, Linie oder Kreis.
- Äste oder Punkte.
- Neun Farbverläufe.
- PNG-Export.
- Fraktale Dimension live im log-log-Diagramm (≈ 1,7 bzw. 2,5).
- Eine Zeitlupe mit einem einzelnen Wanderer.

### Quelle
- **Vorbild:** [dlaf](https://github.com/fogleman/dlaf) von Michael Fogleman (MIT), neu geschrieben mit Gittern statt k-d-Baum.
