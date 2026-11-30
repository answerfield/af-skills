# af-skills

Skills für die Aufgabensprache [answerfield](https://answerfield.github.io): Anleitungen, mit denen ein
KI-Assistent Aufgaben schreibt, aus Vorlagen überträgt und mit der Kommandozeile `answerfield` prüft.

| Skill | |
|---|---|
| `af-authoring` | Aufgaben schreiben und verbessern: Inhalt, Antworten, Kodierung, Sprachstufen, Barrierefreiheit, Testhefte; Prüfschleife mit `answerfield check` und `answerfield code` |

## Einrichten

**Claude Code** (Terminal oder Erweiterung für VS Code): Dieses Repository ist ein Plugin-Marketplace.

```text
/plugin marketplace add answerfield/af-skills
/plugin install answerfield@answerfield
```

Danach greift der Skill von selbst, sobald es um `.af`-Dateien geht; aufrufen lässt er sich auch mit
`/answerfield:af-authoring`. Neue Fassungen holt `/plugin marketplace update answerfield`.

**Andere Werkzeuge**, die Skills im Format von [Agent Skills](https://agentskills.io) lesen: den Ordner
`plugins/answerfield/skills/af-authoring` übernehmen oder als ZIP hochladen (der Ordner selbst muss oben im ZIP
liegen).

## Voraussetzungen

Die Kommandozeile `answerfield` ([Einrichten](https://answerfield.github.io/cli)) oder die answerfield-Erweiterung für
VS Code. Der Skill nennt die Sprachversion, für die er geschrieben ist, und vergleicht sie mit `answerfield --version`.

## Lizenz

Alles hier steht unter [CC BY 4.0](LICENSE), auch die Beispiele in den Texten. Mitwirken: siehe
[CONTRIBUTING.md](CONTRIBUTING.md).
