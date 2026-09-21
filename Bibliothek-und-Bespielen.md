# Bibliothek und Bespielen

## Die Bibliothek

Die Bibliothek ist ein **Katalog deiner Disketten** – damit du auf einen Blick siehst, welche Diskette welches Spiel
enthält, und Einträge schnell auf eine (neue) Diskette schreiben kannst.

- **Einträge:** Name, Art (Steam-Spiel, Programm auf dem PC, Programm auf der Diskette, Hub-Diskette, Minispiel),
  Wert (Steam-ID bzw. Pfad), Datum, Notiz.
- **Cover:** Für Steam-Spiele lädt die App das Titelbild beim ersten Mal von Steam (Internet nötig) und legt es
  lokal ab (`%LOCALAPPDATA%\FloppyHub\covers`) – danach geht es auch offline. Abschaltbar unter *Optionen → Bibliothek*.
- **Speicherort:** `library.csv` im Programmordner – oder unter `%LOCALAPPDATA%\FloppyHub`, wenn der Programmordner
  schreibgeschützt ist (z. B. Installation nach `C:\Program Files`).
- **Dateiformat:** CSV mit den Spalten `Label`, `Kind`, `Value`, `Added`, `Notes` (`Kind` ist `steam`, `run`,
  `pcrun`, `hub` oder `game`). Konsole und App teilen sich dieselbe Datei; sie lässt sich mit Excel oder einem Texteditor bearbeiten.

## Disketten bespielen

*Bespielen* schreibt eine `game.txt` auf die Diskette in `A:` – ohne dass du das Format kennen musst:

1. **Art wählen:** Steam-Spiel, Programm auf dem PC, Programm auf der Diskette, Hub-Diskette oder Minispiel-Diskette.
2. **Angaben machen:** Steam-ID bzw. Datei auswählen (die Auswahl prüft, ob die Datei wirklich auf der Diskette liegt),
   optional Startargumente und einen Titel. Statt von Hand geht auch **Vorlage aus der Bibliothek**.
3. **Vorschau:** Die App zeigt die `game.txt` und prüft nach denselben Regeln wie der Motor, ob sie gestartet würde
   (siehe [game.txt-Referenz](game-txt-Referenz)). Probleme stehen klar dabei.
4. **Schreiben.** Optional wird der Eintrag gleich in die Bibliothek übernommen.

Wichtig zu wissen:

- Ein über die App bespieltes Programm landet automatisch in der **Vertrauensliste** (Quelle „bespielt“) – du hast die
  Diskette ja gerade selbst eingerichtet.
- Eine **frisch bespielte Diskette startet nicht sofort**. Das ist Absicht: Die App vermerkt kurz, dass sie gerade
  geschrieben hat, damit der Motor den halben Zustand nicht versehentlich ausführt.
- Die Konsolen-Variante kennt diesen Vermerk nicht und läuft wie vor der App.

## Minispiel-Disketten

Für das [Minispiel Diskettenlager](Minispiel-Diskettenlager) schreibt *Bespielen* eine `game.txt` mit
`minigame=levels.txt` und legt die Leveldatei daneben. Rekorde landen als `scores.txt` ebenfalls auf der Diskette und
reisen mit ihr.

## Aus der Konsole

Wer lieber tippt: `FloppyDisc.ps1` bespielt und untersucht Disketten per Kommandozeile – siehe [Konsolen-Variante](Konsolen-Variante).
