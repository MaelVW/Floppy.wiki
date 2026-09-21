# Konsolen-Variante

Die Konsolen-Variante ist **Version 1**: eine Handvoll PowerShell-Skripte, kein Fenster außer dem Menü. Sie bleibt
unverändert erhalten und ist im Setup wählbar (*Variante: Konsole*). Eine Diskette funktioniert in beiden Varianten
gleich – das [game.txt-Format](game-txt-Referenz) ist identisch.

Die Konsole kann **nicht**: Chat, Schach, Minispiel, grafische Bibliothek, Laufwerke-Ansicht, Vertrauensliste,
zusätzliche Laufwerke, automatisches Update. Sie überwacht immer nur `A:` (einstellbar mit `[drive] letter`).

## Dateien

| Datei | Was | Läuft wann |
|---|---|---|
| `FloppyLauncher.ps1` | Kern: überwacht `A:`, startet Steam-Spiel / EXE / Hub | Autostart, dauerhaft |
| `FloppyLauncher.ini` | Konfiguration ([Konfiguration](Konfiguration)) – optional | vom Launcher gelesen |
| `FloppyInterface.ps1` | Retro-**Bestätigungsfenster** (als zweites Terminal bei `pcrun=` / mehreren EXE) | bei Rückfragen |
| `FloppyHub.ps1` | Retro-**Menü**: Status, Bibliothek, Disc bespielen, Log, Konfiguration | auf Wunsch |
| `FloppyDisc.ps1` | Diskette **per Kommandozeile** bespielen und untersuchen | auf Wunsch |
| `FloppyLib.ps1` | gemeinsame Funktionen für Menü und Disc-Tool (nicht vom Launcher genutzt) | eingebunden |
| `library.csv` | Katalog der Disketten | Menü / Disc-Tool |
| `beispiele\` | fertige `game.txt`-Vorlagen und Regeln | zum Kopieren |
| `StartLauncherHidden.vbs` | startet den Launcher **ohne** aufblitzendes Fenster | Autostart |
| `Stop-FloppyLauncher.ps1` | beendet den Launcher | auf Wunsch |

## Verhalten beim Einlegen

| Diskette | Verhalten |
|---|---|
| Steam-ID oder `run=` / einzelne EXE | startet sofort |
| `hub=1` | öffnet das Hub-Menü |
| `pcrun=` | fragt **immer** im zweiten Fenster (J/N), nach `confirm_timeout` Sekunden Abbruch |
| mehrere EXE | Auswahl im Fenster |

Ohne bedienbares Fenster (versteckter Autostart ohne Terminal) startet `pcrun=` gar nicht. Mit
`non_interactive = true` wird nie gefragt.

## Typische Befehle

```powershell
# Was würde der Launcher mit der aktuellen Diskette tun?
powershell -ExecutionPolicy Bypass -File .\FloppyDisc.ps1 -Inspect

# Diskette für ein Steam-Spiel vorbereiten (+ in die Bibliothek)
powershell -ExecutionPolicy Bypass -File .\FloppyDisc.ps1 -Steam 220 -AddToLibrary

# Diskette für ein PC-Programm (fragt beim Einlegen nach)
powershell -ExecutionPolicy Bypass -File .\FloppyDisc.ps1 -PcRun "D:\Emu\dosbox\DOSBox.exe"

# Diskette, die beim Einlegen das Hub-Menü öffnet
powershell -ExecutionPolicy Bypass -File .\FloppyDisc.ps1 -Hub

# Menü öffnen
powershell -ExecutionPolicy Bypass -File .\FloppyHub.ps1
```

## Ohne Installation

Repository klonen und `FloppyHub.ps1` direkt starten – alle Skripte finden ihren Ordner selbst (`$PSScriptRoot`).

## Easter Eggs

Im Konsolen-Bestätigungsfenster gibt es Feiertags-Themes, Boot-Flimmern und Sprüche für bekannte Spiele; im Menü lohnt
sich das Eintippen von `wopr`, `xyzzy`, `42`, `konami` oder `sudo`. Alles rein optisch und abschaltbar
(`[ui] easter_eggs = false`); die Sicherheitsabfrage ändert sich nie.

## Gemeinsamer Motor?

Motor (App-Variante) und Konsolen-Launcher teilen sich eine **Einzelinstanz-Sperre** – sie laufen nie gleichzeitig.
Läuft der Konsolen-Launcher (auch versteckt), meldet der Motor beim Start
*„Es läuft bereits ein Floppy Launcher (Konsole oder Motor). Dieser Start wird beendet.“* – siehe
[Fehlerbehebung](Fehlerbehebung).
