# Sicherheit und Vertrauensliste

Floppy Hub startet Programme, weil eine Diskette es sagt. Damit daraus kein Einfallstor wird, gelten diese Regeln.

## Grundsätze

- **Auf der Diskette steht nur Text.** Die `game.txt` beschreibt, *was* gestartet wird – sie führt selbst nichts aus.
  Auch Minispiel-Disketten enthalten reine Textdaten (Level), **keinen Programmcode**.
- **Systemordner sind tabu.** Alles unter `C:\Windows` (System32, SysWOW64, …) wird bei `pcrun=` immer abgelehnt –
  auch wenn ein Eintrag in der Vertrauensliste steht. Weitere gesperrte Ordner: `blocked_roots`; Positivliste:
  `allowed_roots` ([Konfiguration](Konfiguration)).
- **Kein Ausbrechen aus der Diskette.** `run=` erlaubt nur Pfade *auf* der Diskette; Pfade mit `..` oder absolute
  Pfade werden abgelehnt.
- **Nur erlaubte Endungen** (`.exe`, `.bat`, `.cmd`, einstellbar). Skripte wie `.ps1` starten nicht.
- **Steam-IDs müssen aus Ziffern bestehen** und starten über `steam://rungameid/<ID>`.
- **„Steam durchsuchen“ (ab 3.2) liest nur.** Es trägt ausschließlich Steam-IDs (Ziffern) ein; Namen aus Steams Dateien
  werden von Steuer- und unsichtbaren Zeichen gesäubert und auf 120 Zeichen gekürzt. Gestartet wird weiterhin nur über
  `steam://rungameid/<ID>` ([Bibliothek](Bibliothek-und-Bespielen)).
- **Der Motor überträgt nie Pfade an die App**, nur kurze Befehle (`show`, `hub`, `confirm`, `game`). Die App wertet die
  Diskette immer selbst neu aus. Die Verbindung ist auf das eigene Windows-Konto beschränkt.

## Die Vertrauensliste (App-Variante)

Beim Einlegen gilt:

| Diskette | Verhalten |
|---|---|
| Steam-ID | startet sofort |
| `hub=1` / `minigame=` | öffnet die App |
| Programm **bekannt** (in der Vertrauensliste) | startet sofort – auch `pcrun=` |
| Programm **neu**, oder nicht über die App eingerichtet | die App fragt einmal |
| Programm **verändert** (Update, ausgetauschte Datei, andere Argumente) | die App fragt erneut und sagt warum |
| Mehrere Programme | Auswahl in der App |

**Was „bekannt“ heißt:** Ein Eintrag gilt für die Kombination aus **Pfad + Argumente + SHA-256-Prüfsumme der Datei**.
Wird am selben Ort eine andere Datei abgelegt oder ändert sich `args=`, ist das Programm wieder „neu“.

**Wie Einträge entstehen:**

- Bei der Rückfrage auf **Immer erlauben** klicken (Quelle: „bestätigt“), oder
- eine Diskette **über die App bespielen** (Quelle: „bespielt“) – die App weiß dann, dass du sie selbst eingerichtet hast.

**Einträge entfernen:** *Optionen → Vertrauensliste*. Die Datei liegt unter `%LOCALAPPDATA%\FloppyHub\trust.json`.

Ist die App nicht installiert, fragt der Motor mit einem einfachen Windows-Dialog (nur für **ein** Programm; bei mehreren
startet nichts). Mit `non_interactive = true` in der INI wird nie gefragt – alles Fragepflichtige startet dann nicht.

## Konsolen-Variante

Sie bleibt bewusst unverändert: `pcrun=` und mehrere gefundene EXE fragen **immer** im zweiten Fenster (J/N); nach
`confirm_timeout` Sekunden (Vorgabe 90) ohne Antwort wird abgebrochen. Ohne bedienbares Fenster (versteckter Autostart)
startet `pcrun=` gar nicht. Steam-IDs und `run=` starten sofort.

## Chat

- Nachrichten sind **Ende-zu-Ende verschlüsselt** (AES-256-GCM, Schlüssel aus deiner Eingabe per PBKDF2 mit 200 000
  Runden) und **signiert** (ECDSA P-256). Wer den Schlüssel nicht kennt, sieht nur Datensalat – auch der Gratis-Dienst.
- Die **ID-Nummer** ist aus dem öffentlichen Schlüssel berechnet und lässt sich nicht fälschen. Der private Schlüssel
  liegt per Windows-Datenschutz (DPAPI) verschlüsselt auf deinem PC; eine kopierte Datei ist auf einem anderen Konto
  wertlos.
- **Anzeigenamen** (ab 3.1) sind freiwillig und nur Anzeige. Fremde Namen werden streng geprüft (nur Buchstaben, Ziffern
  und wenige Satzzeichen, höchstens 20 Zeichen, keine Klammern/Emojis/unsichtbaren Zeichen, „Admin“ & Co. nur für
  Admins); die ID-Endung dahinter („Tom #1417“) ist ein Hinweis, kein Beweis. Rechte (Admin, Sperren) hängen nie am
  Namen, sondern am Fingerabdruck. Verlässlich ist ein gespeicherter Kontakt.
- Der **Offene Chat** ist absichtlich für alle lesbar (der Schlüssel ist öffentlich) – für Privates eine eigene
  Verschlüsselung nutzen. Details: [Chat](Chat), [Offener Chat, Admin und Moderation](Offener-Chat-Admin-und-Moderation),
  [Entwickler: Chat-Protokoll](Entwickler-Chat-Protokoll).

## Updates

Das automatische Update lädt **nur** vom offiziellen Release-Pfad dieses Repositorys (https, `github.com`, genau die
Version im Pfad), verlangt die Prüfsumme aus dem Release, vergleicht sie vor dem Start und begrenzt die Dateigröße.
Details: [Entwickler: Release und Update](Entwickler-Release-und-Update).

## Bekannte Grenzen

- Das Setup ist noch **nicht signiert** (Windows kann warnen). Die Signier-Technik ist eingebaut, ein Zertifikat fehlt
  noch – siehe `docs/SIGNIERUNG.md` im Repository.
- Eine Diskette darf *dein eigenes* Programm starten – wenn du es auf der Diskette oder dem PC ablegst. Was du dort
  hinlegst, verantwortest du. Die Vertrauensliste schützt davor, dass es *später unbemerkt ausgetauscht* wird.
- Sperren im Offenen Chat hängen an der ID und sind daher umgehbar ([Moderation](Offener-Chat-Admin-und-Moderation)).

Sicherheitsprobleme bitte **nicht öffentlich** melden, sondern über die Kontaktmöglichkeiten im GitHub-Profil von
[MaelVW](https://github.com/MaelVW).
