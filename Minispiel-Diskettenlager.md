# Minispiel: Diskettenlager

*Diskettenlager* ist ein **Sokoban** mit Disketten: schiebe alle Disketten in die Laufwerke. Es gehört zur App
(Ansicht **Minispiel**) und lässt sich auch **per Diskette** öffnen.

## Steuerung

- **Pfeiltasten** oder **WASD**: laufen und schieben. Disketten lassen sich nur **schieben**, nie ziehen.
- **Z** oder **Rücktaste** (oder der Knopf *Rückgängig*): letzten Zug zurücknehmen · **R** (oder *Neustart*): Level neu starten.
- Zum Spielen einmal ins Spielfeld klicken; ein Klick daneben pausiert.
- Ist das Level geschafft, erscheint ein Fenster mit Punkten; bei einem neuen Rekord trägst du deinen Namen (höchstens
  16 Zeichen) für die Bestenliste ein.

## Punkte

```
Punkte = 1000 × Disketten − 5 × Züge − 5 × Schübe − 2 × Sekunden   (mindestens 10 %)
```

Wenige Züge und Zeit bringen mehr; große Level (mehr Disketten) sind mehr wert. Pro Level zählt nur der **beste
Versuch**: mehr Punkte, bei Gleichstand weniger Züge, dann weniger Schübe, dann weniger Zeit.

## Spezielle Felder

| Zeichen | Bedeutung |
|---|---|
| `#` | Wand |
| `@` | Spieler |
| `$` | Diskette |
| `.` | Laufwerk (Ziel) |
| `*` | Diskette bereits im Laufwerk |
| `+` | Spieler steht auf einem Laufwerk |
| Leerzeichen, `-`, `_` | Boden |
| `R` / `r` | rote Diskette / rotes Laufwerk (passen nur zusammen) |
| `B` / `b` | blaue Diskette / blaues Laufwerk |
| `1`–`9` | normale Diskette, die nur noch so oft geschoben werden kann – danach steht sie fest |

## Eigene Level (Level-Editor)

Der **Level-Editor** (Knopf in der Ansicht Minispiel) malt Level mit der Maus: Linksklick setzt das gewählte Werkzeug
(Wand, Boden, Laufwerk, Diskette, Spieler, farbige Disketten/Laufwerke, Diskette mit Reichweite), Rechtsklick radiert;
mit gedrückter Maustaste lässt sich malen. Die Größe ist einstellbar. Eine Zeile zeigt, ob das Level **spielbar** ist
(Zählung von Disketten und Laufwerken stimmt, es gibt einen Spieler) samt Level-ID. Mit **Testen** spielst du es selbst
durch – schaffst du es, ist es lösbar – und **Speichern** legt es unter *Eigene Level* ab (lokal auf deinem PC, Ordner `%LOCALAPPDATA%\FloppyHub\levels`). **Auf
Diskette…** schreibt es auf eine Diskette. Level werden als **Textdatei** gespeichert – reine Daten, **kein
Programmcode**:

```text
; Kommentar
title  = Mein Lager
author = Mael

[level] Erste Diskette
#######
#@ $ .#
#######
```

Mehrere `[level]`-Abschnitte ergeben ein **Levelpaket**. Eine `.txt` mit solchen Levelpaketen kann auf eine Diskette
(siehe unten), in den Chat-Vergleich ([Rangliste](Chat)) gehen oder einfach mit Freunden getauscht werden.

**Level-ID:** Aus dem *Inhalt* des Levels berechnet (z. B. `3F9A-0C1B-22D7`) – dasselbe Level hat überall dieselbe ID,
egal in welchem Paket oder unter welchem Namen. So kann man sich in der Rangliste vergleichen.

## Minispiel-Diskette

Eine Diskette mit dieser `game.txt` öffnet beim Einlegen das Minispiel mit den Leveln von der Diskette:

```text
minigame=levels.txt
```

- Es sind nur `.txt`-Dateien **auf der Diskette** erlaubt (kein `..`, keine absoluten Pfade).
- **Rekorde** landen als `scores.txt` neben dem Levelpaket **auf der Diskette** – die Diskette trägt ihre Bestenliste mit
  sich. Zusätzlich werden sie lokal unter `%LOCALAPPDATA%\FloppyHub\scores\` gemerkt; beide Listen werden gemischt.
- Am einfachsten schreibt man so eine Diskette über *Bespielen* ([Bibliothek und Bespielen](Bibliothek-und-Bespielen)).
- Nur die **App** kennt `minigame=`; die Konsole ignoriert die Zeile.
