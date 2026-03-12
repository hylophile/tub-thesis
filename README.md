# Technische Universität Berlin (TUB) Thesis Template (inofficial)

Currently, this is only the preamble for a thesis.

[Example](example.pdf) usage:

```typst
#import "preamble.typ": preamble

#preamble(
  "How Typst Changed the World",
  "Mika Mustermensch",
  123456,
  "Be Treuer",
  "Prof. Dr. Erst Prüfer",
  "Prof. Dr. Zweit Prüfer",
  "Filibuster",
  "Fachsimpeln",
  lorem(200),
  abstract-en: lorem(200), // optional
  is-masters: true, // false: Bachelor's
)

#outline(
  depth: 3,
  title: [Inhaltsverzeichnis],
)

// #include "chapter1.typ"

// #bibliography("references.bib")
```
