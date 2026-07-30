# Ninety Minutes

**Football tournament forecasts, evaluated.**

A retrospective look at how a machine-learning model predicted the 2026 FIFA World Cup — and how it actually held up. First tournament in a planned series covering the Copa América, Euros, AFCON, and Asian Cup.

---

## What this is

Every four years, a wave of pre-tournament World Cup forecasts gets published. Almost none of them ever come back to check their work after the tournament ends. This site does. It shows the model's predictions locked before the tournament started, then evaluates them against actual results — match by match, round by round.

The 2026 model correctly identified both finalists as its top-2 champion picks, went perfect through the knockout rounds from the quarterfinals onward (8 of 8), and outperformed its own validation metrics on the actual tournament. It also missed every draw in the group stage — a systematic limitation that's honestly documented rather than hidden.

## The model in one paragraph

The forecast is produced by a Logistic Regression classifier trained on ~32,000 international matches from 1990 through June 2026. Nine engineered features feed the model, but one dominates: **Elo rating differential**, a running rating system where every team's number goes up when they win and down when they lose (scaled by opponent strength, goal margin, and tournament importance). Elo alone accounts for roughly 30% of the model's decisions, and rises to 70% in Gradient Boosting variants. The remaining eight features (rolling form, head-to-head history, venue, confederation, and others) add refinement at the margins. Training uses a **temporal split** — 1990–2022 for training, 2023 through June 10, 2026 for validation, the actual tournament as the held-out test set. This ordering matters because rolling features read historical windows; a random k-fold split would leak future match results into training-set history. Tournament predictions come from **3,000 Monte Carlo simulations** of the 48-team bracket. Post-tournament results: 66.3% overall accuracy against a 61.2% validation baseline, perfect 8-of-8 on the knockout matches from the quarterfinals onward.

## Three views on the site

- **Championship path** — every team's tournament as a probability distribution across possible exit rounds. Deep gold = semifinal or later, brick red = champion.
- **Head-to-head predictor** — pick any two of the 48 teams, see the model's neutral-venue probabilities.
- **Live tracker** — fixture-by-fixture predicted vs actual with running accuracy.

## What's under the hood

- **Model**: Logistic Regression trained on ~32,000 international matches from 1990 through June 2026
- **Features**: Elo rating differential (the dominant signal), rolling last-10 form, head-to-head history, tournament tier, venue, confederation
- **Validation**: temporal train/val/test split — no future matches in training row histories
- **Tournament simulation**: 3,000 Monte Carlo simulations of the 48-team bracket

Full methodology in the project writeup. This site is the interactive companion.

## Files

```
webapp/
├── index.html              # Single-file app, no build step
└── data/
    └── predictions.json    # ~230 KB — precomputed model outputs
```

## Local preview

```bash
cd webapp
python -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages (free forever)

1. **Create a repo** — recommended name: `ninety-minutes` (personal account) or `ninety-minutes-app` (org).
2. **Copy the contents of `webapp/` into the repo root** (not into a subfolder — `index.html` should sit at the repo root).
3. **Push to GitHub.**
4. **Settings → Pages → Source: Deploy from a branch → Branch: `main` → `/root` → Save.**
5. Site is live at `https://<username>.github.io/ninety-minutes/` in ~1 minute.

**Custom domain** (optional, still free): drop a `CNAME` file with your domain into the repo root, then configure DNS as GitHub instructs.

## Roadmap

- ✓ 2026 FIFA World Cup — completed, this repo
- Copa América 2027 — planned
- UEFA Euro 2028 — planned
- AFCON 2027 — planned
- AFC Asian Cup 2027 — planned

Each future tournament follows the same shape: predict before, evaluate after.

## Attribution

Built for BMSO603 Data Mining & Predictive Analytics.
Team: Kevin Canales Cruz, Nick Tianyi Fu, Stephane Gogbe, Brendan Markey.

Data: [Kaggle · martj42/international-football-results](https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017),
supplemented with [swaptr/fifa-wc-2026-matches](https://www.kaggle.com/datasets/swaptr/fifa-wc-2026-matches) for the post-tournament comparison.
