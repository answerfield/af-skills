# Kurzreferenz für Aufgaben (Sprache 0.2)

Jedes Beispiel hier ist geprüft. Alles Weitere: <https://answerfield.github.io/reference/>.

## Aufbau

Zu einer Aufgabe gehört eine Kodierung mit demselben Namen. `name = Baustein(…)` benennt eine Antwort; unter diesem
Namen kodiert sie die Kodierung.

```af
item garden_ref "Das Gemüsebeet" {
  p "Ein Beet ist 4 m lang und 3 m breit."
  p { "Seine Fläche beträgt " area = NumberGap(label: "Fläche in Quadratmetern") " m²." }
}

coding garden_ref {
  area: correct(area == 12)
}
```

| Inhalt | |
|---|---|
| `p "Text"`, `p { "Text " lücke = Gap(…) " weiter" }` | Absatz, Antworten mitten im Satz |
| `page { … }` | eine Seite; mehrere Seiten blättert der Host |
| `stimulus(label: "…") { … }` | Material, das neben den Fragen sichtbar bleibt, etwa ein Lesetext |
| `lines(every: 5) { "Zeile" "Zeile" }` | Text mit Zeilennummern |
| `table(caption: "…") { row(head: true) { cell "…" } row { cell { … } } }` | Tabelle, Antworten in Zellen |
| `image(src: "datei.svg", alt: "…")` | Bild, auch als Option; die Datei liegt neben der Aufgabe |
| `math("\frac{3}{4}")` | Formel (LaTeX) |
| `show(when: Bedingung) { … }` | Folgefrage, nur wenn die Bedingung gilt |
| `box(tone: warning, heading: "…") { … }`, `p(tone: hint) "…"` | Kasten, Hinweis |
| `strong("…")`, `emph("…")`, `mark("…")` | Auszeichnung im Text |

```af
item rain_ref "Ein Regentag" {
  stimulus(label: "Ein Regentag") {
    lines(every: 5) {
      "Als Tom an diesem Morgen aufwachte,"
      "war es noch dunkel. Er zog die Decke"
      "über den Kopf und hörte dem Regen zu."
    }
  }
  page {
    p { "Worauf bezieht sich das Wort " mark("Er") " in Zeile 2?" }
    who = Choice(label: "Er ist …", options: ["Tom", "der Regen", "der Morgen"])
  }
  page {
    day = Gap(label: "Was tut Tom, als er aufwacht?")
  }
}

coding rain_ref {
  who: correct(who == {"Tom"})
  day: correct(manual("nennt: zieht die Decke über den Kopf oder hört dem Regen zu",
                      yes: ["Er hört dem Regen zu."], no: ["Er steht auf."]))
}
```

## Bausteine für Antworten

| Baustein | Antwort | Kodierung, Beispiel |
|---|---|---|
| `Gap(label: "…", width: 6em)` | Text | `accept(x, "(der) Zähler", typos: 1)`, `normalize(x, spaces: remove) == "3,5"` |
| `NumberGap(label: "…")` | Zahl (liest „12“, „0,5“, „1/2“) | `x == 12` |
| `FreeText(label: "…", max: 300)` | Text | meist `manual("Kriterium", yes: […], no: […])` |
| `Choice(label: "…", options: […], max: 2)` | Menge der Nummern ab 1 | `x == {"Merkur"}` oder `x == {2}` |
| `Check(label: "…")` | wahr oder falsch | `x == true` |
| `Select(label: "…", options: […])` | Nummer der Option | `x == "mit dem"` |
| `Match(label: "…", rows: […], options: […])` | je Zeile eine Nummer | `x[1] == 4` |
| `Matrix(label: "…", rows: […], columns: […])` | je Zeile eine Spalte | `x == [1, 2]` |
| `MarkWords("Text …", label: "…")` | Menge der Wortnummern | `x == {3}` |

