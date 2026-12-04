# Freelance Rates 2026 Dataset

Free dataset of freelance hourly rates by profession and estimated total tax by state, published by [USA Freelance Calculator](https://usafreelancecalculator.com/).

## Contents

- `freelance-rates-2026.csv` — BLS OEWS hourly wages (25th percentile, median, 75th percentile) and converted freelance hourly rates for 7 professions.
- `state-tax-75k.csv` — Estimated total tax (federal + state) for a single freelancer earning $75,000, by state.

## Methodology

Freelance rates are converted from U.S. Bureau of Labor Statistics Occupational Employment and Wage Statistics (OEWS) May 2025 hourly wages using a multiplier of 2.8939:

`freelance rate = BLS hourly wage × 2.8939`, where `2.8939 = (2080 / 1150 billable hours) × (1.20 benefits / 0.75 tax gross-up)`

- 2080 = total working hours per year; 1150 = assumed billable hours per year.
- 1.20 = benefits load (health insurance, retirement, paid time off).
- 0.75 = tax gross-up factor.

Virtual Assistant uses BLS occupation 43-6014 (Secretaries and Administrative Assistants) as a proxy.

## Citation

If you use this dataset, please cite:

> Data: USA Freelance Calculator — https://usafreelancecalculator.com/freelance-hourly-rates-by-profession-2026.html

See `CITATION.cff` for machine-readable citation metadata.

## License

This dataset is licensed under the Creative Commons Attribution 4.0 International License (CC-BY-4.0). See `LICENSE` for details.
