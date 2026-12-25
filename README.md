# Microbial-Fire-Feasibility

Analysis code and derived data for the manuscript:

> *Climatic and Remote-Sensing Predictors of Fire Intensity in Southeastern US Forests: A Multi-Source Feasibility Study*

## Repository contents

- `microbe_analysis.py` — NEON DP1.10081.002 16S/ITS processing, case-normalization, rarefaction, Shannon/richness, correlations, leave-one-unit-out sensitivity, and matched-row comparisons
- `samples_metrics_rare.csv` — rarefied site-month microbial metrics (35 site-months; 16S: 30, ITS: 35)
- `microbe_fire_next_month.csv` — microbial site-months joined to next-month fire intensity
- `microbe_fire_same_month.csv` — microbial site-months joined to same-month fire intensity
- `run_output_retain.txt` / `run_output_drop.txt` — pipeline run logs (below-target retained vs dropped)
- `microbe_reviewer_files.zip` — bundled copy of the files above

## Key results

| Comparison | LOO-location R² |
|---|---|
| Calendar-month climatology (full 396-row panel) | 0.193 ± 0.057 |
| RF, season only | 0.190 ± 0.058 |
| RF, season + LST | 0.141 ± 0.011 |
| Climatology on matched 30 rows | +0.259 ± 0.204 |
| Microbial RF on matched 30 rows | −0.034 ± 0.331 |

- Lagged ITS Shannon correlation: `r = 0.395, p = 0.019, n = 35`; without DELA: `r = 0.230, p = 0.230`; within TALL: `r = 0.156, p = 0.476`.
- Radius sensitivity (fire-free unit-months out of 396): 1 km = 389, 5 km = 331, 10 km = 245, 50 km = 1.

## Data sources

- **Fire**: NASA FIRMS VIIRS S-NPP Standard Processing (SP), 2014–2024
- **LST**: MODIS MOD11A2 via Microsoft Planetary Computer
- **Microbial**: NEON DP1.10081.002 (RELEASE-2026), sites TALL, DELA, LENO
- **Climate**: ERA5 (Copernicus CDS)

## Contact

Dr. C. M. Research Lab (`drcmresearchlab@gmail.com`)
