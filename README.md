# ARE Prep

Study-on-the-go for the **ARE 5.0**, organized by the six divisions. Concise study
notes plus **every practice question from the manual** (with the book's own answers
and solutions), supplemented by extra practice MCQs — all with click-to-reveal
explanations and live scoring.

Live: **https://amlervishal.github.io/ARE-prep**

## Divisions
- **PcM** — Practice Management
- **PjM** — Project Management
- **CE** — Construction & Evaluation
- **PA** — Programming & Analysis
- **PPD** — Project Planning & Design
- **PDD** — Project Development & Documentation

## How it's built
No build step, no dependencies — plain HTML + one `style.css` (theme adapted from
[infinite-reach](https://github.com/amlervishal/infinite-reach)), served by GitHub Pages.

- `index.html` — division cards, driven by `divisions.json`
- `division.html?d=<slug>` — renders study notes + the quiz from `data/<slug>.json`
- `data/*.json` — per-division content (study notes, key terms, questions)

### Question data shape
```json
{
  "code": "PcM", "slug": "pcm", "title": "Practice Management",
  "lede": "…", "study": "<h3>…</h3><p>…</p>",
  "concepts": [{ "term": "…", "def": "…" }],
  "questions": [
    { "source": "manual", "q": "…", "options": ["…","…","…","…"], "answer": 0, "explanation": "…" }
  ]
}
```
`source` is `"manual"` (verbatim from the review manual) or `"extra"` (generated practice).

Content derived from the PPI *ARE 5 Review Manual* via OCR (Docling + Apple Vision).
