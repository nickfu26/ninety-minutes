# Ninety Minutes — Claude Code Brief

Paste this into Claude Code (or drop it into the repo as `CLAUDE.md`) to give the assistant the full context. It knows what the project is, what to do first, and what not to break.

---

## Project

**Ninety Minutes** — a football tournament forecast platform. First tournament shipped is the 2026 FIFA World Cup; roadmap is Copa América 2027, Euro 2028, AFCON 2027, and Asian Cup 2027.

Built as a **static site** — single HTML file + one JSON data bundle. No backend. No build step. No framework. Deploys to GitHub Pages for free.

The model was trained in Google Colab (`notebooks/model_training.ipynb`) using ~32,000 international match results (1990–June 2026). Predictions are precomputed and shipped as JSON — the site is inference-free at runtime.

## Directory structure

```
.
├── index.html              # Single-file app: HTML + inline CSS + inline JS
├── favicon.svg             # Gold "90" on paper
├── README.md               # Public README (roadmap, deploy steps, attribution)
├── CLAUDE.md               # This file
├── LICENSE                 # MIT
├── notebooks/
│   └── model_training.ipynb  # Colab notebook: feature engineering, model comparison,
│                             # Monte Carlo simulation. Renders inline on GitHub.
└── data/
    └── predictions.json    # ~230 KB — team roster, Elo ratings, fixtures with actuals,
                            # pairwise probabilities, championship probs, exit distributions,
                            # tournament result
```

## Immediate goal

**Deploy to GitHub Pages.** The site is production-ready; it just needs a repo and a Pages toggle.

### Steps

```bash
# From the project root
git init
git add .
git commit -m "Initial launch — Ninety Minutes 2026 WC"
gh repo create ninety-minutes --public --source=. --push
# Or manually: create repo on github.com, then:
# git remote add origin https://github.com/<username>/ninety-minutes.git
# git branch -M main
# git push -u origin main
```

Then in the GitHub UI:
1. Repo → Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: **main** / **/(root)** → Save
4. Wait ~60 seconds. Site is at `https://<username>.github.io/ninety-minutes/`

### Sanity check after deploy

Open the live URL and click through all three tabs. Verify:
- **Championship path** shows all 48 teams as horizontal beams; Spain and Argentina should be at the top with the deepest brick-red segments
- **Head-to-head predictor** — pick Spain vs Argentina, should show ~37.7% / 26.7% / 35.6%
- **Live tracker** — should show 73 fixtures (72 group + 1 final), with actual scores populated and a running hit rate

## Codebase overview (for edits)

### `index.html`

One file. Structure:
- `<style>` block: CSS variables at the top declare the palette and typography. Everything else uses those variables.
- HTML body: `.container` → masthead → header → tabs → three `<section class="view">` blocks (`overview`, `predictor`, `tracker`) → footer
- `<script>` at the bottom: fetches `data/predictions.json`, wires tab switching, renders each of the three views

### CSS palette (in `:root`)

```
--paper: #EDF0EE       (background)
--ink: #0A1128         (primary text, navy)
--gold: #B08430        (accent — Elo/model theme)
--brick: #9B3E38       (champion emphasis)
--serif: 'Fraunces'    (display)
--mono: 'IBM Plex Mono'(numerals, labels)
--sans: 'IBM Plex Sans'(body)
```

**Don't add new colors without a reason.** The palette is deliberately spare — sports-editorial almanac. Cream/beige, near-black, and generic tech blue are all off the table (see the visual QA rules in the writeup discipline).

### `data/predictions.json` schema

```jsonc
{
  "meta": { model, training_data, snapshot_date, n_simulations, val_accuracy, val_log_loss },
  "teams": [ "Spain", "Argentina", ... 48 teams ],
  "elo":    { "Spain": 2156.1, ... },
  "confederation": { "Spain": "UEFA", ... },
  "groups": { "A": [teams], "B": [teams], ... "L": [teams] },
  "pair_probs": {
    "Spain": {
      "Argentina": { "win": 0.377, "draw": 0.267, "loss": 0.356 },
      ...
    }
  },
  "fixtures": [
    { "date": "2026-06-11", "home": "Mexico", "away": "South Africa",
      "home_win": 0.77, "draw": 0.17, "away_win": 0.06,
      "actual_home_score": 2, "actual_away_score": 1 },
    ...
  ],
  "winner_probs":     { "Spain": 0.230, "Argentina": 0.205, ... },
  "advancement_probs":{ "Spain": 0.99,  ... },
  "exit_distribution":{ "Spain": {"group": 0.01, "R32": 0.05, ..., "Champion": 0.23}, ... },
  "round_order": ["group","R32","R16","QF","SF","Final","Champion"],
  "tournament_result": {
    "champion": "Spain", "runner_up": "Argentina",
    "third_place": "England", "fourth_place": "France",
    "final_score": "Spain 1–0 Argentina (a.e.t.)",
    "final_scorer": "Ferran Torres (106′)",
    "final_date": "2026-07-19",
    "model_top_2_correct": true
  }
}
```

