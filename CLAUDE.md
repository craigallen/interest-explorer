# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**interest-explorer** is a single-page web app that helps young adults explore their interests in a low-pressure way. It guides users through 4 sections of questions, then generates ranked, personalized suggestions.

Deployed as a GitHub Pages site — the entire app lives in `index.html` with no build step, no dependencies, and no framework.

## Development

To preview locally:
```
python3 -m http.server
```
Then open `http://localhost:8000` in a browser. There are no tests, no linter, and no build process.

## Architecture

`index.html` (~977 lines) contains all HTML, CSS (in `<style>`), and JavaScript (in `<script>`). Everything is vanilla JS.

**User flow** — 4 sections rendered sequentially:
1. **Interests** — 19 emoji cards (multi-select), stored in `selectedInterests` (Set)
2. **Environment** — 6 preference sliders (1–5 scale), stored in `sliderVals` (Object)
3. **Feels** — 16 toggle pills ("what would feel good"), stored in `selectedFeels` (Set)
4. **Worries** — 16 toggle pills ("what sounds hard"), stored in `selectedWorries` (Set)

**Result generation** — `updateResults()` filters and scores 18 pre-defined `suggestions[]` objects. Each suggestion has a `match(state)` function (boolean filter) and a `score(state)` function (numeric ranking). Top 7 are rendered with color-coded match badges (purple = high, green = mid, gray = low).

**Key functions:**
- `buildInterests()`, `buildSliders()`, `buildPills()` — render each section's DOM
- `updateProgress()` — drives the top progress bar
- `updateResults()` — filters/scores/renders suggestions
- `updateExport()` — generates the plain-text clipboard/print summary
- `copyResults()` — uses Clipboard API with `document.execCommand` fallback

**Styling** — CSS custom properties for a light/dark theme (`prefers-color-scheme: dark`). Color palette: purple (primary), teal (done state), amber, coral. System font stack.
