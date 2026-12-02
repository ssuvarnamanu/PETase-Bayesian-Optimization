# Bayesian optimization master analysis

One notebook aligned with BO analyses reported in the manuscript.

1. Historical BO campaign (qLogEI and qPI; five cycles), recorded conditions and cycle audit.
2. The retrospective BO setup repeated for five-cycle campaigsn across 30 independently seeded runs while keeping the constrained dataset and hold-out validation set fixed.
3. BO robustness to 20, 50, 100 initial experiments using random and space-filling initial sets (30 replications each).
4. Independent random and sequential-maximin space-filling screening (10,000 campaigns each).

## Run
Create a Python environment with the `requirements.txt` dependencies. Run Jupyter from the directory containing the notebook and `data/`, and run cells in order. The 180 BayBE robustness runs and 10,000 space-filling permutations can be time-consuming. Historical Bayesian-optimization replay is **opt-in**; the manuscript results are drawn from supplied recorded evaluations.

**Data:** The seven supplied CSVs are in `data/`; no external Excel files are required. Part III converts historical substrate disc-count values to g/L using 32 g/L per disc before matching; all 25 BO rows match uniquely and yield/selectivity values agree numerically. Output files are placed in `outputs/`.

## Validation performed for this master package
- Exact mapping of all 25 BO evaluations to the 237-condition candidate file confirmed after translating PET-disc count to substrate loading at 32 g/L per disc. Yield/selectivity matched within floating-point rounding.
- Part III random Monte Carlo campaign rerun: 10.15% within 25 evaluations; 119.7552 mean evaluations; median 121.

