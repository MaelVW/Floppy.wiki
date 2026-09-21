# Installation und Update

## Voraussetzungen

- Windows 10 oder 11 (64 Bit)
- Ein Diskettenlaufwerk als `A:` (auch ein USB-Diskettenlaufwerk genügt) – **oder** bis zu zwei Wechseldatenträger als
  Ersatz, siehe [Laufwerke](Laufwerke)
- Konsolen-Variante zusätzlich: Windows PowerShell 5.1 (bei Windows dabei)
- Steam nur für Steam-Disketten

## Installieren

1. Auf der [Release-Seite](https://github.com/MaelVW/Floppy/releases/latest) die Datei `FloppyHubSetup-x.y.z.exe`
   herunterladen (daneben liegt eine `.sha256.txt` mit der Prüfsumme).
2. Ausführen. Der Assistent fragt nach:
   - der **Variante** (siehe unten),
   - dem **Zielordner** (Vorgabe: pro Benutzer, `%LOCALAPPDATA%\Programs\FloppyHub`, keine Adminrechte nötig),
   - dem **Autostart** des Floppy Launchers (unsichtbar, beim Anmelden),
   - Desktop-Verknüpfung und Beispiel-Disketten.
3. Fertig. Der Launcher (Motor) überwacht ab jetzt `A:`.

> **Windows-Warnung „Der Computer wurde geschützt“:** Das Setup ist noch nicht signiert. Auf *Weitere Informationen*
> klicken, dann *Trotzdem ausführen*. Die Prüfsumme in der `.sha256.txt` zeigt, dass die Datei unverändert ist
> (`Get-FileHash .\FloppyHubSetup-3.0.0.exe` in PowerShell).

## Die zwei Varianten

| | **App** (empfohlen) | **Konsole** |
|---|---|---|
| Oberfläche | Fenster mit Bibliothek, Bespielen, Laufwerke, Chat, Schach, Minispiel | PowerShell-Menü |
| Hintergrundprogramm | `FloppyLauncher.exe` (native EXE, ≈ 3 MB, wenige MB RAM) | `FloppyLauncher.ps1` |
| Unbekannte Programme | einmal nachfragen, Vertrauensliste | immer nachfragen (`pcrun=`) |
| Zusätzliche Laufwerke | ja | nein, nur `A:` |

Wechseln geht jederzeit: Setup erneut ausführen und die andere Variante wählen. Programmdateien der anderen Variante
werden entfernt, `FloppyLauncher.ini` und `library.csv` bleiben.

## Unbeaufsichtigt installieren

```text
FloppyHubSetup-3.0.0.exe /VERYSILENT /VARIANT=app        (oder /VARIANT=console)
```

Weitere nützliche Schalter des Setups: `/DIR="Zielordner"`, `/TASKS=""` (keine Zusatzaufgaben wie Autostart),
`/NOICONS` (keine Startmenü-Einträge). `/RELAUNCH=hub[,motor]` benutzt das automatische Update, damit die App und der
Motor nach der Installation wieder starten.

## Aktualisieren

### Automatisch (ab Version 2.0.0-beta.6)

Die App schaut selbst nach neuen Versionen – beim Start, danach alle 45 Minuten und wenn du das Fenster öffnest. Gibt
es eine, erscheint ein Hinweis:

- **Jetzt aktualisieren** – die App lädt das Setup vom offiziellen Release (mit Fortschrittsanzeige), prüft die
  SHA-256-Prüfsumme, startet das Setup im Hintergrund und beendet sich; das Setup ersetzt die Dateien und startet
  Floppy Hub (und den Launcher, falls er lief) wieder. Einstellungen, Kontakte und Bibliothek bleiben.
- **Was ist neu?** – öffnet die Release-Seite.
- **Später** – diese Version wird nicht mehr vorgeschlagen (in *Optionen → Nach Updates suchen* geht sie trotzdem).

Von Hand prüfen: *Optionen → Nach Updates suchen*.

Automatisch installiert wird nur, wenn

- die App **per Setup installiert** wurde (der Uninstaller `unins000.exe` liegt neben `FloppyHub.exe`),
- der **eingebaute GitHub-Feed** benutzt wird (kein eigener `feed_url` in `app.ini`),
- das Release Setup **und** Prüfsumme enthält.

Sonst bleibt es beim Link zur Release-Seite. Technik und Sicherheit: [Entwickler: Release und Update](Entwickler-Release-und-Update).

### Von Hand

Neues Setup laden und ausführen – es aktualisiert die bestehende Installation, Einstellungen und Bibliothek bleiben.

## Deinstallieren

*Einstellungen → Apps → Floppy Hub → Deinstallieren*. Der Deinstaller fragt einmal, ob auch deine Einstellungen,
die Bibliothek und die App-Daten (Vertrauensliste, Chat-ID und Kontakte, Rekorde, eigene Level) gelöscht werden sollen.
**Achtung:** Die Chat-ID ist danach unwiederbringlich weg. Bei einer unbeaufsichtigten Deinstallation wird nichts
gelöscht.

## Aus dem Quellcode

Siehe [Entwickler: Bauen und Testen](Entwickler-Bauen-und-Testen). Die Konsolen-Variante läuft auch ohne Installation:
Repository klonen und `FloppyHub.ps1` starten.
