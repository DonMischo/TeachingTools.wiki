Challenge ist eine Leistungsüberprüfung als Minispiel.

## Prinzip

- Schüler:innen ordnen Fakten (Karten) per Klick oder Ziehen den passenden Challenges zu, auch als Kombo aus mehreren Fakten.
- Ablenker und falsch gelegte Fakten schwächen den Treffer.
- Drei Fehlversuche schicken zurück zur Karte zum Nachlesen.
- Ein Satzformat (`challenge.json`, als .zip mit `assets/`) gilt für alle Spielarten.
- Es gibt vier Stufen mit eigenen Texten und Fragen.
- Die Stufe passt sich per Fuzzy-Logik an.
- Startstufe je Schüler, DDA-Kalibrierung je Klasse als Vorschlag zum Bestätigen.

## Sitzung und Wertung

- Prüfung und Wertung laufen auf dem Server (jede Antwort zählt, Wiederholungen heben die Güte).
- Auswertung je Person mit CSV.
- Hauspunkte als Klassenmittel.
- Je Klasse bzw. Kurs/WPF/A-B-Gruppe gibt es eine eigene Sitzung mit eigenem Code:
  - Nur diese Klasse kommt herein.
  - Gäste zählen für sie.
  - Punkte gibt es nur für sie.

## Spielarten

Zehn Spielarten laufen auf denselben Daten, von der Lehrkraft freigegeben und von den Schülern gewählt.

### Normal

- Die Grundspielart (Karten den Challenges zuordnen).

### Kartenspiel

- Erst ein Deck aus Fakten bauen.
- Deckbuilder mit Boostern, Energie und Absichten.
- Das Kartenspiel behält die Hand (Abwerfen, Mischen).
- Lebensbalken-Effekte gelten auch hier (siehe Bosskampf in 3D).
- Nach unvollständigen Antworten heilt sich der Gegner mit einem kleinen, nach falschen mit einem großen Heiltrank.

### Bosskampf

- Mit Skins:
  - Drache
  - Rap-Battle
  - Prinzessin gegen Monster
  - Einhorn gegen Bestie
- Kampfmenü und Levelaufstieg.
- Im Drachenkampf gibt es ein Verlies aus den Markov-Regeln des Regel-Labors mit Truhen und Mini-Monstern im Klicker-Kampf.
- Kämpfe beginnen im Pokémon-Stil.
- Mini-Monster schlagen zurück.
- Ein Lebensbalken zeigt die Leben des Helden.
- Die Tasche hält zwei Heiltränke je Etappe (je ein Leben zurück).
- Nach unvollständigen Antworten heilt sich der Gegner mit einem kleinen, nach falschen mit einem großen Heiltrank.
- Die Spielart lässt sich über »Wechseln« wechseln.

### Jump'n'Run

- Schlüssel sammeln, Türen öffnen.
- Erst die Schlüsselzone, dann führt jede Tür (am Tor mit E) in den nächsten Abschnitt, der hinter dieser Tür weitergeht.
- Geheime Kristalle (nur per Doppelsprung oder über Geheimleisten hoch über beweglichen Plattformen).
- Fallenlassen durch Plattformen, Sprung in der Luft und Rennen für Weitsprünge.
- Die Welten wachsen nach oben und unten.
- Bei jedem Besuch gibt es eine neue Karte:
  - sechs Stile
  - Abgründe
  - bewegliche Plattformen
  - Gegner
- Mit Edelsteinen und Bestenliste je Sitzung (zählt nicht zur Wertung).

### Turmverteidigung

- Tower Defense mit Wellen, Gold und Türmen.
- Die Turmverteidigung kennt Zeitschleife und Schwächung.

### Detektiv

- Tatort durchsuchen, Beweise anheften.
- Film-noir-Ermittlung mit Fallakte.
- Dunkler Tatort mit Taschenlampe (Spuren erst untersuchen, manche Stellen leer).
- Ermittlungswand mit roten Fäden.

### Alchemie

- Trankladen mit Kundschaft.
- Die Alchemie nutzt die WebGL-Flüssigkeit der Häuseranzeige.

### Brückenbau

- Brückenbau mit Testfahrt.
- Der Brückenbau baut eine Brücke in Segmenten aus Holz, Stein, Stahl und Seilen.
- Fertige Brücken: Überfahrt bis ans Ufer, Konfetti.
- Die Testfahrt prüft alle belegten Segmente vom Ufer an und bricht am ersten falschen.

### Gerichtssaal

- Falsche Behauptungen (`claims`) mit Beweisen widerlegen.
- Gezeichneter Saal mit Richter, Zeugenstand, Geschworenen, Verteidigung und Anklage.
- Kreuzverhör.

### Glücksrad

- Die Rätselwand verdeckt den Etappentitel.
- Jede richtige Antwort deckt Buchstaben auf.
- Falsche Antworten bringen Teile an den Galgen.

## Bosskampf in 3D

- Der Bosskampf läuft (mit WebGL) als 3D-Arena.
- Der eigene Avatar kämpft gegen einen animierten 3D-Boss (Quaternius »Ultimate Monsters«, CC0).
- Treffer lösen das Element des Helden aus:
  - nach der Avatar-Klasse: Krieger Klingen, Magier Arkan, Priester Licht, Rapper und Rocker Schall
  - sonst nach dem Skin
- Fehlversuche lösen den Gegenzug des Bosses aus, mit dem Element seines Zugs.
  - Es gibt achtzehn Elemente von Eis bis Arkan.
  - Dazu kommen Wasser mit Welle, Wasserblase und Geysir.
  - Dazu kommen Sterne mit Nachthimmel, Galaxie, Sternschnuppen und Supernova.
  - Dazu kommt Heilung, die auf den Zaubernden selbst wirkt.
- Lebensbalken (auch im Kartenspiel):
  - weiches Absinken
  - nachlaufender Geisterbalken
  - Trefferblitz
  - rotes Pulsieren bei wenig Leben

## Grafik und Karten

- Pixelgrafik mit Themes (Wald, Ninja, Verlies, Antike, Weltraum) aus freien Kachelsätzen.
- Alle Draufsicht-Karten wachsen aus den Markov-Regeln:
  - Verlies
  - Haus
  - Hecken- und Waldlabyrinth
- Alle Draufsicht-Karten haben eine Minikarte.
- Beim Sammeln hebt Enter/E ein Objekt direkt daneben auf.
- Hinweise lassen sich wegwerfen und aus dem Papierkorb zurückholen.

## Ablauf und Regeln

- Die Spielarten folgen ihren Genre-Vorbildern (siehe Spielarten).
- Je Etappe gibt es höchstens 12 Faktenkarten (nötige plus Ablenker).
- Etappen sind wahlweise gemischt.
- Der Sieg kommt erst nach allen Etappen.
- Vor jedem Kampf wählt man Deck bzw. Ausrüstung.
- Jede geschaffte Etappe und der Sieg feiern kurz mit Konfetti.
- Fragen sind in allen Spielarten deutlich hervorgehoben und zeigen mit 🃏-Symbolen, wie viele Fakten die Antwort braucht.
- Die Spielart lässt sich jederzeit wechseln (im Bosskampf über »Wechseln«), die aktuelle Etappe beginnt dann von vorn.

## Im TaskCrawler

- Als Boss-Folie (`"type": "boss"`) im TaskCrawler.
- Deren Sieg gibt den Codeschnipsel für die nächste Tür frei.
- Der Krabbler gegen Durchklicken gilt auch für Challenge (Normal), siehe Seite TaskCrawler.
