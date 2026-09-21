# Die App im Überblick

Die Oberfläche folgt klassischen Windows-Programmen um 2000–2010 (WinRAR, VLC, Audacity): **Menüleiste**, darunter
eine **Werkzeugleiste** mit großen Pixel-Art-Symbolen, links/rechts **Listen und Details**, unten eine
**Statusleiste**. Es gibt einen hellen und einen dunklen Modus, die Größe lässt sich anpassen (auch für hochauflösende
Bildschirme).

## Werkzeugleiste

| Ansicht | Was du dort tust |
|---|---|
| **Diskette** | Was ist eingelegt, und was passiert beim Einlegen? Inhalt der Diskette, Knopf *Jetzt starten*, *Aktualisieren* |
| **Bibliothek** | Katalog bekannter Disketten mit Steam-Covern; starten, bearbeiten, auf eine Diskette schreiben |
| **Bespielen** | Eine `game.txt` mit Vorschau und Prüfung auf eine Diskette schreiben |
| **Laufwerke** | Alle Wechseldatenträger mit Anschluss, Gerät, Seriennummer, Belegung (XP-Kuchendiagramm) |
| **Chat** | Verschlüsselte Räume, Mitglieder, Kontakte, Rangliste |
| **Schach** | Partie gegen ein Chat-Mitglied |
| **Minispiel** | „Diskettenlager“ spielen, Level-Editor, Rekorde |
| **Log** | Meldungen des Motors und der App, nach Schwere eingefärbt |
| **Optionen** | Einstellungen (siehe unten) |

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
| **Floppy Launcher** | LED, ob der Motor läuft; Pfade (Programmordner, Benutzerdaten, Log), Version, Knöpfe zum Öffnen; *Nach Updates suchen* |

## Kleine Extras

- Der Chat bleibt verbunden, wenn du Farbschema, Größe oder Sprache wechselst.
- Die App merkt sich beim Beenden nichts aus dem Chat – der Verlauf ist weg.
- Es gibt ein paar versteckte Kleinigkeiten (Easter Eggs); sie erscheinen **nie** in Sicherheitsabfragen und lassen sich
  mit `[ui] easter_eggs = false` in der `FloppyLauncher.ini` abschalten.