```af
item types_ref "Bausteine" {
  nearest = Choice(label: "Welcher Planet ist der Sonne am nächsten?", options: ["Venus", "Merkur", "Mars"])
  p {
    "Ich fahre "
    how = Select(label: "Verkehrsmittel", options: ["mit dem", "zu", "auf dem"])
    " Bus zur Schule."
  }
  kinds = Match(label: "Was ist was?", rows: ["Apfel", "Gurke"], options: ["Gemüse", "Obst"])
  facts = Matrix(label: "Stimmt das?", rows: ["Die Erde ist rund.", "Der Mond ist ein Planet."],
                 columns: ["stimmt", "stimmt nicht"])
  verb = MarkWords("Am Morgen lief Tom zum Bus.", label: "Kreise das Verb ein.")
}

coding types_ref {
  nearest: correct(nearest == {"Merkur"})
  how: correct(how == "mit dem")
  apple: correct(kinds[1] == 2)
  cucumber: correct(kinds[2] == 1)
  facts: correct(facts == [1, 2])
  verb: correct(verb == {3})
}
```

Karten zum Ziehen: Plätze sind `Select` in `group(cards: end)`, `taken` lässt jede Karte nur einmal zu:

```af
item toys_ref "Wer hat was?" {
  group(label: "Ordne jedem Kind sein Spielzeug zu.", cards: end) {
    p { "Tarek: " tarek = Select(label: "Tarek", options: ["Puzzle", "Kreisel"], taken: [tarek, priya]) }
    p { "Priya: " priya = Select(label: "Priya", options: ["Puzzle", "Kreisel"], taken: [tarek, priya]) }
  }
}

coding toys_ref {
  tarek: correct(tarek == "Kreisel")
  priya: correct(priya == "Puzzle")
}
```

Zeichnen auf dem Raster, Punkte und Messwerkzeuge kommen aus der Bibliothek `geometry` (`use geometry` am Anfang
der Datei), Hörtexte mit festem Ablauf aus `media`; siehe Referenz, Seite Komponenten.

## Kodierung

- `correct(Bedingung)`: Code 1 „richtig“ (Score 1), sonst Code 0 „falsch“.
- `codes(code(1, "…", score: 2, when: …), code(2, "…", when: …))`: der erste zutreffende Code gilt, sonst 0. Codes
  ohne `score` zählen 0 und benennen typische Fehler.
- `manual("Kriterium", yes: […], no: […])`: Frage an Kodierende mit Ankerbeispielen; verknüpfbar:
  `correct(number(a) == 95 or manual("…"))` kodiert Eindeutiges selbst.
- Eine Regel über mehrere Antworten ist eine Teilaufgabe: `point: correct(x == 4 and y == 3)`.
- `sum_score(a, b)` zählt Scores zusammen.
- Nicht bearbeitete Antworten bekommen einen Missing-Code (`omitted`, `not_reached`), keine eigene Regel nötig.

| Helfer | |
|---|---|
| `number(t)` | Zahl aus Text („3,5“, „drei“, „12 Äpfel“) |
| `quantity(t, "cm")` | Zahl mit Einheit, umgerechnet; ohne Einheit leer |
| `proportion(t)` | Bruch, Dezimalzahl oder Prozent als Anteil |
| `rounds_to(t, …)`, `is_reduced(t)` | richtig gerundet, gekürzter Bruch |
| `accept(t, "Muster", typos: 1)` | Antwortmuster: `( )` optional, `/` Alternativen |
| `accepted([a, b], [Muster …]) == 2` | „Nenne zwei“ in beliebiger Reihenfolge |
| `size(menge)`, `count_in(liste, menge)` | wie viele gewählt, wie viele davon in einer Menge |
| `changed(a)`, `displayed(a)` | bearbeitet, angezeigt |

