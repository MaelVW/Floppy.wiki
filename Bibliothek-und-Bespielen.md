# Bibliothek und Bespielen

## Die Bibliothek

Die Bibliothek ist ein **Katalog deiner Disketten** – damit du auf einen Blick siehst, welche Diskette welches Spiel
enthält, und Einträge schnell auf eine (neue) Diskette schreiben kannst.

- **Einträge:** Name, Art (Steam-Spiel, Programm auf dem PC, Programm auf der Diskette, Hub-Diskette, Minispiel),
  Wert (Steam-ID bzw. Pfad), Datum, Notiz.
- **Steam-Spiele automatisch eintragen** (ab 3.2): Knopf *Steam durchsuchen…* – die App liest deine installierten
  Steam-Spiele ein und trägt sie auf einmal ein, siehe [unten](#steam-spiele-automatisch-eintragen).
- **Cover:** Für Steam-Spiele lädt die App das Titelbild beim ersten Mal von Steam (Internet nötig) und legt es
  lokal ab (`%LOCALAPPDATA%\FloppyHub\covers`) – danach geht es auch offline. Abschaltbar unter *Optionen → Bibliothek*.
- **Speicherort:** `library.csv` im Programmordner – oder unter `%LOCALAPPDATA%\FloppyHub`, wenn der Programmordner
  schreibgeschützt ist (z. B. Installation nach `C:\Program Files`).
- **Dateiformat:** CSV mit den Spalten `Label`, `Kind`, `Value`, `Added`, `Notes` (`Kind` ist `steam`, `run`,
  `pcrun`, `hub` oder `game`). Konsole und App teilen sich dieselbe Datei; sie lässt sich mit Excel oder einem Texteditor bearbeiten.

## Steam-Spiele automatisch eintragen

*Ab Version 3.2.* Statt jedes Steam-Spiel einzeln einzutragen, lässt du die App deine **installierten Steam-Spiele
suchen**: in der Bibliothek auf **Steam durchsuchen…** klicken.

**Was die App liest:** nur die Dateien, die Steam selbst anlegt – `steamapps\libraryfolders.vdf` (welche
Bibliotheksordner es gibt, auch auf anderen Laufwerken) und je installiertem Spiel eine
`steamapps\appmanifest_<AppID>.acf` (Name, Steam-ID, Größe, Zustand). Kein Steam-Konto, kein Internet; Steam wird weder
verändert noch gestartet und darf dabei ruhig laufen.

**Wo die App Steam findet:** über die Angaben, die Steam selbst in der Registrierung ablegt, sonst in den üblichen
Ordnern (`C:\Program Files (x86)\Steam`). Findet sie Steam nicht, wählst du im Fenster mit **Steam-Ordner wählen…** den
Ordner mit `steam.exe`; er wird gemerkt (`[library] steam_path` in `app.ini`, siehe [Konfiguration](Konfiguration)).

**Das Fenster** zeigt alle gefundenen Spiele mit Größe und Status, neue zuerst, jeweils nach Namen sortiert:

| Status | Bedeutung |
|---|---|
| **neu** (Haken gesetzt) | installiert, aber noch nicht in der Bibliothek – vorausgewählt |
| **wird noch geladen** (kein Haken) | Steam lädt das Spiel noch oder aktualisiert es gerade – nicht vorausgewählt, aber wählbar |
| **schon in der Bibliothek** (abgeblendet) | dieselbe Steam-ID steht schon drin – auch wenn dort ein Store-Link statt der Zahl eingetragen ist |

Haken setzt oder nimmt man per Klick, Doppelklick oder Enter; **Alle** und **Keine** schalten die ganze Liste um.
**Hinzufügen (n)** trägt die angehakten Spiele auf einmal ein. Unter der Liste steht, welche Ordner durchsucht wurden,
welche nicht erreichbar waren (zum Beispiel eine abgesteckte Festplatte) und wie viele Steam-Laufzeiten ausgelassen wurden.

**Was beim Hinzufügen passiert**

- Es werden nur **fehlende** Spiele angehängt. Bestehende Einträge – auch mit selbst geändertem Namen oder eigener
  Notiz – bleiben, wie sie sind.
- Neue Einträge haben die Art *Steam-Spiel*, als Wert die Steam-ID, das heutige Datum und die Notiz `via Steam-Scan`.
- Die Datei wird dafür frisch gelesen, vor dem Schreiben als **`library.csv.bak`** gesichert (eine ältere Sicherung wird
  ersetzt) und dann so geschrieben, dass ein Abbruch mittendrin die alte Datei heil lässt.
- Gestartet werden die Spiele wie immer über `steam://rungameid/<ID>`, die Cover kommen wie gewohnt beim Anklicken.

**Was es nicht gibt**

- **Spiele, die du nur besitzt, aber nicht installiert hast:** Für sie legt Steam keine Dateien an. Sie zu finden ginge
  nur über eine Steam-Anmeldung oder einen Web-API-Schlüssel – das macht Floppy Hub bewusst nicht.
- **Steam-Laufzeiten** wie „Steamworks Common Redistributables“ werden ausgelassen, sie sind keine Spiele.
- **Einen stillen Abgleich beim Start:** Die Suche läuft nur auf deinen Klick.
- **Löschen von Einträgen** in der App – noch nicht; Zeilen lassen sich in `library.csv` von Hand entfernen.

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
