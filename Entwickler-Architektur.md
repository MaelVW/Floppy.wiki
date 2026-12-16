# Entwickler: Architektur

```
                 Autostart (einziger!)
                        │
              ┌─────────▼──────────┐      weckt / fragt        ┌──────────────────────────┐
  Laufwerk A: │  FloppyLauncher.exe │ ─────────────────────────▶│  FloppyHub.exe (App)     │
  ──────────▶ │  "Motor"            │  Named Pipe, nur Befehle, │  Godot 4.7 (.NET) + C#   │
              │  NativeAOT, kein    │  nie Pfade                │  Oberfläche, Chat, Spiel │
              │  Fenster            │                           └────────────┬─────────────┘
              └─────────┬──────────┘                                        │
                        └──────────────────┬────────────────────────────────┘
                                   ┌───────▼────────┐
                                   │  Floppy.Core    │  Regeln, Chat-Protokoll, Schach,
                                   │  C# .NET 10     │  Minispiel, Updates – mit Tests
                                   └────────────────┘
```

Daneben die **Konsolen-Variante** (PowerShell, V1) – unabhängig, gleiche `game.txt`-Regeln.

## Repository

| Pfad | Inhalt |
|---|---|
| `app/src/Floppy.Core` | Klassenbibliothek: alle Regeln **einmal** – ohne Godot-Abhängigkeit, voll testbar |
| `app/src/FloppyLauncher` | Motor: kleine EXE (NativeAOT, `TreatWarningsAsErrors`), Name **bleibt** „FloppyLauncher“ (Autostart) |
| `app/src/FloppyHub.App` | Godot-App: Oberfläche (`src/Ui`), Dienste (`src/Services`), Pixel-Art-Icons aus Code (`src/Art/IconForge.cs`), Sprachdateien (`lang/de.lang`, `lang/en.lang`) |
| `app/tests/Floppy.Core.Tests` | xUnit-Tests (Regeln, Chat, Sperren, Updater, …) |
| `installer/FloppyHub.iss` | Inno-Setup-Skript, beide Varianten |
| `build/` | `Build-App.ps1` (Tests, Motor, Godot-Export), `Build-Installer.ps1`, Signierung |
| `*.ps1`, `beispiele/` | Konsolen-Variante und Vorlagen |
| `docs/` | Planung (`APP-PLAN.md`), Signierung, Release-Texte, `modding.md` (Erweiterungen für Elios) |
| `beispiel-mod/` | Lauffähige Beispiel-Erweiterung (siehe `docs/modding.md`) |

## Floppy.Core – die Bausteine

| Bereich | Wichtige Typen |
|---|---|
| Disketten-Regeln | `ReferenceFile` (game.txt lesen), `ReferenceWriter`, `LaunchPlanner` → `LaunchPlan`, `PathRules`, `LaunchGate`, `Starter`, `TrustStore` |
| Motor | `MotorEngine` (Laufwerks-Überwachung, Watchers), `DiscWatcher`, `DriveProbe`, `DriveSnapshot`, `HubPipe` |
| Dateien | `FloppyOptions` (INI), `IniDocument`, `FloppyPaths`, `LibraryCsv`, `LogFile`, `WriteGuard`, `SteamApps`, `Vdf` (Parser für Valves Textformat `.vdf`/`.acf`), `SteamScanner` (installierte Steam-Spiele finden und in die Bibliothek eintragen) |
| Chat | `ChatSession` (Zustandsmaschine), `ChatFrame`, `ChatPayload`, `ChatRoomKey`, `ChatIdentity`, `ChatAdmins`, `ChatBanList`, `ChatContacts`, `ChatLeaderboard`, Transporte `NtfyTransport`, `LanTransport`, `InMemoryChatNetwork` (Tests) |
| Schach | `Chess/ChessBoard` (vollständige Regeln), `ChessTypes`, `Chat/ChessGame` |
| Minispiel | `LevelPack`, `SokobanGame`, `GameScoring`, `ScoreBoard`, `LevelDraft` |
| Updates | `IUpdateFeed`, `GitHubReleaseFeed`, `UpdateDownloader`, `UpdateInstaller` |
| Modding | `Mods/ModManifestFile` (`mod.json`), `Mods/TabEntryFile` (Floppy Hubs eigenes `tab.json`-Format), `Mods/ModLoader`, `Mods/ModState` - siehe `docs/modding.md` |

