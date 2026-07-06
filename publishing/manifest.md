# Publishing Manifest

This file is the **source of truth** for every page on the docs website.

To publish changes, follow the two-step workflow in [`README.md`](README.md):
1. Edit entries here.
2. Regenerate affected HTML pages and update `docs/index.html`.

---

## Manifest Entries

### `intensivkurs-nenad/index.html`

```
title:        Intensivkurs Nenad Notizen
type:         app
status:       published
output:       docs/intensivkurs-nenad/index.html
action_label: Öffnen
description:  Digitalisierte A2/B1-Kursnotizen mit Suche, Sidebar-Navigation und zuschaltbarer Grammatik-Markierung.
source:
  - raw_notes/Intensivkurs Nenad/IntensivkursNenad.html
  - raw_notes/Intensivkurs Nenad/images/
```

---

### `stories/ein-ruhiger-morgen-in-zuerich.html`

```
title:        Ein ruhiger Morgen in Zürich
type:         story
status:       published
output:       docs/stories/ein-ruhiger-morgen-in-zuerich.html
action_label: Lesen
description:  Kurzer A2/B1-Lesetext mit zuschaltbaren Grammatikmarkierungen und getrennten Dativ-/Akkusativ-Hinweisen.
source:       (agent-generated — no source file)
```

---

### `tips/index.html`

```
title:        Allgemeine Empfehlungen & Tipps
type:         reference
status:       published
output:       docs/tips/index.html
action_label: Ansehen
description:  Tipps und Empfehlungen der Sprachschule, um Deutsch in den Alltag zu integrieren.
source:       tips/README.md
```

---

### `tips/resources.html`

```
title:        Empfohlene Lernressourcen
type:         reference
status:       published
output:       docs/tips/resources.html
action_label: Ansehen
description:  Empfohlene Podcasts, Webseiten und TV-Sendungen für das selbstständige Lernen.
source:       tips/resources.md
```

---

### `slow-german/index.html`

```
title:        Slow German Podcasts
type:         reference
status:       published
output:       docs/slow-german/index.html
action_label: Öffnen
description:  Verzeichnis der Slow German Podcast-Episoden mit Audio, Transkripten und Grammatikmarkierungen.
source:       notes/slow_german/
```

---

### `slow-german/319.html`

```
title:        SG 319: Der Eurovision Song Contest ESC
type:         podcast-episode
status:       published
output:       docs/slow-german/319.html
action_label: Anhören & Lesen
description:  Episode 319 des Slow German Podcasts über den ESC mit Audio-Player, Spotify-Link und Grammatik-Markierungen im Transkript.
source:       notes/slow_german/319.md
```

---

## Status Reference


| Status | Meaning |
| :--- | :--- |
| `published` | HTML file is live and up to date with the manifest entry |
| `draft` | Entry describes a page that has not yet been generated |
| `outdated` | Source material has changed; HTML needs to be regenerated |
