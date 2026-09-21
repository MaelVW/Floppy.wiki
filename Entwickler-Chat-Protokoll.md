# Entwickler: Chat-Protokoll

Der Chat hat keinen eigenen Server. Als Transport dienen der Gratis-Dienst ntfy.sh (Pub/Sub über HTTPS) oder direkte
TCP-Verbindungen im lokalen Netz. Der Code liegt in `app/src/Floppy.Core/Chat`.

## Raum-Schlüssel (`ChatRoomKey`)

Aus der eingetippten Verschlüsselung (Unicode-normalisiert, getrimmt, 6–200 Zeichen):

1. `PBKDF2-SHA256`, 200 000 Runden → Hauptschlüssel (bewusst langsam, nicht im UI-Thread).
2. `HKDF` mit getrennten Kontexten für: **AES-Schlüssel** (256 Bit), **Themenname** beim Dienst
   (`floppyhub-` + 32 Zeichen), **Raum-Kennung** (in Unterschriften), **Suchschlüssel** im LAN (HMAC) und die kurze
   **Prüfzahl** (`K7Q-M2P`).

Der **Offene Chat** nutzt eine feste, öffentliche Verschlüsselung (`ChatRoomKey.OpenSecret`), gilt also für alle.

## Identität (`ChatIdentity`)

- ECDSA P-256; privater Schlüssel per **DPAPI** verschlüsselt in `chat\identity.bin`.
- **Fingerabdruck** = SHA-256 des öffentlichen Schlüssels (64 Hex-Zeichen), eindeutig.
- **ID** = 12 Ziffern aus dem Fingerabdruck – **nicht kollisionsfest** und daher nie Grundlage von Berechtigungen.
  Berechtigungen (Admin, Sperren) hängen immer am vollen Fingerabdruck.

## Frame (`ChatFrame`)

```
"FH" 01 | Nonce (12) | AES-256-GCM( len(pk) | pk | len(sig) | sig | JSON ) | Tag (16)
```

- Die **Signatur** deckt *Raum-Kennung + JSON* ab: Nachrichten lassen sich weder verändern noch in einen anderen Raum
  kopieren.
- Höchstens **3072 Bytes**, damit die Base64-Form in eine ntfy-Nachricht (4096 Bytes) passt.
- `TryOpen` gibt bei allem Falschen (falscher Raum, verändert, kein Frame, zu groß) einfach `false` zurück.
- Der JSON-Inhalt (`ChatPayload`) hat kurze Feldnamen (`k`, `i`, `t`, `x`, …), weil jedes Byte zählt. Jede Nachricht trägt
  eine zufällige **ID** (Duplikat-Erkennung) und die **Sendezeit**.

## Nachrichtenarten (`ChatKinds`)

| Art | Bedeutung |
|---|---|
| `join` / `here` / `leave` | Raum betreten (alle antworten mit `here`), Lebenszeichen im LAN, verlassen |
| `text` | Chat-Text (höchstens 500 Zeichen) |
| `propose` / `vote` / `switched` / `cancel` | Wechsel ins lokale Netz: Vorschlag (mit Adressen, WLAN-Name), Abstimmung, Vollzug, Abbruch |
| `scoreq` / `scores` | Rangliste anfordern / eigene besten Ergebnisse senden (bis zu 40) |
| `chessoffer` / `chessaccept` / `chessdecline` / `chessmove` / `chessresign` | Schach: Herausforderung, Annahme, Ablehnung, Halbzug (`e2e4`), Aufgabe |
| `ban` / `unban` / `banlist` / `bancheck` | Moderation, siehe unten |

## Profil: Anzeigename und Farbe (ab 3.1)

`join`, `here` und `text` tragen optional zwei Felder des Absenders mit (`ChatPayload.Alias`, `ChatPayload.Color`):

| Feld | Bedeutung |
|---|---|
| `a` | Anzeigename. Höchstens 32 Zeichen im Frame und keine Steuerzeichen – sonst ist die **ganze Nachricht** ungültig (`IsWellFormed`) |
| `c` | Namensfarbe 1 bis 8; fehlt = automatisch |

- **Der Empfänger prüft immer selbst** (`ChatProfile.Clean`): höchstens 20 Zeichen; nur Buchstaben, Ziffern und
  ` -_.'!?+*~`; mindestens ein Buchstabe oder eine Ziffer; keine Klammern, Emojis, unsichtbaren oder kombinierenden
  Zeichen. Namen, die `admin`, `moderator`, `system` oder `floppyhub` enthalten (Leer- und Satzzeichen weggelassen,
  ohne Groß-/Kleinschreibung), übernimmt er nur von Admins (`_isAdmin(Fingerabdruck)`). Ein ungültiger Name wird nicht
  übernommen, die Nachricht selbst bleibt gültig; die Farbe wird auf 1–8 begrenzt, sonst 0.
- **Ältere Clients** ignorieren die Felder (unbekannte JSON-Felder werden übersprungen). Eine Nachricht *ohne* die Felder
  setzt das Profil des Absenders zurück – „ohne Profil“ ist ein gültiger Zustand.
