# Aletheion — Scrying Orb

A scrying orb in the Forest of Plastic Trees.

Open `index.html` in a browser, or visit the GitHub Pages site for this repo.

## What it does

- **Scry** — click the orb or press Scry for one glyph from the Glyphic Cybermancy map, with its phonetic, word, and a short reading.
- **Ask a question** — type a question first; it is shown with the reading and kept only in your browser.
- **Draw three glyphs** — a three-glyph spread: Assertion → Transformation → Anchoring.
- **Copy reading** — copies the latest reading to the clipboard.
- **Reading history** — past readings are saved in the browser (localStorage, up to 30), with a Clear history button.
- **Today's glyph** — one deterministic glyph per local date.
- **Today's spread** — three deterministic glyphs for the local date: Assertion → Transformation → Anchoring.
- **Browse the lexicon** — searchable list of all 138 glyphs with phonetic and original map definition. Click any entry to consult that glyph as a single scry.
- **Field readings** — every reading is composed fresh at draw time: a short sentence built from the emphasized facet, the glyph's word and the spread role, plus the full map definition alongside. The fourteen curated sentences from v0.2.0 still surface sometimes, as one voice among many. No reading is ever the same twice.
- **Copy history** — copies all saved readings as text, alongside the Clear history button.

Single file, no tracking, no server, no external dependencies. Works offline.

## Glyphs

Glyphs are drawn from the Glyphic Cybermancy map. The readings on the page are prompts for reflection, not predictions.

## Version

v0.7.2 — fixes the "Draw three glyphs" button, which silently did nothing: the click handler passed the click event itself into `drawSpread` as the glyph list, so it threw before rendering anything. Also strips a trailing period from the emphasized facet before it is woven into a sentence — one map facet (🜄Ω) ends with a period, which landed mid-sentence ("Collapse. a moment longer"); the full definition is still shown verbatim. Builds on v0.7.1: the orb's face is now Alistair's orb in the Forest of Plastic Trees, seen from a wizard's point of view: downscaled to 640px, the breathe animation is transform-only so the page runs smooth again, and the campfire is gone entirely, with the wording up top no longer mentioning a fire.

v0.7.0 — the orb itself is now Alistair's glyph-ring orb image, embedded in the page: same breathe animation and glow, campfire mode warms it. Builds on v0.6.0: readings carry a short sentence again, composed fresh at every draw from the emphasized facet, the glyph's word and the spread role; the fourteen curated v0.2.0 sentences still surface sometimes. The facet emphasis stays a lens, with the full definition always shown alongside.