### The three views (`<script>` renderers)

- `renderOverview()` — builds the exit-distribution beam table and the group-stage cards. Sorts teams by champion probability descending.
- `renderPredictor()` — populates two `<select>` dropdowns, wires their change events, does dict lookups into `pair_probs`. No math in the browser — all probabilities precomputed.
- `renderTracker()` — walks `fixtures`, computes predicted vs actual per row, tallies running accuracy at the top.

## Common tasks the assistant might be asked to do

### 1. Add a favicon — done
`favicon.svg` ships a stylized "90" in the site's gold on the paper background, with a brick underline. Referenced from `<head>`.

### 2. Add a custom domain
Create a `CNAME` file at the repo root containing just the domain (no `https://`, no path). Configure DNS at the registrar per GitHub's instructions.

### 3. Refresh predictions (if the source CSV updates)
`data/predictions.json` is generated by the final cell of `notebooks/model_training.ipynb` (Section 13 — "Export webapp bundle"). Re-run the notebook top to bottom in Google Colab, then copy the resulting `data/predictions.json` into this repo at the same path.

Two caveats worth knowing before you compare output against the committed bundle:

- **The Monte Carlo block is not seeded.** `SEED = 457` drives `random_state=` for model training, so `pair_probs`, `fixtures`, and `elo` reproduce exactly. But the Section 11 simulation calls `np.random.choice` / `poisson` / `shuffle` without seeding, so `winner_probs`, `advancement_probs`, and `exit_distribution` drift by roughly ±1pp per run. Add `np.random.seed(SEED)` at the top of that cell if you want byte-identical output.
- **Group letters follow discovery order.** `groups` is built by connected-component search, so `chr(65 + i)` may not match FIFA's official A–L labels. The team groupings are right; only the letter attached to each may move.

Don't try to regenerate from the site — it ships no model.

**Note on data source lag.** The primary results CSV (`martj42/international-football-results`) updates on the maintainer's own cadence and can lag actual match results by days or weeks. The notebook's Section 12 handles this defensively — if `matches.csv` doesn't yet contain a `Final` round row, it manually appends the Spain 1–0 Argentina record before evaluation. This is intentional; don't remove the fallback even if the CSV eventually updates.

### 4. Add a future tournament (Copa América, Euro, etc.)
Preferred structure:
- New route per tournament — either subdirectories (`/copa-america-2027/index.html` + `/copa-america-2027/data/predictions.json`) or subdomains.
- Refactor `index.html` into a shared `templates/` layout and per-tournament `data/` bundles. The current single-file form doesn't need to be preserved — it was a v1 constraint that no longer applies.
- Extract shared CSS to `styles.css` at the top level so each tournament page can `<link rel="stylesheet">` it.
- The masthead already has a roadmap; when a new tournament ships, promote it out of the greyed-out list.

### 5. Add a "How the model works" page
There isn't one yet. Would sit at `/methodology/` and link from the footer. Should adapt from the project writeup — keep it under ~800 words, with the same visual palette. Do not paste sections of the writeup verbatim — rewrite for a web audience.

## Where the visual explanations live

For any concept that has both code and a polished explanation:

- **What is Elo** — Slide 6 of the presentation deck (three-column primer: concept, mechanics, relevance). If you're rewriting the notebook or README's Elo explanation, adapt from the deck rather than reinventing.
- **Modeling assumptions** — Slide 9 of the deck. Same eight assumptions listed as bullets on both the slide and in the notebook's Section 6.5.
- **Feature selection philosophy** — Slide 12 of the deck. Explains why we chose group-level ablation over automated selection.

The deck lives in the team's Google Drive folder, not this repo (see the "What NOT to do" section). If you need a copy, request from Nick.

## What NOT to change without discussion

- **Don't add analytics/tracking scripts.** Static site, no cookies, no reason to add friction.
- **Don't switch to a framework** (React, Vue, Svelte). The whole point of the current design is zero-build zero-dependency deployment.
- **Don't add browser storage** (localStorage, sessionStorage, IndexedDB). Site is stateless by design.
- **Don't retrain the model from the site's context.** The June 11, 2026 snapshot is a fixed methodological anchor — retraining after the tournament breaks the "predict then evaluate" framing that makes the project distinctive.
- **Don't reformat `predictions.json` for readability.** It's stored minified on purpose (230 KB). Prettifying it inflates it several times over.

## Attribution

Built for **BMSO603 Data Mining & Predictive Analytics**.
Team: Kevin Canales Cruz, Nick Tianyi Fu, Stephane Gogbe, Brendan Markey.

Data:
- [Kaggle · martj42/international-football-results](https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017)
- [Kaggle · swaptr/fifa-wc-2026-matches](https://www.kaggle.com/datasets/swaptr/fifa-wc-2026-matches)