- **Umbenennen im laufenden Chat:** `ChatSession.SetProfile` schickt sofort ein `here` mit den neuen Angaben. Weil auch
  jeder `text` das Profil trägt, holen die anderen einen verpassten Beitritt automatisch nach.
- **Nur im Speicher:** `ChatSession.ProfileOf(Fingerabdruck)` liefert das zuletzt bekannte Profil, auch nachdem jemand den
  Raum verlassen hat (alte Zeilen behalten ihren Namen). Höchstens `4 × MaxMembers` Einträge.
- **Nie Grundlage von Rechten.** Admin, Sperren und Kontakte hängen am Fingerabdruck. Im Chat steht zum Anzeigenamen die
  ID-Endung (`ChatProfile.IdTag`, vier Ziffern) – nur ein Hinweis, keine Sicherheit. Ein gespeicherter Kontakt zeigt
  seinen eigenen Namen ohne Endung und geht vor (`ChatService.NameOf`).
- Für Oberflächen gibt es das Ereignis `ChatSession.LineAdded` (neue Zeile im UI-Thread); darauf baut die Benachrichtigung
  auf (`ChatProfile.Mentions`, `ChatProfile.ShouldNotify`).

## Moderation im Offenen Chat

- **Admin-Status:** `ChatAdmins.IsAdmin(fingerprint)` – Liste fester Fingerabdrücke im Programm. Nur Nachrichten, deren
  *Signatur-Fingerabdruck* Admin ist, werden als `ban`/`unban`/`banlist` akzeptiert.
- **`ban`:** `ChatBanEntry { f: Fingerabdruck, i: ID, u: Ende (Unix-ms, 0 = dauerhaft), t: Entscheidungszeit, r: Grund (≤ 60) }`.
- **Bei Widerspruch gewinnt die neueste Entscheidung** (`t`), nicht die zuletzt *empfangene*.
- **Nur im Offenen Chat:** in privaten Räumen werden Sperr-Nachrichten ignoriert.
- **`banlist`:** ein online erreichbarer Admin sendet die aktiven Sperren (höchstens 6 je Nachricht, die neuesten
  zuerst), kurz nachdem jemand den Raum betritt (gebündelt, mit zufälliger Verzögerung von 1,5–4 s) – so kennen auch
  Neue sie, denn Nachrichten werden nirgends aufbewahrt. Nur online: im lokalen Netz gibt es keinen Offenen Chat.
- **Gesperrter Client bleibt verbunden** (`IsBanned`, `SelfBan`): er zeigt und sendet nichts außer `bancheck` und
  `leave`. `bancheck` geht sofort und dann alle 5 Minuten stumm an den Raum. Ein **Admin antwortet**: ist die Sperre
  aufgehoben, mit `unban`, gilt sie noch, mit einem erneuten `ban`. Unbekannte Fingerabdrücke beantwortet er nicht
  (kein Speicher für Fremde), je Fingerabdruck höchstens alle 30 s. Zeitlich begrenzte Sperren laufen clientseitig ab.
  So erfährt der Gesperrte Aufhebungen auch, wenn er beim Aufheben nicht im Raum war
  (Issue [#5](https://github.com/MaelVW/Floppy/issues/5)).
- **Ehrlicher Client:** Ein modifizierter Client kann Sperren ignorieren – Sperren schützen nur vor normalen Clients,
  nicht vor Absicht. Wer sich eine neue Identität erzeugt, ist ungesperrt.
- Persistenz: `chat\bans.txt` (Tab-getrennt); Grabsteine aufgehobener Sperren werden nach 30 Tagen bereinigt.

## Lokales Netz (`LanTransport`)

- Jeder lauscht auf **TCP 45817** (Ausweich-Ports möglich) und sucht per **UDP-Broadcast auf 45816**.
- Suche und Handschlag mit einem eigenen HMAC-Schlüssel gesichert (Fremde erfahren nicht, welcher Raum gesucht wird,
  und können keine falschen Peer-Listen schicken).
- Verbunden wird nur mit **privaten Adressen** (10.x, 172.16–31.x, 192.168.x, …), nie mit Internetadressen.
- Nachrichten werden an alle weitergereicht, die sie noch nicht haben; höchstens 16 Peers; Nachrichten bis 64 KiB.

## ntfy-Transport (`NtfyTransport`)

- Senden `POST /<thema>`, Empfangen als JSON-Stream (`GET /<thema>/json`).
- Jede Nachricht mit `Cache: no` (nichts wird gespeichert) und `Firebase: no` (keine Weiterleitung an Google).
- Limits von ntfy.sh (Stand 2026-09): 4096 Bytes pro Nachricht, ca. 250 Nachrichten pro Tag ohne Konto, 30 offene
  Verbindungen pro IP. Eigener Server: `[chat] server` in `app.ini` ([Konfiguration](Konfiguration)).

## Tests

`ChatTests`, `ChatTransportTests` und `ChatModerationTests` laufen mit `InMemoryChatNetwork` und künstlicher Uhr – ohne
Netz. Gefälschte oder beschädigte Frames, JSON mit `null`-Werten und Grenzfälle der Sperr-Logik sind abgedeckt.
