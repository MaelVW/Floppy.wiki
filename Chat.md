# Chat

Der Chat ist ein kleiner, **verschlüsselter Raum** für Leute mit Floppy Hub – zum Reden, für die
[Rangliste](Minispiel-Diskettenlager) und für [Schach](Schach). **Nichts wird gespeichert:** kein Verlauf, keine
Server-Historie. Schließt du das Fenster oder beendest die App, ist der Verlauf weg.

## Einen Raum betreten

Es gibt drei Wege:

1. **Eigene Verschlüsselung eintippen** (mindestens 6, höchstens 200 Zeichen). Wer **dieselbe** eingibt, landet im
   **selben Raum**; alle anderen sehen nur Datensalat. *Neue Verschlüsselung…* würfelt eine gut abtippbare Verschlüsselung
   wie `K7QM-P2XD-9HVT-R4WN-C3JA`. Kurze oder leichte Verschlüsselungen (nur Ziffern, …) warnt die App – verbieten
   tut sie sie nicht.
2. **Von Datenträger laden…:** eine Textdatei `chat-key.txt` auf Diskette/USB-Stick enthält die Verschlüsselung; mit
   *Auf Datenträger speichern…* schreibt man sie dorthin. So lässt sich ein Raum *physisch* verschenken. Der Motor beachtet die Datei nicht – die Diskette startet beim Einlegen
   nichts Besonderes.
3. **Offener Chat:** ein dauerhafter Raum mit **öffentlich bekannter** Verschlüsselung zum Reinschnuppern.
   Jeder mit Floppy Hub kann mitlesen. Es gelten Regeln, ein Admin kann sperren –
   [Offener Chat, Admin und Moderation](Offener-Chat-Admin-und-Moderation).

Neben dem Eingabefeld zeigt eine kurze **Prüfzahl** (z. B. `K7Q-M2P`), ob alle denselben Raum haben – stimmt sie bei
allen überein, ist es derselbe.

## Wege der Nachrichten

| Weg | Wie | Wann sinnvoll |
|---|---|---|
| **Online** | über den Gratis-Dienst [ntfy.sh](https://ntfy.sh) (Open Source) | überall, braucht Internet |
| **Lokales Netz** | direkt von PC zu PC (TCP, Suche per UDP-Broadcast), ohne Dienst | LAN-Party, Schule, zu Hause |

Im Raum auf **Ins lokale Netz** klicken: die anderen sehen einen Vorschlag samt WLAN-Empfehlung und können zustimmen
oder ablehnen. **Alle müssen im selben Netzwerk sein.** Im lokalen Netz werden nur **private Adressen** (10.x,
172.16–31.x, 192.168.x, …) angesprochen, nie Adressen im Internet. Die Windows-Firewall fragt beim ersten Mal einmal.

Der Dienst ntfy speichert nichts (`Cache: no`) und leitet nichts an Google weiter; er hat aber Grenzen (Stand
2026-09): 4096 Bytes je Nachricht, ohne Konto ca. 250 Nachrichten pro Tag, 30 offene Verbindungen pro IP-Adresse – eine
Schule mit gemeinsamer IP kann daran stoßen. Dann hilft das lokale Netz.

## Identität, ID und Kontakte

- Beim ersten Chat erzeugt die App eine **Chat-Identität** (Schlüsselpaar ECDSA P-256). Die **ID** ist eine
  12-stellige Nummer, berechnet aus dem öffentlichen Schlüssel – sie bleibt über Neustarts gleich und lässt sich
  nicht fälschen. Der **Fingerabdruck** (SHA-256 des öffentlichen Schlüssels, 64 Hex-Zeichen) identifiziert eindeutig.
- Der private Schlüssel liegt mit **Windows-Datenschutz (DPAPI)** verschlüsselt unter
  `%LOCALAPPDATA%\FloppyHub\chat\`; auf einem anderen Windows-Konto ist er wertlos.
- Im Mitgliederbereich auf einen Namen klicken → **Als Kontakt speichern**. Bis zu 200 Kontakte mit eigenem Namen
  (höchstens 24 Zeichen) liegen lokal; sie erscheinen im Raum, wo ihre ID sichtbar ist.
- Eine Nachricht ist immer **signiert** – man sieht, dass sie wirklich von dieser ID stammt.

## Rangliste

Wer das [Minispiel](Minispiel-Diskettenlager) spielt, kann seine besten Ergebnisse im Raum teilen. Die Rangliste
vergleicht über die **Level-ID** (aus dem Inhalt des Levels berechnet), sodass auch eigene Level zählen, sobald zwei
Leute dasselbe haben. Gemeinsame Level stehen oben; Platz 1 in einem gemeinsamen Level zählt als Sieg. Sie lebt nur im
Speicher, wie der Chat selbst.

## Schach

In der Mitgliederliste eine Person wählen → herausfordern. Mehr unter [Schach](Schach).

## Technik (kurz)

Frames sind höchstens 3072 Bytes, AES-256-GCM-verschlüsselt und signiert. Wer Genaueres
wissen will: [Entwickler: Chat-Protokoll](Entwickler-Chat-Protokoll). Sicherheit allgemein: [Sicherheit und Vertrauensliste](Sicherheit-und-Vertrauensliste).