```af
item rounding_ref "Runden" {
  p { "Runde 3,46 auf Zehntel: " rounded = Gap(label: "gerundete Zahl", width: 4em) }
  p { "Ein Seil ist 1,2 m lang. Das sind " length = Gap(label: "Länge mit Einheit", width: 6em) "." }
}

coding rounding_ref {
  rounded: codes(
    code(1, "richtig", score: 2, when: normalize(rounded, spaces: remove) == "3,5"),
    code(2, "Wert richtig, Schreibweise nicht", score: 1, when: number(rounded) == 3.5),
    code(3, "abgeschnitten statt gerundet", when: number(rounded) == 3.4))
  length: correct(quantity(length, "cm") == 120)
  total: sum_score(rounded, length)
}
```

## Sprachstufen und Anpassungen

`variant(…)` steht im Inhalt des Elements, das es ersetzt; Beschriftungen und Optionen von Bausteinen bekommen ihre
Stufen mit `wording(…)`. `deny` schließt aus, was das Gemessene verfälschen würde, mit Begründung.

```af
item kite_ref "Der Drachen" {
  deny({read_aloud, simple_language, easy_language}, reason: "misst Leseverstehen")
  stimulus {
    p "Auf der Wiese lässt ein Mädchen einen Drachen steigen und hält die Schnur mit beiden Händen fest."
  }
  where = Choice(label: "Wo lässt das Mädchen den Drachen steigen?", options: ["auf der Wiese", "am Strand"])
}

item eggs_ref "Eierkarton" {
  p {
    "In einen Karton passen 6 Eier. Wie viele Eier sind in 4 vollen Kartons? "
    variant(easy_language) "In einen Karton passen 6 Eier. Es gibt 4 Kartons. Wie viele Eier sind es? "
    total = NumberGap(label: "Anzahl der Eier")
  }
  kind = Choice(wording("Welche Rechnung passt?", easy: "Wie rechnest du?"), ["4 · 6", "4 + 6"])
}

coding eggs_ref {
  total: correct(total == 24)
  kind: correct(kind == {"4 · 6"})
}
```

Anpassungen (Aufzählung `Accommodation`): `magnification contrast reflow focus_emphasis extended_time read_aloud
simple_language extended_descriptions large_targets reduced_motion switch_access easy_language`.
`variant(extended_descriptions) "…"` beschreibt ein Bild oder eine Grafik ausführlich.

## Neue Zahlen: Parameter und Fassungen

Parameter haben Standardwerte; `versions(when: …)` grenzt die erlaubten Fassungen ein, die Kodierung rechnet mit.

```af
item boxes_ref(per_box: Int = 6, boxes: Int = 4) "Eierkarton mit Zahlen" {
  versions(when: per_box in 4 .. 10 and boxes in 2 .. 6)
  p { "In einen Karton passen " per_box " Eier. Es gibt " boxes " volle Kartons." }
  total = NumberGap(label: "Wie viele Eier sind es?")
}

coding boxes_ref {
  total: correct(total == per_box * boxes)
}
```

## Testheft

```af
item part_ref "Aufgabe" {
  answer = FreeText(label: "Beschreibe den Wasserkreislauf.")
}

booklet heft_ref "Beispielheft" {
  allow({magnification, contrast, extended_time})
  part("Einführung") {
    instruction("So geht es") { p "Lies jede Aufgabe genau." }
  }
  part("Aufgaben", time: 20min, navigation: forward) {
    part_ref
  }
}
```

## Häufige Fehler

- Ein Baustein ohne `label` und ohne Inhalt hat keinen zugänglichen Namen: Fehler.
- `image` ohne `alt`: Fehler. Fehlende Mediendatei: Warnung.
- Antworten nur direkt in der Aufgabe benennen, nicht in Schleifen und nicht in Sprachstufen.
- Eine Auswahl ist eine Menge: `x == {2}`, nicht `x == 2` (bei `Select` umgekehrt: eine Nummer).
- Eine Aufgabe kommt in einem Testheft nur einmal vor.
- Mit `none` gerechnet ergibt `none`, Vergleiche damit sind falsch: eine leere Lücke ist nie „richtig“.
