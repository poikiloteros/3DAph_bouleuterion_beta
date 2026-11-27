# 3DAph · public beta: the home page and the Bouleuterion

**Live:** https://poikiloteros.github.io/3DAph_bouleuterion_beta/ · the model alone: https://poikiloteros.github.io/3DAph_bouleuterion_beta/bouleuterion/

3DAph puts the inscriptions of late antique Aphrodisias back into the buildings that carried them, as interactive 3D models built on photogrammetric surveys. This repository is a public beta that tests how the models are hosted and embedded. It holds the draft home page of the rebuilt site and the first model to go online, the Bouleuterion (council house) and its court, version 2026.11 of 27 November 2026.

| Path | What it is |
|---|---|
| `index.html`, `img/` | the home page: the project, the Bouleuterion embedded (loaded on request), the other models, the method |
| `bouleuterion/` | the model: a static three.js application (`index.html`, `app.js`, `assets/`) |
| `bouleuterion/export/` | the model's reasoning as tables: every part with its grade, sources and reason (`elements.csv`), every text with its position (`inscription_positions.csv`), the disagreements between the sources (`discrepancies.csv`) |
| `bouleuterion/CHANGES.md` | what changed in this version |

## Linking into the model

The model reads its address after `#`, so a link can open it at a phase, a view, a text or a part:

- `bouleuterion/#phase=B&view=cavea`: the building of about AD 200, from the rows
- `bouleuterion/#text=2.19`: Ampelios's inscription on the stage rim (IAph2007 2.19)
- `bouleuterion/#el=bcRows`: the card of a part (ids as in `elements.csv`)
- `bouleuterion/#phase=B&style=certainty&tab=evidence`: the evidence colours and the share of hypothesis
- `bouleuterion/#tab=about`: purpose, metadata, citation, Method and declaration

Parameters: `phase` (A, B, C, D, S), `style` (muted, material, certainty, phase), `view`, `text`, `el`, `tab` (story, texts, evidence, measure, app, about), `theme` (dark, light). An embedded model follows changes of its address without reloading.

## Cite

A. Avdokhin, *Bouleuterion of Aphrodisias: the council house, its court and its inscriptions in one 3D model*, version 2026.11 (27 November 2026), https://poikiloteros.github.io/3DAph_bouleuterion_beta/bouleuterion/. An archived copy with a DOI is planned.

## Terms

Survey, photographs, model and code © A. Avdokhin 2024–26; no licence for reuse has been set yet. See `NOTICE.md` for the third-party data and software. The model's cards have not yet been checked against their cited pages (see About → Method and declaration in the model).

Corrections and comments are welcome as issues.
