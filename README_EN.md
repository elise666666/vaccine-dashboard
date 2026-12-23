# V3 Design D — English setup guide

Four fully self-contained, offline HTML dashboards:
- `v3_D_dark_en.html` — dark scientific presentation theme; English interface.
- `v3_D_light_en.html` — light academic/publication theme; English interface.
- `v3_D_dark_zh.html` — dark theme; Chinese interface.
- `v3_D_light_zh.html` — light theme; Chinese interface.

Open any HTML file in Chrome or Edge. No internet, Python, or build tools required. Use the sidebar to filter companies, find a company, or select a measure; the top tabs show overview, normalized capability heatmap, ranking robustness, exploratory scenarios, and research methodology. Export filtered results as CSV; use browser printing to save PDF.

Dataset: 30 companies×14 indicators from the uploaded workbook; composite cross-sectional measures mainly sourced during 2020–2024, not an annual 2020–2024 panel. Min–max normalize across *all* companies and reverse the D1 response-time indicator. Apply CRITIC and TOPSIS based on the full sample; filtering does not recompute weights.

Robustness: 5,000 draws with seed 20261127, randomly selecting one of 90 eligible 12-of-14 indicator subsets while covering all four indicator domains, then recomputing weights and rankings; median Spearman rho is 0.95017. Results are a fresh reproducible draw, not asserted to match every original thesis trial.

Exploratory scenario fixes B2=6.3417%, B3=8.2050%, D1=7.7409% and rescales remaining 11 baseline weights proportionally. These 30-company comparisons are **not** the formal 15-company thesis Section 5.3.7 result. Exhaustive six-class memberships and quantitative feature SHAP attributions are not integrated into this visual prototype; none are invented. The English company labels are presentation names and original labels are retained in the data JSON.

Validated: data dimensions, weighting sum, ZIP integrity and HTML generation. Actual browser end-to-end interaction testing remains outstanding.
