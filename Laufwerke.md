# Laufwerke

## Die Laufwerke-Ansicht

Zeigt alle **Wechseldatenträger**, gruppiert nach Art:

- Disketten (3,5″ und 5,25″, mit erkanntem Format)
- USB-Sticks
- Speicherkarten (SD, microSD, MMC)
- Externe Festplatten und SSDs (Windows meldet sie als „fest“, der Anschluss verrät sie)
- CD, DVD, Blu-ray, Audio-CD und virtuelle Laufwerke (ISO-Dateien)
- optional auch interne Festplatten und Netzlaufwerke (Häkchen „Interne Laufwerke zeigen“)

Zu jedem Laufwerk gibt es Details wie in den Eigenschaften von Windows XP: Art und Format, **Anschluss** (USB, SATA, SD, …),
**Gerät** (Hersteller, Modell, Revision), Dateisystem, Clustergröße, Seriennummer, belegter/freier Platz mit Kuchendiagramm,
und einen Knopf zum Öffnen im Explorer. Ein leeres Diskettenlaufwerk wird dabei nicht angesprochen (kein
„Datenträger einlegen“-Dialog).

Die Ansicht **liest nur** – sie startet nichts. Was der Motor überwacht, steht im nächsten Abschnitt.

## Was der Motor überwacht

- **Immer Diskette `A:`** (einstellbar mit `[drive] letter`).
- **Zusätzlich bis zu zwei Wechseldatenträger**, die du in den *Optionen* auswählst – gedacht für alle, die kein echtes
  Diskettenlaufwerk haben und stattdessen einen **USB-Stick** oder eine Speicherkarte benutzen wollen. Zusammen also
  höchstens **drei** Laufwerke.

So richtest du ein zusätzliches Laufwerk ein:

1. Stick einstecken.
2. *Optionen → Zusätzliche Laufwerke*: unter „Laufwerk 1“ (und ggf. „Laufwerk 2“) den Laufwerksbuchstaben wählen.
   Angeboten werden nur **Wechseldatenträger** – feste Laufwerke wie `C:` gibt es dort nicht.
3. **Den Floppy Launcher neu starten** (Motor beenden und wieder starten oder abmelden/anmelden). Die Auswahl wird beim
   Start des Motors gelesen.
4. Auf dem Stick eine `game.txt` ablegen, z. B. `id=220` für ein Steam-Spiel ([game.txt-Referenz](game-txt-Referenz)) – ab
   jetzt startet er wie eine Diskette. *Bespielen* schreibt zurzeit nur auf `A:`; für den Stick die Datei von Hand ablegen
   (Vorlagen liegen im Ordner `beispiele` der Installation).

Die Auswahl steht in der `FloppyLauncher.ini`:

```ini
[drive]
letter = A:
extra_letters = E:, F:
```

Regeln dazu:

- Höchstens zwei zusätzliche Buchstaben; doppelte oder der Hauptbuchstabe werden ignoriert.
- Für die zusätzlichen Laufwerke gelten **dieselben Sicherheitsregeln** wie für eine Diskette (Vertrauensliste,
  gesperrte Ordner).
- Die **Konsolen-Variante** bleibt bei `A:` – `extra_letters` kennt nur der Motor der App.
- Rückfragen („Programm starten?“) werden ausgewertet, indem die App alle überwachten Laufwerke durchsieht.
- Die restlichen Ansichten der App (Diskette, Bespielen, Chat, Minispiel) beziehen sich weiter auf das **Hauptlaufwerk**
  `A:`; auf einem Stick wird also nur der automatische Start unterstützt. Zum Beschreiben eines Sticks die Datei von
  Hand ablegen oder die `game.txt` vorher auf einer Diskette in `A:` erzeugen und kopieren.

Wie oft der Motor nachsieht: `poll_seconds` (Vorgabe 3 Sekunden).
