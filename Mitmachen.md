# Mitmachen

Floppy Hub ist ein **privates Freizeitprojekt** (MIT-Lizenz, © 2026 MaelVW) – Rückmeldungen sind willkommen.

## Fragen, Ideen und Austausch

In den [Diskussionen](https://github.com/MaelVW/Floppy/discussions): **Q&A** für Fragen, **Ideas** für Vorschläge,
**Show and tell** für eigene Disketten und Level, **Polls** für Umfragen und **Announcements** für Neuigkeiten
(zum Beispiel zum [Rebranding](Roadmap)). Zum Einstieg: „Willkommen bei Floppy Hub“ (angeheftet).

## Fehler melden und Wünsche äußern

Fehler im [Issue-Tracker](https://github.com/MaelVW/Floppy/issues). Bitte angeben:

- Version (*Hilfe → Über Floppy Hub*) und Windows-Version,
- Variante (App oder Konsole),
- was du getan hast, was passiert ist, was du erwartet hast,
- den passenden Ausschnitt aus dem **Log** ([Fehlerbehebung](Fehlerbehebung)).

**Nicht** in Issues: Chat-Verschlüsselungen, private Nachrichten, Steam-Zugangsdaten. **Sicherheitsprobleme** bitte nicht
öffentlich, sondern über die Kontaktdaten im GitHub-Profil von [MaelVW](https://github.com/MaelVW).

## Selbst Hand anlegen

1. Repository forken/klonen. `main` ist der Stand des letzten Releases und **geschützt** – er wird nur über Pull
   Requests aktualisiert. Gearbeitet wird in **Themen-Zweigen** (`Chat`, `Admin`, `Feature-Erweiterungen`,
   `Handy-Port`; siehe [Roadmap](Roadmap)).
2. Bauen und testen: [Bauen und Testen](Entwickler-Bauen-und-Testen); Aufbau: [Architektur](Entwickler-Architektur).
3. Änderungen als **Pull Request** aus einem passenden Zweig. Bitte klein und thematisch halten.

### Regeln, die dem Projekt wichtig sind

- **Regeln in `Floppy.Core`**, mit Tests. Neue Regeln sollen ohne Godot testbar sein.
- **Nichts Ausführbares auf Disketten.** Was von einer Diskette gelesen wird, ist Text mit Grenzen.
- **Sicherheit vor Bequemlichkeit:** `C:\Windows` bleibt gesperrt, Vertrauen hängt an der Prüfsumme, Updates laden nur
  vom offiziellen Pfad.
- **Der Launcher heißt „FloppyLauncher“** und ist der einzige Autostart – Name und Verhalten bleiben.
- **Die Konsolen-Variante** (`A:`-only) bleibt unverändert; die App darf mehr.
- **Texte in Deutsch und Englisch** (`lang/de.lang`, `lang/en.lang`).
- **Look:** klassische Windows-Programme um 2000–2010 (WinRAR, VLC, Audacity) – kräftige Symbole, Kanten, „alt, aber modern“.
  Grafiken entstehen aus Code (lizenzfrei).

## Ideen für später

Was geplant ist (Handy-Port, Download-Webseite, neue Features, Rebranding) steht in der [Roadmap](Roadmap). Die aktuelle
Aufgabenliste steht in den [Issues](https://github.com/MaelVW/Floppy/issues).
