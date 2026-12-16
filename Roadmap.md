# Roadmap

Ein Ausblick, was als Nächstes kommt. Die Roadmap ist **keine feste Zusage**: Reihenfolge und Zeitpunkte können sich
ändern. Was schon fertig ist, steht unter [Versionen](Versionen); einzelne Aufgaben und Fehler stehen in den
[Issues](https://github.com/MaelVW/Floppy/issues).

*Stand: 16. Dezember 2026 (nach Version 3.3.0)*

## Überblick

| Thema | Status | Arbeitszweig im Repository |
|---|---|---|
| Handy-Port für den Chat | geplant | `Handy-Port` |
| Download-Webseite | geplant | – |
| Fehlerbehebungen und neue Features | laufend | `Feature-Erweiterungen`, `Chat`, `Admin` |
| Rebranding der App | angekündigt | – |

**Status:** *geplant* = wir wollen es, Einzelheiten sind noch offen · *laufend* = wird fortlaufend gemacht ·
*angekündigt* = die Entscheidung ist gefallen, die Umsetzung folgt.

---

## 1. Handy-Port für den Chat

**Ziel:** Der Chat soll sich auch **auf dem Handy** nutzen lassen – als eigene **Handy-App**.

Der Chat ist der Teil von Floppy Hub, der nicht an eine Diskette oder ein Laufwerk gebunden ist, und passt deshalb gut
aufs Handy. Gedacht ist, dass PC und Handy im **selben Raum** landen, wenn beide dieselbe Verschlüsselung eingeben
([Chat](Chat)), und dass die Nachrichten weiterhin Ende-zu-Ende verschlüsselt und signiert bleiben
([Sicherheit](Sicherheit-und-Vertrauensliste)).

**Noch offen:**

- Plattform: Android, iOS oder beides?
- Technische Umsetzung: eigene App oder Web-App?
- Identität: bekommt das Handy eine eigene ID, oder lässt sich die ID vom PC mitnehmen?
- Was kommt mit: Schach, Rangliste, Benachrichtigungen?

**Arbeitszweig:** `Handy-Port` · **Für Entwickler:** Das Protokoll ist offen dokumentiert –
[Entwickler: Chat-Protokoll](Entwickler-Chat-Protokoll).

---

## 2. Download-Webseite

**Ziel:** Eine **eigene Webseite**, über die man Floppy Hub herunterladen kann – ohne Umweg über GitHub. Sie soll auch
für **weitere Downloads** da sein, die wir (das Team) anbieten.

GitHub ist für Entwickler gemacht; eine eigene Seite ist für alle einfacher zu finden und zu verstehen.

**Denkbar** (Ideen, noch nicht entschieden):

- die aktuelle Version mit Prüfsumme und kurzer Installationsanleitung,
- frühere Versionen,
- weitere Downloads aus dem Team.

**Wichtig:** Das automatische Update lädt aus Sicherheitsgründen bisher **nur** von den offiziellen GitHub-Releases und
prüft die Prüfsumme ([Entwickler: Release und Update](Entwickler-Release-und-Update)). Ein weiterer Download-Ort kommt
dort erst hinein, wenn er sich genauso sicher prüfen lässt.

Adresse und Termin stehen noch nicht fest; sie werden hier bekanntgegeben.

---

## 3. Fehlerbehebungen und neue Features

**Laufend:** Fehler werden behoben und die Software wird erweitert – Version für Version, nachzulesen unter
[Versionen](Versionen). Einen Fehler gefunden oder einen Wunsch? → [Fehlerbehebung](Fehlerbehebung),
[Mitmachen](Mitmachen) und die [Issues](https://github.com/MaelVW/Floppy/issues).

**Zuletzt fertig (Version 3.3):** [Erweiterungen für Elios](https://github.com/MaelVW/Floppy/blob/main/docs/modding.md) –
installierte Erweiterungen bekommen einen eigenen Reiter. **Davor (Version 3.2):**
[Steam-Spiele automatisch eintragen](Bibliothek-und-Bespielen). **Noch davor (Version 3.1):** [Chat anpassen](Chat)
(Name, Farbe, Ton, Erwähnungen, Schriftgröße) und [Sofort beenden](Die-App-im-Ueberblick) per Tastenkombination.

**Arbeitszweige im Repository**, jeweils zu einem Thema:

| Zweig | Thema |
|---|---|
| `Chat` | Weiterentwicklung des Chats |
| `Admin` | Admin- und Moderationsfunktionen |
| `Feature-Erweiterungen` | neue Funktionen der Software |
| `Handy-Port` | Chat auf dem Handy (siehe oben) |

**Ideen für neue Features** (Auswahl, ohne Reihenfolge):

- **Code-Duell:** eine Bot-Arena als Minispiel – die Arena gemeinsam bauen, dann heimlich je einen Bot programmieren
  (per Block-Editor oder als eigenes Programm) und gegeneinander antreten lassen.
- **Mehr Admin-Funktionen:** zum Beispiel Rechte an weitere IDs vergeben ([Moderation](Offener-Chat-Admin-und-Moderation)).
- **Signiertes Setup:** weniger Windows-Warnungen beim Installieren ([Sicherheit](Sicherheit-und-Vertrauensliste)).
- **Eigene Grafiken:** noch mehr handgemachte Pixel-Art für die App.

---

## 4. Rebranding der App

**Angekündigt:** Floppy Hub wird mit der Zeit **mehr als nur der Floppy Launcher** – also mehr als das Programm, das die
Diskette überwacht und startet. Deshalb steht in den **nächsten Wochen bis Monaten** ein **Rebranding der App** an;
dabei kann sich auch der Name ändern.

**Bis dahin ändert sich nichts:** Name, Setup und Updates bleiben wie gewohnt.

Einzelheiten – zum Beispiel ein neuer Name und was das für Setup, Ordner und Updates bedeutet – geben wir **rechtzeitig
vorher** hier und in den Release-Notes bekannt.

---

Ideen und Wünsche zur Roadmap gern als [Issue](https://github.com/MaelVW/Floppy/issues) einreichen.
