# Die App im Überblick

Die Oberfläche folgt klassischen Windows-Programmen um 2000–2010 (WinRAR, VLC, Audacity): **Menüleiste**, darunter
eine **Werkzeugleiste** mit großen Pixel-Art-Symbolen, links/rechts **Listen und Details**, unten eine
**Statusleiste**. Es gibt einen hellen und einen dunklen Modus, die Größe lässt sich anpassen (auch für hochauflösende
Bildschirme).

## Werkzeugleiste

| Ansicht | Was du dort tust |
|---|---|
| **Diskette** | Was ist eingelegt, und was passiert beim Einlegen? Inhalt der Diskette, Knopf *Jetzt starten*, *Aktualisieren* |
| **Bibliothek** | Katalog bekannter Disketten mit Steam-Covern; starten, bearbeiten, auf eine Diskette schreiben; *Steam durchsuchen…* trägt alle installierten Steam-Spiele auf einmal ein (ab 3.2, [Details](Bibliothek-und-Bespielen)) |
| **Bespielen** | Eine `game.txt` mit Vorschau und Prüfung auf eine Diskette schreiben |
| **Laufwerke** | Alle Wechseldatenträger mit Anschluss, Gerät, Seriennummer, Belegung (XP-Kuchendiagramm) |
| **Chat** | Verschlüsselte Räume, Mitglieder, Kontakte, Rangliste – anpassbar mit Name, Farbe, Ton und Schriftgröße ([Chat](Chat)) |
| **Schach** | Partie gegen ein Chat-Mitglied |
| **Minispiel** | „Diskettenlager“ spielen, Level-Editor, Rekorde |
| **Log** | Meldungen des Motors und der App, nach Schwere eingefärbt |
| **Optionen** | Einstellungen (siehe unten) |

Hast du über [Elios](https://github.com/MaelVW/Floppy/blob/main/docs/modding.md) eine Erweiterung installiert (ab 3.3),
erscheint dafür ein weiterer Reiter mit ihrem eigenen Namen und Symbol – fest in der Werkzeugleiste, aber (noch) nicht
im Menü *Ansicht*.

Die Menüs *Datei*, *Diskette*, *Ansicht*, *Extras* und *Hilfe* führen zu denselben Ansichten, außerdem zu
*Häufige Fragen* und *Über Floppy Hub*.

## Statusleiste

Von links nach rechts: **Launcher aktiv/aus** (LED), das überwachte Laufwerk mit dem Namen der eingelegten Diskette,
bei aktivem Chat der Raum und die Zahl der Mitglieder, bei laufender Schachpartie wer am Zug ist, und die Zahl der
Einträge in der Bibliothek.

## Optionen

| Bereich | Inhalt |
|---|---|
| **Darstellung** | Farbschema (wie Windows / hell / dunkel), Größe der Oberfläche |
| **Sprache** | Deutsch / English – die Oberfläche baut sich sofort neu auf. Das Launcher-Log bleibt deutsch |
| **Bibliothek** | Steam-Cover laden (an/aus), Cover-Zwischenspeicher leeren |
| **Vertrauensliste** | Programme, die ohne Rückfrage starten; Einträge entfernen |
| **Zusätzliche Laufwerke** | Bis zu zwei weitere Wechseldatenträger neben `A:` überwachen ([Laufwerke](Laufwerke)) |
| **Sofort beenden** | Eine Tastenkombination festlegen, die die App ohne Rückfrage schließt (ab 3.1, siehe unten) |
| **Floppy Launcher** | LED, ob der Motor läuft; Pfade (Programmordner, Benutzerdaten, Log), Version, Knöpfe zum Öffnen; *Nach Updates suchen* |

### Sofort beenden

Unter **Optionen → Sofort beenden** legst du mit **Festlegen…** eine Tastenkombination fest (zum Beispiel `Strg+F12`).
Sie schließt Floppy Hub **auf der Stelle und ohne Rückfrage** – auch mitten im Chat, im Eingabefeld oder mit offenem
Dialog. **Entfernen** schaltet sie wieder ab; standardmäßig ist keine festgelegt.

- Sie wirkt, **solange das Fenster im Vordergrund ist**. Das Fenster geht sofort in die Taskleiste, dann beendet sich
  die App normal (der Chat verabschiedet sich kurz).
- Der **Motor** (Disketten-Start) läuft weiter – nur das App-Fenster geht zu.
- Der Dialog fängt deine Taste auf und lehnt Ungeeignetes mit Begründung ab: **Alt+F4**, Kombinationen mit der
  **Windows-Taste**, was Windows selbst belegt (Alt+Tab, Strg+Esc, …), **einzelne Zeichentasten** (die würden schon
  beim Tippen schließen), **Strg+Alt+Zeichentaste** (das ist die AltGr-Taste, z. B. für @ und €) und die Kürzel der App
  (F1, F5). Gut geeignet: Funktionstasten mit Strg oder Alt, z. B. `Strg+F12`, oder `Strg+Umschalt+Q`.
- Gespeichert in `app.ini` unter `[app] quit_hotkey` ([Konfiguration](Konfiguration)).

## Kleine Extras

- Der Chat bleibt verbunden, wenn du Farbschema, Größe oder Sprache wechselst.
- Die App merkt sich beim Beenden nichts aus dem Chat – der Verlauf ist weg.
- Es gibt ein paar versteckte Kleinigkeiten (Easter Eggs); sie erscheinen **nie** in Sicherheitsabfragen und lassen sich
  mit `[ui] easter_eggs = false` in der `FloppyLauncher.ini` abschalten.
