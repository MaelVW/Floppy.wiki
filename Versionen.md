# Versionen

Die vollständigen Release-Texte stehen bei den [Releases](https://github.com/MaelVW/Floppy/releases) und im Ordner
[`docs/releases`](https://github.com/MaelVW/Floppy/tree/main/docs/releases).

Versionsschema: `MAJOR.MINOR.PATCH`; Versionen **mit Bindestrich** (`-beta.N`) sind Vorabversionen. Ab **3.0.0**
gibt es keine Betas mehr – neue Releases sind reguläre Versionen.

## 3.3.0 – Erweiterungen für Elios (2026-12-16)

- **Erweiterungen (Modding):** Über [Elios](https://github.com/MaelVW/Floppy/blob/main/docs/modding.md) installierte
  Erweiterungen bekommen einen eigenen Reiter in der Werkzeugleiste. Eine Erweiterung liefert nie Code, nur eine
  kleine Beschreibung ihres Reiters (Text, Notizfeld, Haken, Speichern-Knopf); eine kaputte wird übersprungen und im
  Log vermerkt, nie ein Absturz. Erweiterungen liegen unter `%LOCALAPPDATA%\FloppyHub\mods`.
- Entwickler-Anleitung mit Beispiel: `docs/modding.md` im Repository.

## 3.2.0 – Steam-Bibliothek auf Knopfdruck (2026-09-21)

- **Steam durchsuchen:** In der Bibliothek füllt ein Klick die Liste mit den installierten Steam-Spielen – auch von
  weiteren Laufwerken, ohne Konto und ohne Internet. Neues ist vorausgewählt, Bestehendes bleibt unangetastet, vorher
  gibt es eine Sicherung `library.csv.bak` – siehe [Bibliothek und Bespielen](Bibliothek-und-Bespielen).
- Neue Einstellung `[library] steam_path` ([Konfiguration](Konfiguration)); `library.csv` wird jetzt sicher geschrieben
  (erst nebenan, dann getauscht).
- Haken in Listen sind im hellen Modus sichtbar; die Bibliothek bleibt auch mit vielen Einträgen flott.

## 3.1.0 – Chat persönlicher, Sofort beenden (2026-09-21)

- **Chat anpassen:** Anzeigename, Namensfarbe, Benachrichtigung (Ton + blinkende Taskleiste), Hervorhebung von
  Erwähnungen und Schriftgröße – siehe [Chat](Chat).
- **Sofort beenden:** frei wählbare Tastenkombination, die die App ohne Rückfrage schließt (nie Alt+F4) – siehe
  [Die App im Überblick](Die-App-im-Ueberblick).
- Beim „Als Kontakt speichern“ ist der Anzeigename der Person schon vorausgefüllt.
- Neue Protokollfelder für Name und Farbe (ältere Versionen ignorieren sie): [Chat-Protokoll](Entwickler-Chat-Protokoll).

## 3.0.0 – der erste richtige Release (2026-09-21)

- Behebt Issue [#5](https://github.com/MaelVW/Floppy/issues/5): Sperren im Offenen Chat lassen sich jederzeit aufheben
  (Gesperrte bleiben still verbunden und erfahren Aufhebung/Ablauf).
- Neue `README.md`, dieses Wiki, Aufräumen im Repository.
- Enthält alles aus den Betas (siehe unten). Ab jetzt wird `main` der Stand des letzten Releases.

## Die Betas 2.0.0-beta.x

| Version | Datum | Inhalt |
|---|---|---|
| **beta.6** | 2026-09-21 | **Automatisches Update**: „Jetzt aktualisieren“ lädt das Setup vom offiziellen Release, prüft SHA-256, installiert im Hintergrund, startet neu. Update-Prüfung auch bei länger laufender App (alle 45 Minuten) |
| **beta.5** | 2026-09-21 | **Admin und Moderation** im Offenen Chat: „(Admin)“-Kennzeichnung, signierte Sperren mit Grund und Dauer, Moderationsliste |
| **beta.4** | 2026-09-18 | **Zusätzliche Laufwerke** (bis zu zwei neben `A:`), **Schachfiguren als Pixel-Art** |
| **beta.3** | 2026-09-18 | **Schach im Chat**; mehr Bausteine im Level-Editor (farbige Disketten, begrenzte Reichweite) |
| **beta.2** | 2026-09-18 | **Offener Chat** statt Debug-Chat, Update-Hinweis beim Start, WLAN-Empfehlung beim Wechsel ins lokale Netz |
| **beta.1** | 2026-09-17 | die **App**: Diskette, Vertrauensliste, Bespielen, Bibliothek mit Covern, Laufwerke, Chat, Minispiel mit Editor und Rangliste, Hell/Dunkel, Deutsch/Englisch |

## Version 1

Die **Konsolen-Variante** (PowerShell) – bleibt als Variante im Setup erhalten, siehe
[Konsolen-Variante](Konsolen-Variante).

## Hinweis zu den Release-Einträgen

- **v1.0.0** ist Version 1 (die Konsolen-Variante).
- Der Eintrag **„v2.0.0“** ist ein Versehen: Er enthält das Setup der ersten Beta (`FloppyHubSetup-2.0.0-beta.1.exe`).
  Eine Version 2.0.0 als Endversion gab es nie – auf die Betas folgte direkt 3.0.0. Die Bereinigung ist als
  [Issue #8](https://github.com/MaelVW/Floppy/issues/8) vermerkt.
- **Latest** ist immer die aktuelle Version.

Wie es weitergeht: [Roadmap](Roadmap).
