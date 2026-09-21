# Offener Chat, Admin und Moderation

## Der Offene Chat

Ein dauerhafter Raum mit **öffentlich bekannter Verschlüsselung**, gedacht zum Reinschnuppern: kein Schlüssel nötig,
jeder mit Floppy Hub landet im selben Raum. Deshalb kann **jeder mitlesen** – für Privates eine
[eigene Verschlüsselung](Chat) verwenden.

Im Offenen Chat gelten Regeln: keine beleidigenden, rassistischen oder anstößigen Inhalte.

## Admins

Ein **Admin** ist eine Chat-Identität, deren Fingerabdruck fest in Floppy Hub hinterlegt ist. Sie wird im Chat mit
**`(Admin)`** vor der ID gekennzeichnet. Die Kennzeichnung lässt sich **nicht fälschen**: jede Nachricht ist mit dem
privaten Schlüssel der Identität signiert, und der Admin-Status hängt am vollständigen Fingerabdruck (nicht an der
12-stelligen ID oder dem Namen).

Admins können nur **im Offenen Chat** wirken – private Räume sind nicht betroffen.

Seit 3.1 kann sich jeder einen **Anzeigenamen** geben ([Chat anpassen](Chat)). Namen wie „Admin“, „Moderator“, „System“
oder „Floppy Hub“ sind für alle anderen gesperrt, damit niemand so tut, als gehöre er dazu; Admins dürfen sie tragen.

## Sperren

Ein Admin kann ein Mitglied **sperren**:

- Dauer: **1 Stunde**, **24 Stunden**, **7 Tage** oder **dauerhaft**;
- optional mit **Grund** (höchstens 60 Zeichen);
- Bisherige Nachrichten der Person werden ausgeblendet, ihre Rangliste-Einträge entfernt.

Eine Sperre ist eine **signierte Nachricht** des Admins. Alle Clients ab Version 3 prüfen Signatur und Admin-Status
selbst; es gibt keinen zentralen Server, der Sperren vergibt. Bei mehreren Entscheidungen zur selben ID gilt die
**zuletzt getroffene** (Zeitstempel).

Der Admin sieht unter **Moderation** alle aktiven Sperren (ID, Grund, bis wann) und kann sie **aufheben** – dazu muss
er im Offenen Chat online sein, damit alle es erfahren.

### Was die gesperrte Person erlebt

Sie bleibt **verbunden, aber stumm**: sie sieht nichts Neues und kann nichts schreiben; ein Hinweis erklärt den Grund.
Der Chat prüft im Hintergrund (etwa alle 5 Minuten), ob die Sperre noch gilt. Sobald sie **abläuft** oder der Admin sie
**aufhebt**, ist die Person **automatisch wieder dabei** – sie muss nichts tun. (Diese Verbindungs-Variante ist die
Lösung für Issue [#5](https://github.com/MaelVW/Floppy/issues/5): früher musste man nach dem Aufheben neu beitreten.)

### Grenzen

- Die Sperre hängt an der **ID**. Wer sich eine neue Identität anlegt, kommt wieder hinein – es gibt keine
  Konten, also keine Möglichkeit, das zu verhindern. Sie soll Störungen bremsen, nicht Menschen dauerhaft aussperren.
- Bei Verstößen bitte trotzdem **melden** (ID nennen), damit ein Admin eingreifen kann.
- Sperren werden lokal in `%LOCALAPPDATA%\FloppyHub\chat\bans.txt` gemerkt (Tab-getrennter Text), damit sie einen
  Neustart überstehen; abgelaufene und aufgehobene Einträge verschwinden nach 30 Tagen.

## Technik

Nachrichtenarten: `ban`, `unban`, `banlist` (Synchronisation für neu Hinzukommende, bis zu 6 Einträge je Nachricht) und
`bancheck` (Anfrage einer gesperrten Person). Alle stehen in [Entwickler: Chat-Protokoll](Entwickler-Chat-Protokoll).
