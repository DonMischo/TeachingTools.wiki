Welche Rollen es gibt, was sie dürfen und wie Datenschutz und Sicherheit umgesetzt sind.

## Rollen

| Rolle | Rechte |
|-------|--------|
| **Admin** | Alles, auch Schülerdaten, Häuser, Freigaben, Style und das Löschen von Punkten |
| **Lehrkraft** | Punkte vergeben, Werkzeuge hosten, Inhalte erstellen. Admin-Bereiche nur, wenn freigegeben. |
| **Klassenlehrkraft** | Zusätzlich: eigene Klasse bearbeiten (Rollen, Dienste, Sitzplan, Freigaben), Zugangsdaten exportieren (mit 2FA) |
| **Schüler** | Aktivitäten und Simulationen, freigegebene Werkzeuge, eigene Inhalte im gemeinsamen Schüler-Pool |
| **Gast** | Nur die eine Sitzung, deren QR oder Code gescannt wurde, und nur für begrenzte Zeit |

## Datenschutz und Sicherheit

- **Namen:** Außerhalb der Klassenleitung, der Schülerdatenverwaltung und der eigenen Person erscheinen Schüler nur als »Vorname N.«
  - Das gilt auch auf Ranglisten und am Beamer
- **Zwei-Faktor (TOTP) für Lehrkräfte:** Pflicht beim Ansehen von Lehrkraft-Passwörtern und beim Export der Zugangsdaten einer Klasse
- **Passwörter:** Login-Prüfung per bcrypt
  - Druckbare Zugangsdaten sind mit Fernet verschlüsselt
  - Der Schlüssel kommt aus `SECRET_KEY`
- **Audit-Log** für sicherheitsrelevante Zugriffe
  - Es übersteht den Schuljahreswechsel
  - Es wird zehn Schuljahre aufbewahrt
- **Aufbewahrung:** Spielsitzungen werden zum Schuljahreswechsel (1. August) gelöscht (Art. 5 DSGVO)
  - Punkte und Materialien bleiben erhalten
- **Kein Fremdcode:** Hochgeladene Inhalte verweisen nur auf geprüfte Aufgaben-Generatoren
  - Link-Vorschauen sind gegen SSRF geschützt
- **Keine KI in der App:** KI-Funktionen erzeugen nur Prompts für externe Werkzeuge
  - Schülerdaten verlassen den Server nicht
