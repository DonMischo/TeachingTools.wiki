Schülerinnen und Schüler machen per Code, QR-Code oder als Gast mit.

## Playhub

- Der Playhub liegt unter `/play`.
- Schülerinnen und Schüler geben nur den Code von der Tafel ein.
- Der Playhub findet das passende Werkzeug und leitet weiter.

## QR-Code

- Jede Sitzung zeigt einen QR zum Scannen mit dem eigenen Gerät.

## Gastzugang

- Ist »Gäste erlauben« eingeschaltet, kommt man auch ohne Konto hinein.
- Der Gast-Token gilt nur für diese eine Sitzung und läuft ab.
  - Die Dauer stellt ein Admin ein.
- Der Schalter selbst läuft mit ab:
  - Nach derselben Zeit schließt der Gastzugang von sich aus.
  - Der Schalter zeigt die Restzeit und springt auf aus.
  - Eine Sitzung, die seit Tagen offen steht, lässt also niemanden mehr herein.
- »Gastzugang neu starten« beginnt ein neues Fenster.
- Gäste werden über eine eigene Gast-ID gezählt, nicht über den Namen.
- Ausnahme Challenge und TaskCrawler:
  - Wer im selben Browser mit demselben Namen wieder beitritt, bekommt seine alte Gast-ID zurück und spielt seinen Stand weiter.
  - Das gilt auch nach Ablauf des Tokens.

## Sitzungs-Geltungsbereich

- Sitzungen lassen sich für eine Klasse, eine A/B-Hälfte, einen Kurs oder eine WPF-Gruppe starten.
- Das gilt für jedes Werkzeug: Jede Klasse bekommt ihren eigenen Code.

## Sitzungsmenü

Neben »📱 Zum Mitmachen« öffnet ☰ das Dashboard und die Auswertung.

- **Dashboard** (live: wer macht mit, wie weit, was gerade) als
  - Tabelle
  - Kacheln für den Beamer
  - Matrix Personen × Aufgaben
  - Rangliste
- **Auswertung** (jederzeit, auch mitten in der Stunde)
  - Kennzahlen
  - schwerste Aufgaben
  - Tabelle je Person
  - Download als CSV, PDF oder DOCX
- Beides öffnet sich als Schublade neben dem Werkzeug, mit Vollbild für den Beamer.
- Dazu gibt es »Sitzung wechseln« und »Neue Runde«.
- TaskCrawler und Lückentext haben dieselbe Auswertung auf ihrer Host-Seite.
- Der Stand aller Werkzeuge liegt in einer gemeinsamen Tabelle (`api/routers/sitzungen.py`).
- Wie ein Werkzeug darin erscheint, beschreibt es in `lib/<werkzeug>/sitzung.ts`.

## Selbst mitspielen

- Auf der Steuerungsseite jeder Aktivität (Caputh, Bingo, TaskCrawler, Challenge, Lückentext, Kartenquiz, Zeitstrahl) öffnet »▶ Selbst mitspielen« dasselbe Spiel wie bei den Schülern.
- Ein kleiner Knopf »← Steuerung« führt zurück.
- Der Stand hängt am Konto der Lehrkraft, beim nächsten Öffnen geht es an derselben Stelle weiter.
- Für die Klasse bleibt die Lehrkraft unsichtbar:
  - nicht in Ranglisten, Lobby, Bingo-Meldungen oder Bestenlisten
  - sie zählt nie für Hauspunkte
- Nur in der eigenen Auswertung und im CSV steht sie, markiert als »Lehrkraft«.

## Erfolge

- Unter `/erfolge` stehen alle Erfolge aller Werkzeuge an einer Stelle.
  - nach Werkzeug geordnet
  - mit Fortschrittsbalken je Erfolg und einer Gesamtzahl
- Eingesammelt wird aus:
  - den Werkzeugen, die selbst Erfolge führen (Sonnensystem, Schichtenmodell, GTA–Verkehr, Periodensystem)
  - abgeleiteten Erfolgen für Werkzeuge mit Aufgabenmodus, die nur ihren Fortschritt speichern (Algorithmen-Werkstatt, Koordinaten-Lauf, Regel-Labor)
  - den Minispielen der TaskCrawler-3D-Welt (15)
  - zusammen 103
- Die Übersicht liest nur, sie schreibt nichts: Jedes Werkzeug zählt weiter für sich.
- Stände, die an Konto oder Sitzungscode hängen, werden über alle Profile dieses Geräts zusammengefasst (je Erfolg der beste Wert).
- Registry in `src/lib/erfolge/register.ts`, Hook `useErfolge`.
