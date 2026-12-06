# Mushaf layout packages

Public, on-demand packages used by the **مصحفى** app for its mushaf-edition gallery.

## Editions

| id | edition | pages | lines | size |
|---|---|---|---|---|
| `kfgqpc-v2` | KFGQPC Madani V2 (1421H) | 604 | 15 | 98,463,675 B |
| `kfgqpc-v4` | KFGQPC Madani V4 (1441H) | 604 | 15 | 51,592,717 B |

Each edition contains:

- `pages.json` — page/line/word layout extracted from the QUL SQLite database and Word documents.
- `fonts/pN.woff2` — the page-specific QCF font for page *N*.

The manifest is [`editions.json`](editions.json).

## Source and attribution

Layouts and fonts are derived from the **Quranic Universal Library (QUL)** by Tarteel AI:

- https://qul.tarteel.ai/mushaf_layouts
- https://qul.tarteel.ai/resources/mushaf-layout

QUL datasets are provided for Quranic research and application development. Rights in the underlying printed editions and fonts remain with their respective publishers. This repository is a technical distribution mirror for the app; it claims no ownership. If you are a rights holder and want an edition removed, open an issue or contact the app developer and it will be removed promptly.

## CORS

Served by GitHub Pages, so responses include `Access-Control-Allow-Origin: *` and fonts can be loaded by the web app.