## Grundsätze

- **Regeln einmal, in `Floppy.Core`.** Motor und App rufen dieselben Klassen; die Konsole hat die gleichen Regeln in
  PowerShell (`FloppyLib.ps1`). Änderungen an `game.txt`-Regeln gehören in beide.
- **Zeit und Zufall sind austauschbar.** `ChatSession` bekommt Uhr, Transport und Zufall von außen – Tests laufen
  ohne Netz und ohne Warten (`Advance(seconds)`).
- **Nichts Ausführbares von Disketten.** Levelpakete, Bestenlisten, `chat-key.txt`: reiner Text mit Größenlimits.
- **Fremden Dateien nie trauen.** Der Parser für Steams Dateien (`Vdf`) wirft nie: kaputter, halb geschriebener oder
  übergroßer Text ergibt `false`, die Verschachtelung ist begrenzt (Stapelschutz), und Steam darf die Datei weiter
  beschreiben, während wir lesen. Namen daraus werden gesäubert, IDs müssen echte 32-Bit-Zahlen sein. `library.csv`
  wird atomar geschrieben (erst nebenan, dann getauscht).
- **Motor ↔ App nur über Befehle.** Die Pipe kennt `show`, `hub`, `confirm`, `game`; die App liest die Diskette selbst
  neu und vertraut nie Pfaden aus der Pipe.
- **NativeAOT-Einschränkungen im Motor:** kein reflektionsbasiertes JSON – deshalb sind z. B. `bans.txt` und die
  Bibliothek tab-getrennter Text bzw. CSV. Der Chat nutzt einen `JsonSerializerContext` (Source-Generator).
- **Zwei Sprachen, ein Schlüsselsatz.** Alle Oberflächentexte stehen in `lang/*.lang`; ein Test prüft, dass `de` und
  `en` dieselben Schlüssel und Platzhalter haben. Meldungen des Kerns tragen Codes (`CORE_…`, `LEVEL_…`).
- **Oberfläche vollständig im Code** (`Ui.*`-Helfer, `RetroTheme`), Icons werden zur Laufzeit gezeichnet
  (`IconForge`) – keine Bilddateien, lizenzfrei.

## App: Aufbau

`Main` (Autoload) → `AppServices` (Einstellungen, Bibliothek, Vertrauensliste, Chat, Update) → `MainWindow` (Menü,
Werkzeugleiste, Statusleiste, Ansichten). Ansichten sind `Control`s in `src/Ui/Views` (`DiscView`, `LibraryView`,
`WriteView`, `DrivesView`, `ChatView`, `ChessView`, `GameView`, `LogView`, `SettingsView`, `HelpView`) und sprechen
über das Interface `IAppHost` mit dem Fenster. Dialoge: `RetroDialog`; Update-Ablauf: `UpdateFlow`.

## Vorschau ohne Fenster (Screenshots)

Die App lässt sich headless mit Testszenarien rendern – nützlich für Oberflächen-Änderungen:

```powershell
Godot_v4.7.2-stable_mono_win64.exe --path app/src/FloppyHub.App ++ `
  --home <Ordner> --user-data <Ordner> --allow-multiple `
  --theme dark --scale 2 --screenshot out.png --view chat-chess
```

Szenarien u. a.: `chat-chess`, `chat-admin`, `chat-ban`, `chat-ban-dialog`, `chat-moderation`, `update`,
`update-progress`. Mit einer `app.ini` im Benutzerordner (`[app] first_run_done = true`) erscheint kein Willkommensdialog.
