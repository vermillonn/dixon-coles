# Dixon-Coles 0-0 model, split by half

P(0-0 FT) = P(0-0 in H1) × P(0-0 in H2 | level at HT), fitted per league on football-data.co.uk data
(E0, E1, SP1, I1, D1). Everything lives in `dixon_coles_00.ipynb`; it downloads the CSVs into
`data/raw/` on first run (not committed). `dixon_coles_00_original.ipynb` is the simulated-league version.

```
pip install -r requirements.txt
jupyter notebook dixon_coles_00.ipynb
```
