# Erste Schritte

## Wie Floppy Hub arbeitet

Floppy Hub besteht (in der App-Variante) aus zwei Teilen:

- dem **Motor** (`FloppyLauncher.exe`): läuft unsichtbar im Hintergrund, schaut alle paar Sekunden auf `A:` und startet,
  was auf der Diskette steht. Er ist der einzige Teil, der im Autostart läuft.
- der **App** (`FloppyHub.exe`): das Fenster, das du bedienst. Sie muss **nicht** offen sein, damit Disketten starten.

Beide reden nur über eine kurze, rein lokale Verbindung miteinander – der Motor schickt nie Pfade oder Programme, nur
Befehle wie „zeig das Fenster“ oder „hier muss gefragt werden“.

## Der erste Start

Beim ersten Öffnen der App erscheint ein Willkommensdialog: **Sprache** (Deutsch/English, Vorgabe wie Windows) und
**Farbschema** (wie Windows, hell oder dunkel). Beides lässt sich später unter *Optionen* ändern.

## Die erste Diskette

1. Eine Diskette mit einer `game.txt` in `A:` einlegen. Ohne eigene Diskette: in der App *Bespielen* öffnen und eine
   beschreiben (siehe [Bibliothek und Bespielen](Bibliothek-und-Bespielen)).
2. Was passiert, hängt von der Diskette ab:

| Auf der Diskette | Beim Einlegen |
|---|---|
| Steam-ID (`id=220`) | Steam startet das Spiel sofort |
| `hub=1` | Die App öffnet sich |
| `minigame=levels.txt` | Die App öffnet das Minispiel mit diesen Leveln |
| Programm auf der Diskette oder dem PC, **bekannt** | startet sofort |
| Programm, **neu oder verändert** | Die App fragt: *Einmal starten* / *Immer erlauben* / *Abbrechen* |
| Mehrere Programme, keine `game.txt` | Auswahl in der App |
| `C:\Windows` & Co. | wird immer abgelehnt |

3. Was der Motor getan hat, steht im **Log** (Werkzeugleiste).

Das Format der `game.txt` steht in der [game.txt-Referenz](game-txt-Referenz), die Sicherheitsregeln unter
[Sicherheit und Vertrauensliste](Sicherheit-und-Vertrauensliste).

## Habe ich kein Diskettenlaufwerk?

Dann kannst du in den *Optionen* bis zu **zwei zusätzliche Wechseldatenträger** (z. B. einen USB-Stick) auswählen. Der
Motor behandelt sie dann wie eine Diskette. Details: [Laufwerke](Laufwerke).

## Wo geht es weiter?

- Alle Ansichten der Oberfläche: [Die App im Überblick](Die-App-im-Ueberblick)
- Mit Freunden schreiben oder Schach spielen: [Chat](Chat), [Schach](Schach)
- Etwas zum Knobeln: [Minispiel Diskettenlager](Minispiel-Diskettenlager)
- Probleme: [Fehlerbehebung](Fehlerbehebung)
