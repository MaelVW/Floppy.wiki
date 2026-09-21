# game.txt-Referenz

Auf jeder Diskette liegt (optional) eine **Referenzdatei** im Wurzelverzeichnis. Standardnamen: `game.txt`,
`floppy.txt`, `launch.txt` (einstellbar). **Eine Angabe pro Zeile**, `#` oder `;` am Zeilenanfang ist ein Kommentar.
Das Format ist in der App- und der Konsolen-Variante **identisch** – eine Diskette funktioniert in beiden.

Fertige Vorlagen liegen im Ordner `beispiele\` der Installation. Am einfachsten schreibt man die Datei aber mit der App:
*Bespielen* → [Bibliothek und Bespielen](Bibliothek-und-Bespielen).

## Erlaubte Zeilen

| Zeile | Wirkung |
|---|---|
| `id=220` | startet `steam://rungameid/220` |
| `steam=220`, `steamid=220`, `gameid=220` | dasselbe wie `id=` |
| `220` (nur die Zahl in einer eigenen Zeile) | wird als Steam-ID gelesen |
| `run=game.exe` | führt `A:\game.exe` aus (die Datei liegt **auf der Diskette**) |
| `run=ordner\game.exe` | Unterordner auf der Diskette ist erlaubt |
| `exe=`, `program=`, `path=` | Aliase für `run=` |
| `pcrun=D:\Spiele\game.exe` | startet ein **Programm auf dem PC** (absoluter Pfad) |
| `localrun=`, `pcexe=` | Aliase für `pcrun=` |
| `hub=1` | öffnet Floppy Hub (App: das Fenster, Konsole: das Menü) |
| `hubmenu=1`, `menu=1`, `floppyhub=1` | Aliase für `hub=` |
| `minigame=levels.txt` | öffnet das [Minispiel](Minispiel-Diskettenlager) mit dieser Leveldatei (nur App) |
| `args=-fullscreen -novid` | Startargumente zusätzlich zu `run=` / `pcrun=` / `id=` |

Erlaubte Endungen für `run=`/`pcrun=` (einstellbar): `.exe`, `.bat`, `.cmd`.

### Beispiele

```text
# Steam-Spiel
id=220
```

```text
# Programm auf der Diskette
run=spiel\game.exe
args=-fullscreen
```

```text
# Programm auf dem PC (fragt beim ersten Mal nach)
pcrun=C:\Program Files\qFlipper\qFlipper.exe
```

```text
# Minispiel mit eigenen Leveln von der Diskette
minigame=levels.txt
```

## Keine Referenzdatei?

Dann sucht Floppy Hub auf der Diskette nach ausführbaren Dateien:

- genau **eine** `.exe`/`.bat`/`.cmd` → wird (nach den üblichen Regeln der Vertrauensliste) gestartet,
- **mehrere** → die App fragt, welche.

## Wird abgelehnt (mit Eintrag im Log)

| Zeile | Warum |
|---|---|
| `run=C:\Spiele\game.exe` | absoluter Pfad – dafür ist `pcrun=` da |
| `run=..\..\Windows\notepad.exe` | zeigt aus der Diskette heraus (Schutz vor Pfad-Tricks) |
| `run=start.ps1` | `.ps1` ist keine erlaubte Endung |
| `pcrun=C:\Windows\System32\cmd.exe` | liegt unter `C:\Windows` – **immer gesperrt** |
| `pcrun=game.exe` | relativ – `pcrun=` braucht einen absoluten Pfad |
| `pcrun=D:\weg.exe` | die Datei existiert nicht |
| `id=abc` | die Steam-ID muss aus Ziffern bestehen |
| `minigame=C:\x\levels.txt`, `minigame=..\x.txt`, `minigame=x.exe` | nur `.txt` **auf** der Diskette |

Zusätzlich lässt sich `pcrun=` per `FloppyLauncher.ini` einschränken (`blocked_roots`, `allowed_roots`), siehe
[Konfiguration](Konfiguration).

## Was passiert beim Einlegen?

| Diskette | App-Variante | Konsolen-Variante |
|---|---|---|
| Steam-ID | startet sofort | startet sofort |
| `hub=1` | öffnet die App | öffnet das Menü |
| `run=` / einzelne EXE, bekannt | startet sofort | startet sofort |
| `pcrun=`, bekannt | startet sofort | fragt (J/N) |
| Programm neu oder verändert | fragt einmal (*Einmal starten* / *Immer erlauben*) | fragt (J/N) |
| Mehrere EXE | Auswahl in der App | Auswahl im Fenster |

„Bekannt“ heißt: Eintrag in der Vertrauensliste – mehr dazu unter
[Sicherheit und Vertrauensliste](Sicherheit-und-Vertrauensliste).
