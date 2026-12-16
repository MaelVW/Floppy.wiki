# Häufige Fragen

Die meisten Antworten stehen auch in der App unter *Hilfe → Häufige Fragen*.

## Allgemein

**Wie fange ich an?** Setup installieren, Diskette in `A:` einlegen. Kennt Floppy Hub sie schon, startet sie sofort –
ist sie neu, fragt die App einmal. Mehr: [Erste Schritte](Erste-Schritte).

**Was ist der Unterschied zwischen Motor und App?** Der **Motor** (`FloppyLauncher.exe`) läuft unsichtbar und merkt,
wenn eine Diskette steckt. Die **App** ist das Fenster. Sie unterhalten sich nur über eine kurze, rein lokale
Verbindung (Named Pipe, nur Befehle, nie Pfade).

**Muss die App offen sein, damit Disketten starten?** Nein. Der Motor läuft für sich allein.

**Brauche ich ein echtes Diskettenlaufwerk?** Nein: ein **USB-Stick** oder eine Speicherkarte genügt
([Laufwerke](Laufwerke)) – oder jedes USB-Diskettenlaufwerk, das Windows als `A:` einbindet.

**Ist Floppy Hub kostenlos?** Ja, MIT-Lizenz, Quellcode auf GitHub. Es ist ein privates Freizeitprojekt.

**Läuft es auf Linux/Mac?** Nein, nur Windows 10/11 (64 Bit).

## Disketten und Sicherheit

**Kann eine fremde Diskette Schaden anrichten?** Auf der Diskette steht nur Text. Was gestartet wird, entscheiden
Regeln (kein `C:\Windows`, keine Pfad-Tricks, nur bestimmte Endungen) und die Vertrauensliste (unbekannte oder
veränderte Programme fragen erst). Trotzdem: nur Programme starten lassen, denen du traust.
[Sicherheit und Vertrauensliste](Sicherheit-und-Vertrauensliste)

**Warum fragt die App bei einem Programm, das ich schon oft benutzt habe?** Weil sich die Datei oder die
Argumente geändert haben (Update, ausgetauschte Datei) – die App sagt dazu, warum.

**Wie entferne ich ein Programm aus der Vertrauensliste?** *Optionen → Vertrauensliste*.

**Welche Laufwerke überwacht der Motor?** Immer `A:`, dazu bis zu zwei weitere Wechseldatenträger nach Wahl. Feste
Laufwerke laufen nie von allein los.

## Bibliothek

**Wie trage ich alle meine Steam-Spiele auf einmal ein?** In der Bibliothek auf *Steam durchsuchen…* klicken (ab
Version 3.2). Die App liest die Dateien von Steam, zeigt die installierten Spiele und wählt die neuen vor –
*Hinzufügen* trägt sie ein. Kein Steam-Konto, kein Internet. [Details](Bibliothek-und-Bespielen)

**Warum fehlt ein Spiel beim Steam-Scan?** Gefunden werden nur *installierte* Spiele – nur für sie legt Steam eine
Datei an. Liegt ein Spiel auf einem abgesteckten Laufwerk, steht dieses als „nicht erreichbar“ unter der Liste.
Steam-Laufzeiten wie „Steamworks Common Redistributables“ fehlen absichtlich.

**Kann ich Einträge aus der Bibliothek löschen?** In der App noch nicht. In `library.csv` lässt sich eine Zeile von
Hand entfernen; vor dem Eintragen mit dem Steam-Scan liegt die alte Datei als `library.csv.bak` daneben.

## Chat

**Wie starte ich einen Chat?** Verschlüsselung eintippen (oder von Diskette laden) – wer dieselbe hat, ist im selben
Raum. Zum Ausprobieren: *Offener Chat*. [Chat](Chat)

**Ist der Chat sicher?** Nachrichten sind Ende-zu-Ende verschlüsselt und signiert; der Dienst speichert nichts. Der
*Offene* Chat ist absichtlich öffentlich. [Datenschutz](Datenschutz-und-Datenorte)

**Was heißt „(Admin)“ vor einer ID?** Diese Identität ist Admin des Offenen Chats; die Kennzeichnung ist nicht
fälschbar. [Moderation](Offener-Chat-Admin-und-Moderation)

**Kann ich gesperrt werden?** Im Offenen Chat bei Regelverstößen – ja, zeitweise oder dauerhaft; du bleibst verbunden
und bist bei Ablauf oder Aufhebung automatisch wieder dabei. Private Räume sind nicht betroffen.

**Werden Nachrichten gespeichert?** Nein. Nicht bei dir (Verlauf ist beim Beenden weg), nicht beim Dienst.

**Kann ich im Chat einen eigenen Namen und eine Farbe haben?** Ja, seit Version 3.1: im Chat rechts bei „Deine ID“ auf
*Anpassen…*. Dort stellst du auch einen Ton bei neuen Nachrichten, die Hervorhebung von Erwähnungen und die
Schriftgröße ein. [Chat anpassen](Chat)

## Erweiterungen

**Was ist der neue Reiter, den ich nicht kenne?** Eine über [Elios](https://github.com/MaelVW/Floppy/blob/main/docs/modding.md)
installierte Erweiterung (ab Version 3.3). Sie liefert nie Code, nur Text/JSON für ihren eigenen Reiter.

**Wie baue ich selbst eine Erweiterung?** Anleitung mit Beispiel in `docs/modding.md` im Repository.

## Updates

**Wie aktualisiere ich?** Die App meldet sich selbst; *Jetzt aktualisieren* lädt das Setup, prüft die Prüfsumme,
installiert und startet Floppy Hub neu. Einstellungen und Bibliothek bleiben. [Installation und Update](Installation-und-Update)

**Ich habe eine alte Version (vor 2.0.0-beta.6).** Einmal das Setup von Hand ausführen; ab dann geht es automatisch.

**Warum Version 3, nicht 2.1?** Nach sechs Betas (2.0.0-beta.1 bis beta.6) ist 3.0.0 der erste richtige Release.
[Versionen](Versionen)

## Sonstiges

**Wie schließe ich Floppy Hub sofort?** Unter *Optionen → Sofort beenden* eine Tastenkombination festlegen (zum Beispiel
Strg+F12, ab Version 3.1). Sie schließt die App ohne Rückfrage, solange das Fenster im Vordergrund ist; Alt+F4 lässt sich
dafür nicht wählen. Der Motor läuft weiter. [Sofort beenden](Die-App-im-Ueberblick)

**Kann ich eigene Minispiel-Level bauen und teilen?** Ja, mit dem Level-Editor; als Textdatei oder auf Diskette.
[Minispiel](Minispiel-Diskettenlager)

**Wo melde ich Fehler, stelle ich Fragen oder äußere Wünsche?** Fehler als [Issue](https://github.com/MaelVW/Floppy/issues),
Fragen und Ideen in den [Diskussionen](https://github.com/MaelVW/Floppy/discussions) – siehe [Mitmachen](Mitmachen).
