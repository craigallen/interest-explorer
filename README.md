# Interest Explorer

A low-pressure tool to help young adults explore their interests and get unstuck — no right answers, nothing to decide.

## What it does

Interest Explorer guides users through four short sections of questions, then generates ranked, personalized suggestions based on their responses.

1. **Interests** — pick from 19 emoji cards (multi-select)
2. **Environment** — adjust 6 preference sliders (1–5 scale)
3. **Feels** — choose what sounds good from 16 toggle pills
4. **Worries** — flag what sounds hard from 16 toggle pills

After completing all four sections, the app shows up to 7 ranked suggestions with color-coded match quality badges (purple = high, green = mid, gray = low). Results can be copied to the clipboard or printed.

## Running locally

```bash
python3 -m http.server
```

Then open `http://localhost:8000` in a browser.

## Architecture

The entire app is a single `index.html` file — no build step, no dependencies, no framework. All HTML, CSS, and JavaScript live in one file (~977 lines) using vanilla JS.

The app is deployed as a GitHub Pages site.

## Design

- Light and dark themes via `prefers-color-scheme`
- Color palette: purple (primary), teal (done state), amber, coral
- System font stack
- Responsive, mobile-friendly layout
