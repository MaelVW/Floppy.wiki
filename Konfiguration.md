# Konfiguration

Es gibt **zwei** Einstellungsdateien:

| Datei | Ort | Wer liest sie | Inhalt |
|---|---|---|---|
| `FloppyLauncher.ini` | Programmordner (Standard `%LOCALAPPDATA%\Programs\FloppyHub`) | Motor **und** Konsolen-Variante | Laufwerke, Sicherheit, Log, Hub-Auslöser |
| `app.ini` | `%LOCALAPPDATA%\FloppyHub` | nur die App | Design, Sprache, Cover, Steam-Ordner, Spielername, Chat-Server, Update |

Beide sind **optional** – fehlen sie, gelten Standardwerte. Format: `schluessel = wert`; Text nach `;` oder `#` ist
Kommentar; Listen mit Komma oder Semikolon trennen.

`app.ini` schreibt die App selbst (über *Optionen*), du musst sie nicht anfassen. `FloppyLauncher.ini` wird vom Motor
beim Start gelesen – nach Änderungen den Launcher **neu starten**. Bei der Konsolen-Variante haben
Kommandozeilen-Parameter von `FloppyLauncher.ps1` Vorrang.

---

## FloppyLauncher.ini

### `[drive]`

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `letter` | `A:` | Laufwerk der Diskette |
| `extra_letters` | *(leer)* | bis zu 2 zusätzliche Wechseldatenträger (nur App-Motor), z. B. `E:, F:` – siehe [Laufwerke](Laufwerke) |
| `poll_seconds` | `3` | wie oft aufs Laufwerk geschaut wird (1–3600) |

### `[reference]`

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `file_names` | `game.txt, floppy.txt, launch.txt` | Dateinamen der Referenzdatei im Wurzelverzeichnis |
| `executable_extensions` | `.exe, .bat, .cmd` | erlaubte Endungen für `run=`/`pcrun=` und die automatische Suche |

### `[security]`

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `blocked_roots` | `%SystemRoot%` | Ordner, aus denen `pcrun=` **nie** starten darf (auch nicht mit Vertrauen). `%Variablen%` werden ersetzt |
| `allowed_roots` | *(leer)* | wenn gesetzt: `pcrun=` darf **nur** aus diesen Ordnern starten (Positivliste), z. B. `D:\Spiele, %ProgramFiles%\Steam` |
| `confirm_timeout` | `90` | Sekunden bis die Rückfrage (Konsole) automatisch abbricht (5–3600) |
| `non_interactive` | `false` | `true` = es wird **nie** gefragt; alles, was Rückfrage bräuchte, startet nicht |

### `[hub]`

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Diskette mit `hub=1` öffnet den Hub |
| `key_names` | `hub, hubmenu, menu, floppyhub` | Schlüssel in der Referenzdatei, die das auslösen |
| `script` | `FloppyHub.ps1` | nur Konsole: Skript, das dann gestartet wird |

### `[log]`

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `file` | `FloppyLauncher.log` | Pfad der Protokolldatei; leer = nicht in eine Datei schreiben; relativ = im Programmordner |
| `max_kb` | `512` | ab dieser Größe wird einmalig nach `<name>.log.old` rotiert; `0` = nie |
| `clear_on_hub_exit` | `true` | beim Schließen des Hubs das Log leeren (bisheriger Inhalt → `.log.old`) |

### `[ui]`

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `theme` | `green` | Farbschema des Konsolen-Bestätigungsfensters: `green`, `amber`, `ice`, `mono` |
| `easter_eggs` | `true` | versteckte Spielereien an/aus |

---

## app.ini (nur App)

| Abschnitt | Schlüssel | Standard | Bedeutung |
|---|---|---|---|
| `[ui]` | `theme` | `system` | `system` (wie Windows), `light`, `dark` |
| `[ui]` | `language` | `de` | `de` oder `en` |
| `[ui]` | `scale` | `0` | Größe der Oberfläche (0 = automatisch) |
| `[library]` | `load_covers` | `true` | Steam-Cover aus dem Internet laden |
| `[library]` | `steam_path` | *(leer)* | Ordner mit `steam.exe` für *Steam durchsuchen* (ab 3.2). Leer = Steam wird selbst gesucht (Registrierung, Standardordner). Wird beim Wählen im Fenster gespeichert; ein Ordner, der nicht mehr stimmt, wird übergangen ([Bibliothek](Bibliothek-und-Bespielen)) |
| `[app]` | `first_run_done` | `false` | ob der Willkommensdialog schon kam |
| `[app]` | `quit_hotkey` | *(leer)* | **Sofort beenden:** Tastenkombination, die die App ohne Rückfrage schließt, z. B. `Ctrl+F12` (ab 3.1). Nie Alt+F4; ungeeignete Werte werden ignoriert – am besten in den Optionen festlegen ([Die App im Überblick](Die-App-im-Ueberblick)) |
| `[game]` | `player` | *(leer)* | dein Name in der Minispiel-Bestenliste (höchstens 16 Zeichen) |
| `[chat]` | `server` | *(leer)* | anderen ntfy-Server statt `https://ntfy.sh` nutzen (nur https) |
| `[chat]` | `alias` | *(leer)* | Anzeigename im Chat, höchstens 20 Zeichen (ab 3.1, siehe [Chat](Chat)) |
| `[chat]` | `color` | `0` | Namensfarbe: `0` = automatisch, `1`–`8` |
| `[chat]` | `notify` | `off` | Ton und Taskleiste bei neuen Nachrichten, wenn der Chat nicht im Blick ist: `off`, `mentions` oder `all` |
| `[chat]` | `highlight_mentions` | `true` | Nachrichten mit deinem Namen farbig hinterlegen |
| `[chat]` | `font` | `normal` | Schrift im Chatverlauf: `small`, `normal`, `large` oder `huge` |
| `[update]` | `feed_url` | *(leer)* | Update-Quelle; leer = offizieller GitHub-Feed |
| `[update]` | `skipped_version` | *(leer)* | Version, bei der du im Update-Fenster **Später** gewählt hast – dafür kommt kein Hinweis mehr |

> Wer eine **eigene Update-Quelle** einträgt, bekommt **keine** automatische Installation, nur einen Hinweis mit
> Link – aus Sicherheitsgründen lädt die App automatisch **nur** vom offiziellen Release-Pfad dieses Repositorys.

Weitere Ordner und Dateien: [Datenschutz und Datenorte](Datenschutz-und-Datenorte).
