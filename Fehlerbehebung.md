# Fehlerbehebung

Zuerst immer einen Blick ins **Log** (Ansicht *Log* in der App, oder `FloppyLauncher.log` im Programmordner). Meldungen
sind nach Schwere eingefärbt und sagen meist genau, warum etwas nicht startet.

## Diskette startet nicht

| Beobachtung | Ursache / Lösung |
|---|---|
| Nichts passiert, Log leer | Der **Motor läuft nicht**. In *Optionen → Floppy Launcher* leuchtet die LED aus. `FloppyLauncher.exe` starten (Autostart im Setup wählen) |
| Log: *Es läuft bereits ein Floppy Launcher (Konsole oder Motor)…* | Ein anderer Launcher hält die Einzelinstanz-Sperre – meist der **Konsolen-Launcher** (`FloppyLauncher.ps1`, ggf. versteckt). Beenden (`Stop-FloppyLauncher.ps1` bzw. Task-Manager: `powershell.exe` mit `FloppyLauncher.ps1`) und den Motor neu starten |
| Log: *abgelehnt*, *gesperrt* | Die `game.txt` verstößt gegen eine Regel, siehe [game.txt-Referenz](game-txt-Referenz) (absoluter Pfad bei `run=`, `..`, `C:\Windows`, falsche Endung, Datei fehlt) |
| Programm startet nicht, App fragt aber | Es ist **neu oder verändert** – im Fenster *Einmal starten* oder *Immer erlauben* wählen |
| Frisch bespielte Diskette startet nicht sofort | Absicht: die App gibt dem Motor kurz Zeit – Diskette neu einlegen oder in der App *Jetzt starten* |
| Steam-Spiel startet nicht | Steam muss installiert und angemeldet sein; ID prüfen (nur Ziffern) |
| Leeres Laufwerk, Windows-Dialog „Datenträger einlegen“ | Nur die Konsole kann so etwas auslösen – die App fragt leere Laufwerke nicht ab |

## Chat

| Problem | Lösung |
|---|---|
| Keine Nachrichten der anderen | Prüfzahl vergleichen (`Raum K7Q-M2P`) – nur bei gleicher Verschlüsselung sind alle im selben Raum. Auf Leerzeichen und Groß-/Kleinschreibung achten |
| „Nicht gesendet“ / stockt online | Der Gratis-Dienst hat Grenzen (ca. 250 Nachrichten/Tag ohne Konto, 30 Verbindungen je IP). In der Schule oder im Netzwerk mit gemeinsamer IP: [ins lokale Netz wechseln](Chat) |
| Wechsel ins lokale Netz klappt nicht | Meist verschiedene Netzwerke (Gäste-WLAN vs. Heimnetz). Die WLAN-Empfehlung im Vorschlag zeigt es. Sonst **Windows-Firewall** erlauben (Ports TCP 45817, UDP 45816) |
| Ich wurde im Offenen Chat gesperrt | Du siehst dann nichts und kannst nichts schreiben – die Sperre läuft ab oder ein Admin hebt sie auf, du bist dann **automatisch** wieder dabei ([Moderation](Offener-Chat-Admin-und-Moderation)) |
| Neue ID gewünscht | Ordner `%LOCALAPPDATA%\FloppyHub\chat\` löschen (App vorher beenden) |

## Update

| Problem | Lösung |
|---|---|
| Kein Update-Hinweis | Die Prüfung läuft beim Start, danach alle 45 Minuten und wenn du das Fenster öffnest; sofort: *Optionen → Nach Updates suchen*. Nur bei per **Setup installierter** App mit Standard-Quelle wird automatisch installiert |
| Automatisches Update scheitert | Meldung im Update-Fenster (Prüfsumme falsch, Netzwerk, Datei zu groß) – *Release-Seite öffnen* und das Setup von Hand ausführen. Nichts wird ohne passende Prüfsumme gestartet |
| Windows warnt beim Setup | Das Setup ist **noch nicht signiert**: *Weitere Informationen → Trotzdem ausführen* |

## App

| Problem | Lösung |
|---|---|
| Fenster zu klein/groß | *Optionen → Darstellung → Größe* |
| Cover fehlen | Internet nötig (nur beim ersten Mal); *Optionen → Bibliothek*: Cover laden, Zwischenspeicher leeren |
| „Steam durchsuchen“ findet Steam nicht oder ein Spiel fehlt | Im Fenster *Steam-Ordner wählen…* (der Ordner mit `steam.exe`). Gefunden werden nur **installierte** Spiele; ein Spiel auf einem abgesteckten Laufwerk erscheint erst, wenn das Laufwerk wieder dran ist – dann erneut suchen ([Bibliothek](Bibliothek-und-Bespielen)) |
| Alles auf Werkseinstellung | App beenden, `%LOCALAPPDATA%\FloppyHub\app.ini` löschen |

## Fehler melden

Bitte im [Issue-Tracker](https://github.com/MaelVW/Floppy/issues) mit: Version (*Über Floppy Hub*), Windows-Version,
was du getan hast, was passierte, und dem relevanten Ausschnitt aus dem Log. **Keine** Chat-Schlüssel und keine
privaten Inhalte anhängen.
