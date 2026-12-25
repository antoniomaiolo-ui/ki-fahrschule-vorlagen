# KI-Fahrschule: Vorlagen und Claude-Skills für den KMU-Alltag

Dreizehn Claude-Skills, fertige Prompts und Checklisten auf Deutsch. Kostenlos und sofort einsetzbar.
Von Antonio Maiolo, [KI-Fahrschule](https://kifahrschule.ch).

**Inhalt:** [Stichwort aus dem Reel](#dein-stichwort-aus-dem-reel) · [Ablauf](#so-läuft-es-ab-von-der-idee-zur-anfrage) · [Alle Skills](#alle-skills) · [Einrichten](#einrichten) · [Kurse](#selbst-anwenden-statt-nur-lesen) · [Regeln](#sicher-arbeiten) · [Fragen](#häufige-fragen)

## Dein Stichwort aus dem Reel

| Stichwort | Das bekommst du |
| --- | --- |
| **INSTA** | [Claude als Instagram-Team einrichten](anleitungen/instagram-mit-claude.md) |
| **AMPEL** | [KI-Datenampel fürs Team (PDF)](vorlagen/ki-datenampel.pdf) |
| **KALENDER** | [Kalender-Check (PDF)](vorlagen/kalender-check.pdf) |
| **ANALYSE** | [Prompt: Reels deiner Branche auswerten](vorlagen/reel-analyse.md) |
| **MODELL** | [Welches Claude-Modell für welche Aufgabe?](vorlagen/modell-uebersicht.md) |
| **OFFERTE** | [Prompt: Anfragen auf fehlende Angaben prüfen](vorlagen/offerten-check.md) |
| **PROMPT** | [Vier Zeilen statt Wunschzettel](vorlagen/vier-zeilen-prompt.md) |

## So läuft es ab: von der Idee zur Anfrage

```mermaid
flowchart TD
    A["1. Profil klären"] --> B["2. Reels der Branche auswerten"]
    B --> C["3. Woche planen"]
    C --> D["4. Skript schreiben"]
    D --> E["5. Text schreiben"]
    E --> F["Du prüfst und postest"]
    F --> G["6. Antworten entwerfen"]
    G --> H["7. Zahlen auswerten"]
    H --> C
```

| Schritt | Skill | Ergebnis | Wie oft |
| --- | --- | --- | --- |
| 1 | `instagram-profil` | Bio, Link und angeheftete Beiträge | einmal, danach pro Quartal |
| 2 | `reel-analyse` | Muster und fünf eigene Ideen | einmal pro Monat |
| 3 | `instagram-wochenplan` | realistischer Plan mit Themen | jede Woche |
| 4 | `reel-skript` | Skript mit Bildideen | pro Reel |
| 5 | `instagram-text` | Beschreibung oder Karussell | pro Beitrag |
| 6 | `instagram-antworten` | Entwürfe für Kommentare und Nachrichten | nach jedem Beitrag |
| 7 | `instagram-auswertung` | höchstens drei nächste Schritte | einmal pro Monat |

**Claude macht die Vorarbeit. Aufnehmen, prüfen, posten und antworten bleibt bei dir.**

## Alle Skills

Ein Skill ist eine gespeicherte Arbeitsanleitung. Du erklärst eine Aufgabe einmal, danach arbeitet Claude nach demselben Ablauf. Die Beispiele kannst du direkt übernehmen.

### Instagram

| Skill | So fragst du |
| --- | --- |
| [instagram-profil](skills/instagram-profil/SKILL.md) | «Prüfe meine Bio: [Text]. Ich will mehr Anfragen von Schreinereien.» |
| [reel-analyse](skills/reel-analyse/SKILL.md) | «Werte diese fünf Reels aus und gib mir eigene Ideen: [Texte und Zahlen]» |
| [instagram-wochenplan](skills/instagram-wochenplan/SKILL.md) | «Plane meine Woche. Ich habe zwei Stunden Zeit.» |
| [reel-skript](skills/reel-skript/SKILL.md) | «Schreibe ein Reel über unvollständige Kundenanfragen, 30 Sekunden.» |
| [instagram-text](skills/instagram-text/SKILL.md) | «Schreibe die Beschreibung zu diesem Skript: [Skript]» |
| [instagram-antworten](skills/instagram-antworten/SKILL.md) | «Jemand hat AMPEL kommentiert. Entwirf Antwort und Nachricht.» |
| [instagram-auswertung](skills/instagram-auswertung/SKILL.md) | «Was hat diesen Monat funktioniert? [Zahlen]» |

### KMU-Alltag

| Skill | So fragst du |
| --- | --- |
| [auftrag-klaeren](skills/auftrag-klaeren/SKILL.md) | «Ich brauche ein Mail an unsere Kunden. Kläre zuerst den Auftrag.» |
| [datenampel](skills/datenampel/SKILL.md) | «Darf ein Sitzungsprotokoll in die KI?» |
| [kalender-check](skills/kalender-check/SKILL.md) | «Prüfe diese Termine auf Konflikte: [Termine]» |
| [offerten-check](skills/offerten-check/SKILL.md) | «Was fehlt in dieser Anfrage? [Text ohne Namen]» |

### Marketing

| Skill | So fragst du |
| --- | --- |
| [website-check](skills/website-check/SKILL.md) | «Prüfe meine Startseite: [Link oder Text]. Ich will mehr Anfragen.» |
| [linkedin-beitrag](skills/linkedin-beitrag/SKILL.md) | «Mach aus dieser Kundenfrage einen Beitrag: [Frage und deine Antwort]» |

## Einrichten

### Variante A: ohne Installation

1. Öffne oben den gewünschten Skill.
2. Kopiere den Text in einen neuen Chat.
3. Schreib darunter deine Aufgabe.

### Variante B: in Claude Code

```
/plugin marketplace add antoniomaiolo-ui/ki-fahrschule-vorlagen
/plugin install ki-fahrschule@ki-fahrschule-vorlagen
```

Starte danach eine neue Sitzung und beschreibe deine Aufgabe. Du kannst einen Skill auch direkt aufrufen, zum Beispiel mit `/ki-fahrschule:reel-skript`.

### Dein Start in 15 Minuten

1. Lies [Vier Zeilen statt Wunschzettel](vorlagen/vier-zeilen-prompt.md).
2. Lass mit `instagram-profil` deine Bio prüfen.
3. Schreibe mit `reel-skript` dein erstes Skript zu einer Frage, die Kunden dir oft stellen.
4. Lies es laut vor und ändere, was du so nie sagen würdest.

## Selbst anwenden statt nur lesen

In **Stufe 1, der KI-Theorieprüfung**, schreibst du deinen ersten guten Prompt für eine echte Aufgabe. Online, in 90 Minuten, ohne Vorkenntnisse und in kleiner Gruppe.

**[Termine ansehen und Platz sichern](https://kifahrschule.ch/kurse)** · Für dein Team: [Firmenschulung anfragen](https://kifahrschule.ch/kontakt)

## Sicher arbeiten

- **Du entscheidest.** Die Skills liefern Entwürfe. Prüfen und abschicken bleibt bei dir.
- **Keine vertraulichen Daten.** Nutze im Betrieb nur das KI-Konto, das deine Firma freigegeben hat. Im Zweifel hilft die [Datenampel](vorlagen/ki-datenampel.pdf).
- **Nur Text.** Die Skills enthalten keine Programme und verbinden sich nicht mit deinem Instagram-Konto.
- **Keine Rechtsberatung.** Die Datenampel ist eine Faustregel für den Alltag.

## Häufige Fragen

**Kostet das etwas?**
Die Vorlagen sind kostenlos. Für Claude brauchst du ein eigenes Konto. Was es umfasst, hängt von deinem Abo ab.

**Postet Claude automatisch für mich?**
Nein. Die Skills schreiben und werten aus. Posten und antworten tust du selbst.

**Gewinne ich damit sicher mehr Follower?**
Das kann niemand versprechen. Du sparst Vorarbeit und lernst aus deinen eigenen Zahlen.

**Sind das die 13 Skills aus dem Reel?**
Nein. Die dreizehn Skills hier sind eigene Vorlagen der KI-Fahrschule. Das im Reel gezeigte englische Paket stammt von Jake Schincariol. In der [Instagram-Anleitung](anleitungen/instagram-mit-claude.md) steht, wie du es findest.

**Darf ich die Vorlagen anpassen?**
Ja, für dich und in deinem Betrieb.

## Was liegt wo?

```
skills/        dreizehn Claude-Skills, je ein Ordner
vorlagen/      Prompts und PDFs zum Mitnehmen
anleitungen/   Schritt-für-Schritt-Anleitungen
```

Gefällt dir die Sammlung? Gib ihr oben rechts einen Stern, dann findest du sie wieder.

[Website](https://kifahrschule.ch) · [Alle Vorlagen](https://kifahrschule.ch/vorlagen) · [Reels](https://kifahrschule.ch/videos) · [Instagram](https://www.instagram.com/antonio_m_ai_olo/)
