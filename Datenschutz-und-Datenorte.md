# Datenschutz und Datenorte

Floppy Hub hat **keine Konten, keine Telemetrie und keinen eigenen Server**. Die App schickt nichts über dich an den
Entwickler.

## Wann geht etwas ins Internet?

| Funktion | Wohin | Was |
|---|---|---|
| **Update-Prüfung** | `api.github.com` (Release-Liste), bei Zustimmung `github.com` (Setup + Prüfsumme) | eine normale Anfrage; GitHub sieht deine IP-Adresse wie bei jedem Webzugriff |
| **Steam-Cover** | Steam-Server | nur das Titelbild zur Steam-ID; abschaltbar (*Optionen → Bibliothek*) |
| **Chat online** | `ntfy.sh` (oder dein eigener Server aus `[chat] server`) | verschlüsselte, signierte Nachrichten; der Dienst speichert nichts (`Cache: no`), sieht aber deine IP-Adresse |
| **Chat lokal** | nur private Adressen im eigenen Netz | kein Dienst beteiligt |

Sonst nichts – auch **Steam durchsuchen** (ab 3.2) bleibt auf deinem PC und liest nur Dateien von Steam. Ohne Internet
funktionieren Disketten, Bibliothek, Bespielen, Laufwerke, Minispiel und Chat im lokalen
Netz weiter.

## Was im Chat sichtbar ist

- Nachrichten sind **Ende-zu-Ende verschlüsselt** – nur wer die Verschlüsselung des Raums kennt, kann sie lesen.
- Der Dienst (ntfy.sh) sieht: **Themenname** (aus deiner Verschlüsselung abgeleitet, verrät sie nicht),
  **Nachrichtengröße**, **Zeitpunkt** und **IP-Adressen** der Teilnehmer.
- Die anderen im Raum sehen deine **ID** (12 Ziffern, aus deinem öffentlichen Schlüssel) und deinen Fingerabdruck – und,
  **nur wenn du sie in „Chat anpassen“ gesetzt hast** (ab 3.1), deinen **Anzeigenamen** und deine **Namensfarbe**. Beides
  ist freiwillig; nimm keinen Namen, der dich verrät, wenn du das nicht willst. Deinen echten Namen und deine E-Mail sehen
  sie nicht. Ton, Hervorhebung und Schriftgröße bleiben bei dir.
- Der **Offene Chat** ist für alle lesbar (öffentliche Verschlüsselung).

## Wo liegen deine Daten?

**Programmordner** (Standard `%LOCALAPPDATA%\Programs\FloppyHub`):

| Datei | Inhalt |
|---|---|
| `FloppyLauncher.ini` | Einstellungen von Motor und Konsole ([Konfiguration](Konfiguration)) |
| `library.csv` | Bibliothek |
| `library.csv.bak` | Sicherung der Bibliothek von vor dem letzten Eintragen mit *Steam durchsuchen* (ab 3.2) |
| `FloppyLauncher.log` (+ `.old`) | Protokoll des Motors |

Ist der Programmordner schreibgeschützt (z. B. nach `C:\Program Files` installiert), weichen Log und `library.csv`
automatisch auf `%LOCALAPPDATA%\FloppyHub` aus.

**Benutzerordner `%LOCALAPPDATA%\FloppyHub`:**

| Pfad | Inhalt |
|---|---|
| `app.ini` | Einstellungen der App (Design, Sprache, Spielername, …) |
| `trust.json` | Vertrauensliste (Pfad, Argumente, SHA-256) |
| `covers\` | zwischengespeicherte Steam-Cover |
| `chat\` | Chat-Identität (privater Schlüssel mit DPAPI verschlüsselt), `contacts.json`, `bans.txt` |
| `scores\` | lokale Minispiel-Bestenlisten |
| `levels\` | eigene Level aus dem Editor |

**Auf der Diskette:** `game.txt`, ggf. `scores.txt` und `levels.txt` (nur Text), `chat-key.txt` bei einer
Schlüssel-Diskette.

*Optionen → Floppy Launcher* zeigt alle Pfade mit Knöpfen zum direkten Öffnen.

## Alles löschen

Deinstallieren (*Einstellungen → Apps* oder `unins000.exe`). `FloppyLauncher.ini`, `library.csv` (und `library.csv.bak`) bleiben absichtlich
liegen (deine Daten) und lassen sich von Hand löschen, ebenso `%LOCALAPPDATA%\FloppyHub`.
Um nur die **Chat-Identität** loszuwerden (neue ID), den Ordner `chat\` löschen.
