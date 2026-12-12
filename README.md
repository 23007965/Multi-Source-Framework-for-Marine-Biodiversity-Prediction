# An Explainable Multi-Source Framework for Marine Biodiversity Prediction

Code, data and results for the paper **"An Explainable Multi-Source Framework for Marine Biodiversity
Prediction Using Oceanographic, Fisheries and Environmental DNA Data"**
(P. Parthiban, Venkatanathan P. R., Dr. Shanmuga Priya S, Mr. Dhinesh Kumar K S; Saveetha Engineering College, Chennai).
The final paper is in [`paper/`](paper/Final_Paper_Multi_Source_Marine_Biodiversity.pdf).

**Task.** Predict fish **species richness** per eDNA sampling event in the **Belgian North Sea**
(166 events, 9 stations, Aug 2021 – Aug 2023) from three data sources:

| Source | Provider | Features |
|---|---|---|
| eDNA metabarcoding (MiFish 12S) | ILVO / VLIZ (GBIF) | 6 |
| Oceanographic reanalysis | Copernicus Marine (CMEMS), NW Shelf, ~7 km, monthly | 7 |
| Fisheries trawl surveys | ICES DATRAS, NS-IBTS | 4 (regional seasonal aggregation) |

**Method.** Ridge regression, Leave-One-Station-Out (LOSO) cross-validation, α chosen by station-grouped
inner CV, linear SHAP for modality attribution, and temporal controls (period / calendar-quarter dummies).
Cross-regional check on the Canadian Scotian Shelf (n = 54, leave-one-out).

## Quick start

```bash
git clone https://github.com/<your-username>/Multi-Source-Framework-for-Marine-Biodiversity-Prediction.git
cd Multi-Source-Framework-for-Marine-Biodiversity-Prediction
pip install -r requirements.txt
python src/run_all.py          # about 1 minute, fully deterministic
```

Or in Google Colab: open `notebooks/run_in_colab.ipynb` → *Runtime ▸ Run all*.

`run_all.py` runs the Belgian and Canadian analyses, regenerates the figures and finishes with
`check_reproduction.py`, which compares 22 numbers from the paper (Tables I, II, III, VI and the SHAP split)
with your run and prints `22/22 paper numbers reproduced`.

> **Use the pinned versions.** `requirements.txt` pins `scikit-learn==1.7.2`. Newer scikit-learn
> releases assign the inner CV folds slightly differently; with them 8 of the 22 numbers shift in the
> 3rd decimal (e.g. the period-dummy Wilcoxon *p* becomes 0.301 instead of 0.203). The conclusions do not
> change, but the numbers no longer match the paper. This was tested with pandas 2.3 and 3.1.

## Main results (Belgian North Sea, LOSO)

| Model | Features | Pooled R² | Fold R² (mean ± sd) |
|---|---|---|---|
| E (eDNA only) | 6 | 0.6980 | 0.6164 ± 0.2455 |
| O (ocean only) | 7 | −0.0846 | −0.3095 ± 0.6016 |
| E+O | 13 | 0.7159 | 0.6387 ± 0.2161 |
| E+O+F_point (old haul matching) | 20 | 0.7190 | 0.6328 ± 0.2295 |
| **E+O+F_reg (proposed)** | 17 | **0.7315** | 0.6621 ± 0.2055 |
| E+O+Period dummies (control) | 17 | 0.7275 | 0.6574 ± 0.2125 |
| E+O+Calendar-quarter dummies (control) | 21 | 0.6829 | 0.5896 ± 0.3175 |

Proposed model: RMSE 3.577, MAE 2.731 species over 166 out-of-fold predictions.

* Significance (Wilcoxon over the 9 stations): proposed vs E, p = 0.012; vs E+O, p = 0.020; **vs period dummies, p = 0.203 (not significant)**.
  The fisheries gain is statistically indistinguishable from simply knowing which survey period an event falls in.
* SHAP modality share: eDNA 59.4 %, ocean 19.6 %, fisheries 21.0 %.
* Station R² ranges from 0.117 (station 700) to 0.810 (ZG02); 8 of 9 stations are above 0.55.
* Canada (n = 54): eDNA only R² = 0.531 beats the three-source model (0.439). Fusion does not help when n is small and sources are not independent.

## Repository layout

```
├── data/                         input data (see data/README.md and DATA_SOURCES.md)
│   ├── harmonized_dataset.parquet                 166 eDNA events + CMEMS ocean + point-matched fisheries
│   ├── datras_nsibts_unaggregated.zip             raw ICES DATRAS NS-IBTS export (haul HH + catch HL records)
│   └── canada_integrated_modeling_dataset.csv     Scotian Shelf, n = 54
├── src/
│   ├── pipeline.py               data loading, regional fisheries aggregation, LOSO + inner CV
│   ├── run_belgian.py            Table I, significance tests, predictions, SHAP
│   ├── run_canada.py             Canada leave-one-out (Table VI)
│   ├── make_paper_figures.py     Fig. 1, 3 and 4 from results/*.csv
│   ├── check_reproduction.py     compares results with the numbers printed in the paper
│   └── run_all.py                runs everything above
├── notebooks/run_in_colab.ipynb
├── results/                      all CSV tables + diagnostics.json (committed output of run_all.py)
├── figures/                      figures used in the paper (+ two quick-look plots)
├── paper/                        final paper (PDF)
├── DATA_SOURCES.md               provenance of every data file
└── NOTES.md                      known limitations and what is deliberately not included
```

| Paper element | File |
|---|---|
| Table I (model comparison + temporal controls) | `results/model_comparison.csv` |
| Table II (bootstrap CI + Wilcoxon) | `results/paired_station_tests.csv` |
| Table III (per-station R²) | `results/per_station_metrics.csv` |
| Table IV (prediction examples) | `results/loso_predictions_proposed_model.csv` |
| Table V (SHAP) | `results/shap_features.csv`, `results/shap_modality.csv` |
| Table VI (Canada) | `results/canada_loo.csv` |
| Fisheries indices (Fig. 1) | `results/regional_fisheries_features.csv` → `figures/fig1_input_features.png` |
| Fig. 3 / Fig. 4 | `figures/fig3_prediction_output.png`, `figures/fig4_shap_importance.png` |
| Fixed-α sensitivity check | `results/sensitivity_fixed_alpha.csv` |

## How the fisheries aggregation works

Matching single trawl hauls to eDNA events (≤ 50 km, ≤ 90 days) left only 13 usable hauls. Instead, all hauls of the
Belgian sector (50.8–52.0 °N, 1.5–4.0 °E) in each NS-IBTS survey period (year × quarter) are pooled into four indices
(taxa richness, Shannon diversity, catch records per haul, number of hauls), and every eDNA event receives the
indices of its nearest survey period (0–3 months away). The DATRAS export stacks haul (HH) and catch (HL) rows under one
header and HL rows carry no coordinates, so the sector filter is applied to HH and carried to HL through the haul key
(`regional_fisheries` in `src/pipeline.py`). Only **5 distinct** fisheries value-sets reach the 166 events, which is why
the period-dummy control matters.

## What is not in this repository

* **The step that built `harmonized_dataset.parquet`** from the raw ILVO eDNA tables and the CMEMS NetCDF files is not
  included (those raw files are not in the repository). Everything from that parquet onwards is reproducible.
* **The North Sea cross-regional and Arabian Sea analyses** mentioned as "exploratory" in the paper. The paper itself says the
  North Sea result could not be reproduced; see `NOTES.md`.

## Licence

Code: MIT (`LICENSE`). Data: original provider terms, see `DATA_SOURCES.md`.
