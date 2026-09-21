# Entwickler: Release und Update

## Einen Release veröffentlichen

1. **Version anheben** – an diesen Stellen (alle gleich):

   | Datei | Feld |
   |---|---|
   | `app/src/FloppyHub.App/project.godot` | `config/version` |
   | `installer/FloppyHub.iss` | `AppVersion`-Vorgabe |
   | `app/src/FloppyHub.App/export_presets.cfg` | `file_version`, `product_version` |
   | `app/src/FloppyHub.App/FloppyHub.csproj`, `app/src/FloppyLauncher/FloppyLauncher.csproj` | `<Version>`, `<InformationalVersion>` |
   | `build/Build-App.ps1` | Standardwert von `-Version` |

2. **Release-Text** schreiben: `docs/releases/v<Version>.md` – wird als Beschreibung des GitHub-Releases verwendet.
3. **Lokale Prüfung** (vor Releases): `powershell -File .\build\Build-App.ps1 -Version <Version>` – Tests, NativeAOT-Motor,
   Godot-Export müssen fehlerfrei durchlaufen.
4. **Commit, Tag, Push:**

   ```bash
   git tag v3.0.1
   git push origin <Themen-Zweig> v3.0.1
   ```

5. **GitHub Actions** (`.github/workflows/release.yml`, ausgelöst durch Tags `v*`) baut auf `windows-latest`:
   Skript-Syntaxprüfung → PSScriptAnalyzer (nur Hinweise) → Inno Setup → Godot + Exportvorlagen (gecacht) →
   `Build-Installer.ps1` → SHA-256-Datei → GitHub-Release mit `FloppyHubSetup-<v>.exe` und `.sha256.txt`.
   Versionen **mit Bindestrich** werden als *Pre-release* markiert, alle anderen als reguläres Release (*Latest*).
6. Kontrolle: Release-Seite öffnen, Setup laden, Prüfsumme vergleichen.

> `main` ist **geschützt**: Änderungen kommen per Pull Request aus dem jeweiligen Themen-Zweig (`Chat`, `Admin`,
> `Feature-Erweiterungen`, …) – mit **Merge-Commit**, nicht squashen, sonst ist der getaggte Commit nicht mehr von
> `main` erreichbar. Nach dem Merge steht auf `main` derselbe Stand wie im Release.

Ein Lauf lässt sich auch manuell starten (*Actions → Release → Run workflow*): dann entsteht nur ein Artefakt, kein Release.

### Bei fehlgeschlagenem Lauf

Die Logs braucht eine GitHub-Anmeldung. Bisher war ein Lauf einmal ein Ausreißer (nicht reproduzierbar, lokale Nachstellung
der gesamten Pipeline ok): Tag löschen und neu pushen (`git push origin :refs/tags/vX` und erneut taggen) hat geholfen.
Vorher lokal `Build-App.ps1` und `Build-Installer.ps1` durchlaufen lassen – zeigt fast immer den Fehler.

## Automatisches Update (App)

**Ablauf:** `UpdateService` fragt den Feed (`GitHubReleaseFeed`: öffentliche Releases der REST-API, wählt die **höchste
Semver**, überspringt Entwürfe) → `UpdateFlow` zeigt das Fenster → bei *Jetzt aktualisieren* lädt `UpdateDownloader` das
Setup, prüft SHA-256, `UpdateInstaller` startet es → das Setup ersetzt die Dateien und **startet Floppy Hub neu**.

**Wann geprüft wird:** beim Start (erzwungen), danach alle **45 Minuten** (`SceneTreeTimer`) und wenn die App per
Named-Pipe-Befehl `show` wieder in den Vordergrund geholt wird. Ein Ergebnis gilt kurz als „gerade geprüft“ (Drosselung).
*Später* merkt sich die Version (`skipped_version`).

**Wann automatisch installiert wird** (sonst nur Hinweis mit Link zur Release-Seite):

- `unins000.exe` liegt neben `FloppyHub.exe` (= per Setup installiert),
- Standard-Feed (keine `feed_url` in `app.ini`),
- App nicht als Editor gestartet, nicht im `ReadOnlyMode`.

**Sicherheit des Downloads** (`UpdateDownloader`):

- Nur die exakte URL `https://github.com/MaelVW/Floppy/releases/download/v{version}/FloppyHubSetup-{version}.exe`,
  dazu `….exe.sha256.txt` – Version aus dem Feed, nie eine fremde URL aus der Antwort.
- **Prüfsumme ist Pflicht** (SHA-256); fehlt oder stimmt sie nicht, wird nichts gestartet und die Datei gelöscht.
- Größenlimit 400 MB, Download in eine `.part`-Datei, erst nach erfolgreicher Prüfung umbenannt.
- Fortschritt und Abbruch über `IProgress`/`CancellationToken`.

**Setup-Schalter** (`UpdateInstaller.BuildArguments`): `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /VARIANT=app
/RELAUNCH=hub[,motor]`. Das Setup schließt laufende Instanzen, ersetzt Dateien und startet über `[Run]`-Einträge mit
`Check: Relaunch('hub')` bzw. `Relaunch('motor')` neu. Der Motor startet nur, wenn er **vorher lief**.

> Gibt es beim Update-Test etwas Besonderes: läuft auf dem PC noch der **Konsolen-Launcher**, lehnt der Motor beim
> Neustart wegen der Einzelinstanz-Sperre ab (Log: *Es läuft bereits ein Floppy Launcher*) – das ist kein Fehler des Updates.

**Tests:** `UpdateTests` (Feed, Versionsvergleich), `UpdateDownloadTests` (Download gegen Fake-Handler: Prüfsumme richtig/
falsch/fehlt, zu große Datei, fremde URL, Abbruch).

## Signierung

Siehe [`docs/SIGNIERUNG.md`](https://github.com/MaelVW/Floppy/blob/main/docs/SIGNIERUNG.md): Die Pipeline signiert
Setup, Deinstaller, Skripte und App, sobald die Secrets `FLOPPY_SIGN_PFX_BASE64` und `FLOPPY_SIGN_PFX_PASSWORD` gesetzt
sind. Ohne Zertifikat wird unsigniert gebaut (Windows SmartScreen warnt dann).
