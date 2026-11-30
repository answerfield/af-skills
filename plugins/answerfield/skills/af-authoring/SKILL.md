---
name: af-authoring
description: Aufgaben in der Aufgabensprache answerfield (Dateien *.af) schreiben, aus Vorlagen übertragen (Text, Foto, PDF, Auswertungsanleitung, IQB-Aufgabe) und verbessern, mit Kodierung, Sprachstufen, Barrierefreiheit und Testheften; prüft mit der Kommandozeile af. Verwenden, sobald .af-Dateien entstehen oder geändert werden oder eine Aufgabe für einen Test oder eine Lern-App gebraucht wird.
license: CC-BY-4.0
compatibility: Braucht Node.js und die Kommandozeile answerfield (kurz af, npm-Paket @answerfield/cli) oder die answerfield-Erweiterung für VS Code. Geschrieben für Sprache 0.2.
metadata:
  sprache: "0.2"
---

# Aufgaben in answerfield schreiben

Eine Aufgabe ist eine Textdatei `*.af` mit Inhalt, Antworten und Kodierung. Ein Compiler prüft Namen, Typen, Bezüge
und Barrierefreiheit. Nutze ihn als Prüfschleife: Erst wenn `answerfield check` nichts mehr meldet, zeigst du das Ergebnis.
Die Prüfung ersetzt aber nicht den Blick auf das Fachliche; dafür stehen unten die Punkte, die nur du prüfen kannst.

## Vor dem Start

1. `npx answerfield --version` ausführen. Die Ausgabe nennt die Sprachversion, etwa `Sprache 0.2.1`. Ist sie höher als 0.2,
   kann dieser Skill veraltet sein: Schlage Unbekanntes in der Referenz nach (siehe unten) und sag es der Person.
   Fehlt `answerfield`, die Einrichtung aus <https://answerfield.github.io/cli> vorschlagen (ein `npm install` im Ordner des
   Projekts) oder mit dem Editor arbeiten; nichts ungefragt installieren.
2. Wo liegt die Arbeit? Ein Ordner ist ein Arbeitsbereich: Aufgaben, Testhefte und eigene Komponenten sehen
   einander. Medien (Bilder, Audio) liegen neben der `.af`-Datei.

## Ablauf

1. **Vorlage verstehen.** Was misst die Aufgabe (Konstrukt)? Welche Antworten gibt es, wie werden sie ausgewertet?
   Texte aus Vorlagen wörtlich übernehmen. Was unleserlich oder mehrdeutig ist, mit einem Kommentar `// OFFEN: …`
   markieren statt zu raten.
2. **Entwurf schreiben.** Muster und Bausteine stehen in [references/sprache.md](references/sprache.md). Nur Bausteine
   und Funktionen verwenden, die es gibt; nichts erfinden.
3. **Prüfen und formatieren**, bis keine Fehler und Warnungen mehr kommen:
   ```sh
   npx answerfield check aufgabe.af
   npx answerfield format aufgabe.af
   ```
4. **Fassungen prüfen:** `npx answerfield check aufgabe.af --versions` nennt je Aufgabe, was ausgeschlossen ist und welchen
   Texten noch eine Sprachstufe oder welchen Grafiken eine Beschreibung fehlt.
5. **Kodierung an Beispielantworten prüfen** (siehe unten), mindestens je Code eine Antwort, dazu eine falsche und
   eine Grenzfall-Antwort.
6. **Bericht an die Person:** was übernommen ist, was angenähert, was offen (`// OFFEN`). Nie behaupten, fachlich
   geprüft zu haben, was nur der Compiler geprüft hat.

## Kodierung an Beispielantworten prüfen

```sh
npx answerfield compile aufgabe.af --out pruefung --coding separate   # schreibt pruefung/aufgabe.coding.json
npx answerfield code pruefung/aufgabe.coding.json antworten.json --out pruefung/codes.json
```

`antworten.json` ist eine Liste von Antworten je Aufgabe. Werte: Text für `Gap` und `FreeText`, eine Zahl für
`NumberGap`, Nummern ab 1 für Auswahlen (`Choice` als Liste `[2]`, `Select` als Zahl `2`):

```json
[
  { "item": "garden", "accommodations": [],
    "variables": { "area": { "value": 12, "changed": true, "displayed": true } } }
]
```

`codes.json` nennt je Antwort Code, Bezeichnung und Score; Fragen an Kodierende (`manual`) stehen als `pending`.
Die Prüfdateien danach wieder löschen, sie gehören nicht zur Aufgabe.

## Was nur du prüfen kannst

- **Fachlich richtig:** Lösung selbst nachrechnen. Jeder Code der Kodierung entspricht einer Regel der
  Auswertungsanleitung; typische Fehler bekommen eigene Codes ohne Score, wenn die Anleitung sie unterscheidet.
- **Konstrukt schützen:** Würde eine Anpassung das Gemessene verfälschen, schließt die Aufgabe sie aus, immer mit
  Begründung: `deny({read_aloud, simple_language, easy_language}, reason: "misst Leseverstehen")`. Zulassen (`allow`)
  ist Sache des Testhefts, nicht der Aufgabe.
- **Zugängliche Namen:** `label` einer Lücke ist die Frage oder eine Bezeichnung („Länge in cm“), nicht „Lücke 1“.
- **Alternativtexte** beschreiben, was man zum Lösen sehen muss („Rechteck, 4 cm breit, 3 cm hoch“), nicht „Bild“.
  Nur ein Bild, das bloß schmückt, bekommt `alt: ""`; die Warnung dazu bleibt dann bewusst stehen.
- **Sprachstufen** (`variant(simple_language)`, `variant(easy_language)`, `wording(…)`) ändern nur die Sprache, nie
  Zahlen oder Schwierigkeit. Einfache Sprache: kurze Sätze, bekannte Wörter. Leichte Sprache: ein Gedanke je Satz,
  keine Nebensätze, Fachwörter erklärt. In einer Sprachstufe stehen keine Antworten.
- **Passender Baustein:** eine Zahl als Antwort mit `NumberGap`, nicht `Gap` mit `number(…)`; Auswahlen in der
  Kodierung über den Optionstext (`== {"Merkur"}`), solange die Texte eindeutig sind.
- **Medien:** Dateien nie erfinden. Fehlt ein Bild der Vorlage, `// OFFEN: Bild fehlt` und die Person fragen.

## Nachschlagen

- [references/sprache.md](references/sprache.md): Kurzreferenz mit geprüften Beispielen.
- Referenz der Sprache: <https://answerfield.github.io/reference/> (Sprache, Elemente, Funktionen, Komponenten,
  Kodierung, Testhefte, Barrierefreiheit, Prüfregeln). Im Editor zeigen Hover und Vervollständigung die Signaturen.
- Meldungen von `answerfield check` nennen Zeile, Spalte und oft die Lösung; sie zuerst lesen, nicht raten.
