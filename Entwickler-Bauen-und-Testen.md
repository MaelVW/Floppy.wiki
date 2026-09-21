# Entwickler: Bauen und Testen

## Voraussetzungen

| Werkzeug | Wofür |
|---|---|
| Windows 10/11 (64 Bit) | Zielsystem, Build nur unter Windows |
| **.NET 10 SDK** | Core, Motor, Tests |
| **Visual Studio C++-Werkzeuge** ("Desktopentwicklung mit C++") | NativeAOT-Motor (`FloppyLauncher.exe`) |
| **Godot 4.7.x (.NET)** + **Exportvorlagen** | App-Export (Version wie in `.github/workflows/release.yml`: `GODOT_VERSION`) |
| **Inno Setup 6** | `FloppyHubSetup.exe` |
| PowerShell 5.1 | Skripte (bei Windows dabei) |

Godot per `winget install GodotEngine.GodotEngine.Mono` installieren; `Build-App.ps1` findet die winget-Installation
selbst, sonst mit `-Godot <Pfad>`.

## Nur testen

```powershell
dotnet test app/Floppy.sln
```

Rund 330 Tests, laufen in wenigen Sekunden – **ohne** Godot, Netz, echte Disketten oder Uhr. Sie decken `Floppy.Core`
ab: `game.txt`-Regeln, Startplan, Vertrauensliste, Motor, Chat (Kryptografie, Zustandsmaschine, Sperren, LAN, ntfy mit
Fake-Handler), Schach, Minispiel, Updater (Feed, Download mit Fake-Server, Prüfsumme) und die Sprachdateien (gleiche
Schlüssel und Platzhalter in `de`/`en`).

Der Motor hat `TreatWarningsAsErrors` und NativeAOT-Analyse: Ein Build ohne Warnungen ist Pflicht.

## App bauen (ohne Setup)

```powershell
powershell -ExecutionPolicy Bypass -File .\build\Build-App.ps1            # Tests + Motor + Godot-Export
powershell -ExecutionPolicy Bypass -File .\build\Build-App.ps1 -SkipTests # schneller
powershell -ExecutionPolicy Bypass -File .\build\Build-App.ps1 -Version 3.0.1
```

Ergebnis in `build\app-out` (FloppyHub.exe, FloppyHub.pck, `data_*`-Ordner, `FloppyLauncher.exe`). Die Version steht in
`app/src/FloppyHub.App/project.godot` (`config/version`); `-Version` überschreibt sie nur für diesen Build.

## Setup bauen

```powershell
powershell -ExecutionPolicy Bypass -File .\build\Build-Installer.ps1
```

Ergebnis in `dist\FloppyHubSetup-<Version>.exe`. Signiert wird automatisch, wenn ein Zertifikat hinterlegt ist – siehe
[`docs/SIGNIERUNG.md`](https://github.com/MaelVW/Floppy/blob/main/docs/SIGNIERUNG.md) (mit `New-FloppyTestCertificate.ps1`
lässt es sich ohne Kauf ausprobieren).

## Schnell entwickeln

- **Kern ändern:** `dotnet test app/Floppy.sln` reicht meist.
- **Oberfläche ändern:** Godot-Editor öffnet `app/src/FloppyHub.App/project.godot`; oder headless Screenshots erzeugen
  (siehe [Architektur](Entwickler-Architektur)). Für Änderungen an Icons/Layout reicht `dotnet build` des App-Projekts
  plus ein Screenshot-Lauf.
- **Neue Texte:** immer in **beide** `lang/de.lang` und `lang/en.lang`; `LanguageFileTests` schlägt sonst an.
- **Neue Ansicht/Dialog:** `Ui.*`-Helfer und `RetroDialog` benutzen, damit Hell/Dunkel und Skalierung stimmen.

## Stolpersteine

- Godot legt zu neuen Skripten eine `.uid`-Datei an – **mit einchecken** (sonst zeigt der Export Warnungen).
- `System.Threading` ist im App-Projekt nicht implizit importiert – bei `CancellationToken` u. Ä. `using System.Threading;`.
- NativeAOT: kein reflektionsbasiertes JSON in `Floppy.Core`-Teilen, die der Motor lädt (Source-Generator nutzen oder
  Text/CSV).
- Bash (Git Bash) verwandelt Argumente wie `/VERYSILENT` in Pfade – für Inno-Setup-Aufrufe PowerShell benutzen.

## Weiter

[Release und Update](Entwickler-Release-und-Update) · [Mitmachen](Mitmachen)
