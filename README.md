# 0-0 pricing model

Prices the 0-0 correct score (plus Under 2.5 / BTTS) for football matches using football-data.co.uk data
(E0, E1, SP1, I1, D1 with team ratings; any division in `fixtures.csv` via the market component).

| notebook | role |
|---|---|
| `model.ipynb` | production model: data, Dixon-Coles (two-half + FT), market-implied model, stacker, pricing of upcoming fixtures, `edge()` |
| `model.ipynb` §9, §11 | in-play "half with most goals = 2nd half" model + live calculator (pre-match odds + minute/score/xG/shots/reds) |
| `backtest.ipynb` | walk-forward backtest, tuning on 2022/23, testing on 2023/24-2025/26, market comparison, assert-based tests; writes `results/tuned_params.json` |
| `dixon_coles_00_original.ipynb` | the original simulated-league version |

Run `backtest.ipynb` first (it loads `model.ipynb` via `%run`), then `model.ipynb`. Both download the CSVs into
`data/raw/` (not committed). Walk-forward runs are cached in `results/cache/` (~15 min cold).

```bash
pip install -r requirements.txt
```

**Test-season result (5,993 matches, log-loss on 0-0):** base rate 0.2344, FT Dixon-Coles 0.2311, two-half Dixon-Coles 0.2324,
calibrated market-implied 0.2288 (production), stack 0.2289. Full table: `results/summary.csv`.

**In-play 2nd-half model (test seasons, at half-time):** log-loss 0.5341 vs 0.5417 for the base rate by HT goals. 1st-half goals carry no extra information about the 2nd half beyond pre-match odds (`w_goals` = 0). Live-xG weighting is an untested default.
