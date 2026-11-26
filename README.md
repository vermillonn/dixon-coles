# 0-0 pricing model

Prices the 0-0 correct score (plus Under 2.5 / BTTS) for football matches using football-data.co.uk data
(E0, E1, SP1, I1, D1 with team ratings; any division in `fixtures.csv` via the market component).

| notebook | role |
|---|---|
| `model.ipynb` | production model: data, Dixon-Coles (two-half + FT), market-implied model, stacker, pricing of upcoming fixtures, `edge()` |
| `backtest.ipynb` | walk-forward backtest, tuning on 2022/23, testing on 2023/24-2025/26, market comparison, assert-based tests; writes `results/tuned_params.json` |
| `dixon_coles_00_original.ipynb` | the original simulated-league version |

Run `backtest.ipynb` first (it loads `model.ipynb` via `%run`), then `model.ipynb`. Both download the CSVs into
`data/raw/` (not committed). Walk-forward runs are cached in `results/cache/` (~15 min cold).

```bash
pip install -r requirements.txt
```

**Test-season result (5,993 matches, log-loss on 0-0):** base rate 0.2344, FT Dixon-Coles 0.2311, two-half Dixon-Coles 0.2324,
calibrated market-implied 0.2288 (production), stack 0.2289. Full table: `results/summary.csv`.
