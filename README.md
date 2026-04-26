# ⚡ ZEUS v4 — Neural Football Intelligence System

**Multi-Bet Engine · Under 1.5 Value Engine · Dixon-Coles · XGBoost · Portfolio Kelly · Pipeline Health**

---

## What's New in v4

| Feature | v3 | v4 |
|---------|----|----|
| Multi-bet picks | ✅ | ✅ |
| Under 1.5 value engine | ❌ | ✅ Dixon-Coles + XGBoost ensemble |
| Real odds integration | ❌ | ✅ The Odds API (optional key) |
| Odds margin stripping | ❌ | ✅ Power method |
| Portfolio Kelly | ❌ | ✅ Correlation discount |
| Class imbalance handling | ❌ | ✅ `scale_pos_weight` |
| Temporal data leakage prevention | ❌ | ✅ Enforced ordering |
| Label validation | ❌ | ✅ `validate_match_result()` |
| Dixon-Coles convergence guard | ❌ | ✅ Falls back to Poisson if non-convergent |
| Pipeline health dashboard | ❌ | ✅ Per-source status + log |
| SHAP lazy loading | ❌ | ✅ On-demand per match, cached |
| ROI gating | ❌ | ✅ Hidden until n≥100 |
| AgGrid removed | — | ✅ Native `st.dataframe` + `column_config` |
| Timezone handling | Partial | ✅ UTC storage, local display |

---

## Setup — Local

### 1. Clone / unzip the project

```bash
unzip zeus_v4.zip
cd zeus_v4
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure secrets

```bash
cp .env.example .env
# Edit .env and add your ODDS_API_KEY (optional but needed for value bets)
```

Or create `.streamlit/secrets.toml`:

```toml
ODDS_API_KEY = "your_key_here"
```

### 4. Run

```bash
streamlit run app.py
```

Open `http://localhost:8501`

---

## Setup — Streamlit Community Cloud

1. Push the project to a GitHub repository
2. Go to [share.streamlit.io](https://share.streamlit.io) and create a new app
3. Point to `app.py` as the main file
4. In **Advanced settings → Secrets**, paste:

```toml
ODDS_API_KEY = "your_key_here"
```

5. Deploy — cold start takes ~30–45 seconds

---

## Environment Variables

| Variable | Required | Purpose |
|----------|----------|---------|
| `ODDS_API_KEY` | Optional | Under 1.5 value bet engine. Free tier: 500 req/month. Get at [the-odds-api.com](https://the-odds-api.com/) |

The multi-bet Top Picks engine works **without any API key** using ESPN's free public endpoints.

---

## Architecture

```
app.py (single file, ~1100 lines)
├── Data Layer
│   ├── ESPN Soccer API (free, no key) — fixtures, scores, schedules
│   ├── TheSportsDB (free, key=3) — supplementary history
│   ├── ClubElo API (free) — Elo ratings
│   └── The Odds API (key required) — Under 1.5 real odds
│
├── Statistical Models
│   ├── Poisson Distribution — over/under, BTTS, result probabilities
│   ├── Dixon-Coles — bivariate Poisson with low-score correction
│   │   ├── L-BFGS-B optimizer with L2 regularization
│   │   ├── Time-decay weights (xi=0.0065)
│   │   ├── Convergence guard (falls back to Poisson if non-convergent)
│   │   └── Sparse-team warning (< 5 appearances)
│   └── XGBoost Classifier (Under 1.5)
│       ├── 18 leakage-free features
│       ├── Temporal train/test split (no shuffling)
│       ├── scale_pos_weight for class imbalance
│       ├── Platt scaling probability calibration
│       └── Lazy SHAP explanations (per-match, cached)
│
├── Value Engine
│   ├── Ensemble: 50% XGB + 30% DC + 20% Poisson
│   ├── Odds margin stripping (Power method via scipy.optimize.brentq)
│   ├── Edge = ensemble_prob − implied_prob
│   ├── Portfolio Kelly with correlation discount
│   │   └── Same-league same-day: 2 bets=70%, 3+=50%
│   └── Hard cap: max 5% of bankroll per bet
│
├── Adaptive Learning
│   ├── Online weight updates per graded pick
│   ├── Asymmetric signal: +1.0 wins, −0.5 losses
│   └── Weights normalized after each update
│
└── UI (6 tabs)
    ├── 🎯 Top Picks — 6 bet types, confidence gates
    ├── 🎰 Under 1.5 Value — real odds + model ensemble
    ├── 🏆 Results — auto-graded, Wilson CI on accuracy
    ├── 🧠 AI Brain — weights + model status
    ├── 🔧 Pipeline — per-source health dashboard
    └── ⚙️ Settings — timezone, keys, maintenance
```

---

## Data Flow — First Run

On first run, the app immediately starts accumulating match history from ESPN. The Under 1.5 XGBoost model requires **300 labeled matches** before training. This data is collected automatically as the app scans fixtures across 75+ leagues.

**Day one behaviour:**
- Multi-bet picks (Top Picks tab): works immediately
- Under 1.5 value engine: shows progress bar, activates once data threshold met
- Dixon-Coles: activates per-league once ≥150 matches accumulated

Data persists in SQLite at `/tmp/zeus_v4.db` (ephemeral on Streamlit Cloud — resets on redeploy, not on sleep cycle).

---

## Honest Limitations

1. **No batch historical bootstrap** — data accumulates organically from live scanning. The XGBoost model becomes active after sufficient data (typically 2–3 days of continuous scanning).

2. **The Odds API free tier = 500 req/month (~16/day)** — Zeus uses one batched call per league per 15 minutes, prioritising leagues with upcoming fixtures. This is enough for 5–10 leagues per day.

3. **Dixon-Coles on sparse data** — if fewer than 150 matches are stored for a league, DC falls back to Poisson. The UI clearly shows which model was used.

4. **SHAP is slow** — computed on-demand only when the user clicks "Load SHAP" for a specific match. Never computed on page render.

5. **ROI not shown until n≥100 picks** — this is intentional. Earlier ROI figures are statistically meaningless (high binomial variance).

6. **Model spread ≠ confidence interval** — the ±X% displayed next to ensemble probability is the standard deviation across tree predictions. It measures model agreement, not a calibrated 80% CI.

---

## Deployment Constraints Respected

| Constraint | How Zeus v4 handles it |
|-----------|------------------------|
| 1GB RAM | No large model libraries (no torch, transformers, catboost) |
| Ephemeral filesystem | SQLite in /tmp/, cache_data TTLs, graceful re-bootstrap |
| No background threads | Everything triggered by Streamlit reruns |
| No runtime pip | All deps in requirements.txt |
| Cold start <45s | First tab renders from ESPN cache or fast API call |
| No AgGrid | Native st.dataframe + column_config throughout |

---

## Licence

Personal/educational use. Not financial advice. Always verify odds independently before placing any bet.
