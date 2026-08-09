# Ninety Minutes — Claude Code Brief

Paste this into Claude Code (or drop it into the repo as `CLAUDE.md`) to give the assistant the full context. It knows what the project is, what to do first, and what not to break.

---

## Project

**Ninety Minutes** — a football tournament forecast platform. First tournament shipped is the 2026 FIFA World Cup; roadmap is Copa América 2027, Euro 2028, AFCON 2027, and Asian Cup 2027.

Built as a **static site** — single HTML file + one JSON data bundle. No backend. No build step. No framework. Deploys to GitHub Pages for free.

The model was trained in Google Colab (`notebooks/wc26_prediction_model.ipynb`) using ~32,000 international match results (1990–June 2026). Predictions are precomputed and shipped as JSON — the site is inference-free at runtime.

## Directory structure

```
.
├── index.html              # Single-file app: HTML + inline CSS + inline JS
├── favicon.svg             # Gold "90" on paper
├── README.md               # Public README (roadmap, deploy steps, attribution)
├── CLAUDE.md               # This file
├── LICENSE                 # MIT
├── notebooks/
│   └── wc26_prediction_model.ipynb  # Colab notebook: feature engineering, model comparison,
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
- **Championship path** shows all 48 teams as horizontal beams, sorted by champion probability descending
- **Head-to-head predictor** — pick any two sides and confirm the three probabilities render and sum to ~100%
- **Live tracker** — should show 104 fixtures (72 group + 32 knockout), with actual scores populated and a running hit rate

Don't hardcode expected percentages here. They come from `data/predictions.json` and move whenever the notebook is re-run.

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
`data/predictions.json` is generated by the final cell of `notebooks/wc26_prediction_model.ipynb` (Section 13 — "Export webapp bundle"). Re-run the notebook top to bottom in Google Colab, then copy the resulting `data/predictions.json` into this repo at the same path.

Four caveats worth knowing before you compare output against the committed bundle:

- **The Monte Carlo block is now seeded.** `SEED = 457` drives `random_state=` for model training, and the Section 11 simulation calls `np.random.seed(SEED)` before simulating. The whole bundle reproduces byte-identically on the same input CSVs. This was added because the top of the championship table is packed within roughly a percentage point, so the unseeded ±1pp drift was enough to reorder the leaders between runs — and the leaders are the headline.
- **The best model is selected by validation log-loss, and that comparison is now clean.** Section 7.1's `GridSearchCV` used to leave `refit=True`, which refit the tuned RandomForest and GradientBoosting pipelines on train **and** validation before Section 8 scored them on validation — leakage that inflated RF's reported validation accuracy from 0.601 to 0.795 and handed it `BEST_NAME`. As of the v12 run the search passes `refit=False` and the winning hyperparameters are refit on `X_train` alone. LogisticRegression is the honest winner (val accuracy 0.612, log-loss 0.856) and now drives the Monte Carlo simulation and the published forecast. §7.1, §8.2 and §12 document the fix; don't reintroduce `refit=True`.
- **Elo updates skip rows with missing scores.** The 72 unplayed WC26 fixtures carry NaN scores, and without the guard in the Section 4 Elo loop the NaN propagates through the goal-difference multiplier into `elo[team]`, leaving all 48 tournament teams with NaN ratings and crashing the pairwise precompute. `_safe_elo` in the Section 11 precompute is a second line of defence on the same failure. Both are load-bearing, not decoration.
- **`data/predictions.json` is the v13 run** (Spain 23.0%, Argentina 21.4%, England ahead of Brazil at ranks 3–4), synced from a Colab execution of this notebook on 2026-08-07. v13 changed one thing: the Section 11 Monte Carlo now ranks the eight advancing third-placed teams on the FIFA tiebreaker (points, then goal difference, then goals for) instead of `np.random.shuffle`. Because the fix sits *downstream* of the pairwise precompute, `elo`, `pair_probs`, `groups`, `teams` and all 104 fixture rows — including their `home_win/draw/away_win` probabilities — are byte-identical to v12; only `winner_probs`, `advancement_probs` and `exit_distribution` move. **A useful corollary: an MC-only change can never move the §07 audit figures**, which are computed purely from fixture probabilities (67.3%, 70/104, log-loss 0.827, 62.5% group, 8-of-8 from the quarter-finals on). Don't re-derive that block after an MC-only re-run; diff it instead. `methodology/index.html` hardcodes the top-12 championship chart and the §07 audit figures, so re-exporting the bundle without updating that page puts the two out of step. **Check `fixtures == 104` on any new export before shipping it** — the Section 13 cell prints the count. A short export silently drops knockout ties, and because every dropped tie so far has been a regulation draw the model cannot predict, a short bundle reads as a *better* hit rate than the real one.
- **Group letters follow discovery order.** `groups` is built by connected-component search, so `chr(65 + i)` may not match FIFA's official A–L labels. The team groupings are right; only the letter attached to each may move.

Don't try to regenerate from the site — it ships no model.

**The notebook now ships with its outputs.** Through the v12 cycle outputs were stripped (`f945626`); as of the v13 run they are committed, so the notebook renders on GitHub showing the real forecast rather than empty cells. Two rules follow. First, **the outputs and `data/predictions.json` must always describe the same run** — the export cell prints `fixtures: 72 group + 32 knockout = 104` and the championship table, and those are the fastest way to confirm a bundle and a notebook agree. Re-running one without re-committing the other silently breaks that. Second, **save with nbformat's own writer** (`indent=1`, `sort_keys=True`, `ensure_ascii=False`) and **strip Colab's `metadata.executionInfo`** before committing. A minified notebook diffs as a single 800 KB line, and `executionInfo` embeds the executing Google account's display name and numeric user id in all 42 code cells — this is a public repo.

**A note on data source lag.** The `martj42/international-football-results` dataset is maintained by Mart Jürisoo on his own cadence. As of this writing, updates can lag actual results by up to two weeks. The notebook's Section 12 accounts for this: if the Spain 1–0 Argentina final isn't yet in the CSV when the notebook runs, a manual fallback row is appended so downstream analysis stays complete. This is deliberate defensive code, not a bug. If you re-run the notebook after the CSV has updated, the fallback becomes a no-op.

### 4. Add a future tournament (Copa América, Euro, etc.)
Preferred structure:
- New route per tournament — either subdirectories (`/copa-america-2027/index.html` + `/copa-america-2027/data/predictions.json`) or subdomains.
- Refactor `index.html` into a shared `templates/` layout and per-tournament `data/` bundles. The current single-file form doesn't need to be preserved — it was a v1 constraint that no longer applies.
- Extract shared CSS to `styles.css` at the top level so each tournament page can `<link rel="stylesheet">` it.
- The masthead already has a roadmap; when a new tournament ships, promote it out of the greyed-out list.

### 5. Add a "How the model works" page
There isn't one yet. Would sit at `/methodology/` and link from the footer. Should adapt from the project writeup — keep it under ~800 words, with the same visual palette. Do not paste sections of the writeup verbatim — rewrite for a web audience.

## What NOT to change without discussion

- **Don't add analytics/tracking scripts.** Static site, no cookies, no reason to add friction.
- **Don't switch to a framework** (React, Vue, Svelte). The whole point of the current design is zero-build zero-dependency deployment.
- **Don't add browser storage** (localStorage, sessionStorage, IndexedDB). Site is stateless by design.
- **Don't retrain the model from the site's context.** The June 11, 2026 snapshot is a fixed methodological anchor — retraining after the tournament breaks the "predict then evaluate" framing that makes the project distinctive.
- **Don't reformat `predictions.json` for readability.** It's stored minified on purpose (230 KB). Prettifying it inflates it several times over.

## Removed artifacts — do not regenerate

Several files lived at the repo root during development and were deleted once they
went stale. **None of them was ever tracked by git**, so the history has no record of
them — `git log -- <name>` returns nothing, which is exactly why they're written down
here. If you find one of these names in an old screenshot, a Colab folder, a Drive
copy, or an archived branch, this is the answer:

- **`wc26_champion_probs.csv`** — a championship-probability table exported by a
  pre-merge version of the notebook. Superseded by `winner_probs` and
  `exit_distribution` inside `data/predictions.json`. No surviving cell writes it.
- **`wc26_model_comparison.csv`** — the model-comparison scorecard from the same
  pre-merge notebook, and the source of the §07 audit figures (`66.3% / 0.835 /
  0.502 / 61% group`) that the methodology page carried for weeks. **Those numbers are
  wrong against the shipped bundle** — the truth is 67.3% (70/104), log-loss 0.825,
  Brier 0.510, 62.5% group. If you see the old set anywhere, it traces back to this
  file. Superseded by Section 12b, which recomputes them from the bundle.
- **A root-level `predictions.json`** (~4.5 KB) — *not* a copy of the shipped bundle.
  It used a bespoke summary schema and would blank the site if copied into `data/`.
  A later `predictions_v13.json` at the root was the same trap. The shipped bundle is
  ~230 KB and lives only at `data/predictions.json`.
- **Root-level chart PNGs** (`round_accuracy`, `wc26_confusion`, `discipline_chart`,
  `possession_vs_goals`, `semifinalist_profiles`, `expectations_vs_reality`) — working
  copies that drifted from the deployed `*/assets/` versions. `round_accuracy.png` was
  the stale 61% chart whose deployed counterpart is now an inline SVG in
  `methodology/index.html`; `discipline_chart.png` was never referenced by any page.
  The site's images live under `methodology/assets/`, `semifinalists/assets/` and
  `surprises/assets/` — nowhere else.

The invariant these all point at: **`data/predictions.json` is the only data bundle in
the tree, and `notebooks/wc26_prediction_model.ipynb` the only notebook of record.**
A second copy of either is a drift bug waiting to happen, not a backup.

## Where the visual explanations live

Some concepts in this repo are explained more fully in the accompanying presentation deck than in the notebook or the site. If you're extending this project or building a similar one, worth knowing about:

- **Elo primer** — Slide 6 of the deck has a clean three-column explanation of Elo: what it is, how it updates, and why it dominates our model. Adapted into the notebook's "Concept aside — What is Elo?" markdown cell.
- **Assumptions** — Slide 9 lists the eight modeling and data assumptions. Adapted into the notebook's "Modeling assumptions" markdown cell.
- **Feature selection approach** — Slide 12 explains why we didn't use automated selection. Adapted into the notebook's "Feature selection approach" markdown cell.

The deck itself is not in this repo (it's a `.pptx` and doesn't render on GitHub). If you need it for reference, ask the project team.

## Attribution

Built for **BMSO603 Data Mining & Predictive Analytics**.
Team: Kevin Canales Cruz, Nick Tianyi Fu, Stephane Gogbe, Brendan Markey.

Data:
- [Kaggle · martj42/international-football-results](https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017)
- [Kaggle · swaptr/fifa-wc-2026-matches](https://www.kaggle.com/datasets/swaptr/fifa-wc-2026-matches)
