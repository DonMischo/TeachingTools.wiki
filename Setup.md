Installation und Start, Dienste, Workshop-Instanz und Gestaltung.

## Installation

Der ganze Stack läuft in Docker. Node-, Python- und Systempakete werden in den Containern installiert. Auf dem Host braucht es nur Docker, und das richtet das Setup-Skript bei Bedarf selbst ein.

**Windows** (Doppelklick oder im Projektordner):

```bat
install.bat
```

**Linux / macOS**:

```bash
./install.sh
```

Das Skript erledigt Folgendes:

- Installiert Docker, falls es fehlt
  - Linux: Docker Engine und Compose
  - Windows: Docker Desktop und WSL2
- Legt `.env` mit einem zufälligen `SECRET_KEY` und Datenbank-Passwort an
- Baut und startet alle Dienste
- Bei einer bestehenden Installation ersetzt es nur einen fehlenden oder Standard-Schlüssel
  - Gespeicherte Zugangsdaten werden dabei umgeschlüsselt
  - Das Datenbank-Passwort bleibt dort, wie es ist
- Der erste Build lädt Images und kann einige Minuten dauern

> Ist Docker schon installiert, reichen danach `start.bat` (Windows) bzw. `./start.sh` (Linux/macOS) zum Starten und `stop.bat` / `./stop.sh` zum Stoppen.

## Dienste und Adressen

| Dienst | Adresse |
|--------|---------|
| Frontend | http://localhost:1339 |
| API | http://localhost:8000 |
| PostgreSQL | localhost:5435 |

Beim ersten Start legt ein **Setup-Dialog** den ersten Admin und die Klassen an.

> Wer ohne `install.bat` / `./install.sh` installiert, setzt in `.env` selbst einen zufälligen `SECRET_KEY` (mindestens 32 Zeichen) und `POSTGRES_PASSWORD`, sonst sind Logins fälschbar und gespeicherte Zugangsdaten nicht geschützt.

## Workshop-Instanz

Alles für Online-Workshops liegt in [`workshop/`](https://github.com/DonMischo/TeachingTools/blob/main/workshop/README.md) (Ablauf, Checkliste, Verteilung der Zugänge).

- `workshop/workshop.bat` startet eine zweite, getrennte Instanz
  - Es ruft `workshop.ps1` ohne Änderung der Ausführungsrichtlinie auf
  - Es macht die Instanz über einen [Cloudflare-Quick-Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/) aus dem Internet erreichbar
  - Ohne Konto und ohne Portfreigabe (`winget install Cloudflare.cloudflared`)

```bat
workshop\workshop.bat start -Anzahl 30   :: Instanz auf Port 1340, Tunnel, Zugänge ws01–ws30 + moderation
workshop\workshop.bat stop               :: Tunnel zu, Instanz angehalten, Daten bleiben
workshop\workshop.bat reset              :: alles löschen
```

- Eigene Datenbank, eigener Port, eigener `SECRET_KEY`
  - Die Schulinstanz läuft unberührt weiter
- `data/` wird nur mit den versionierten Dateien nach `workshop/instanz/data` kopiert
  - Nicht versionierte Schuldaten kommen nicht mit
- Beispiele (Zeitstrahlen, Challenge, TaskCrawler) werden einmal hochgeladen
  - Dazu 360 erfundene Schülerinnen und Schüler in 5a–10c aus `data/workshop/schueler.csv`
  - Zugangskarten, Chat- und Privatnachrichten mit der aktuellen Adresse schreibt jeder Start nach `workshop/zugaenge/`
- Die Adresse ist bei jedem Start neu und landet in der Zwischenablage
  - Die Moderation öffnet TT über diese Adresse
  - Dann zeigen alle Beitritts-QRs auf den Tunnel
- Nicht für den Produktivbetrieb: Der Tunnel lebt nur, solange der Rechner läuft

## Gestaltung

- Alle Farben und Grundbausteine stehen in `frontend/src/styles/theme.css`
  - Die App und die Offline-Datei nutzen dieselbe Datei
- Statt fester Farben (`text-gray-400`) oder `[var(--…)]` gibt es Tokens, die mit dem gewählten Theme wechseln
  - `bg-page`, `bg-surface`, `bg-surface-hover`
  - `text-fg`, `text-muted`
  - `border-line`
  - `bg-accent`/`text-accent-fg`
  - `text-ok`/`text-bad`
  - `max-w-seite`
- Wiederkehrende Formen sind Bausteine
  - `.page`, `.card`
  - `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`
  - `.chip`/`.chip-on`
  - `.input`, `.label`
- Tailwind-Klassen daneben überschreiben die Bausteine (z. B. `btn-primary px-3 py-1 text-xs`)
- Simulationen mit eigener Bühne (Sonnensystem, Rock your Life, Verkehr) behalten ihre festen Farben
- Tailwind 4 braucht Chrome/Edge 111+, Firefox 128+ oder Safari 16.4+
