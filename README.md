# Scoured Bent Screener

A browser tool for the seismic screening of scour-critical bridge bents. A journal paper describing the method will be cited here once it is published.

Open `index.html` in any modern browser, or use the online version at https://scoured-bent-screener.github.io/. Everything runs in the browser; nothing is uploaded.

## What it does

| Panel | Output |
|---|---|
| **Assess a bent** | For a bent type (single column on a pile group, pile-extension bent, multi-column bent on pile caps or on spread footings), a soil (sand, clay or liquefiable sand), a measured scour depth and the design rock PGA of the site: the probability that the foundation and the column reach serviceability (first repairable damage), the damage-migration depth (the scour depth beyond which the foundation is damaged before the column), the scour depth at which foundation damage reaches your acceptable probability (a seismic trigger for the scour Plan of Action), and a recommended action. The soil parameter (friction angle, undrained strength or (N1)60), pile diameter or footing width, pile-group p-multiplier and the state of the sand after scour can be changed. Depths are shown in m and ft. A bridge can be found by its NBI structure number, and a one-click summary can be copied into the bridge file. |
| **Screen a list of bridges** | Paste or load a CSV (`id, scour_m, pga_g` and optional `bent, soil, phi, su_kpa, n160, pile_d_m, footing_b_m, pm, sand`) and get the probabilities, migration depth, trigger depth and action for every bridge; copy or download the results. |
| **3D view** | The selected bent type in the selected soil at a realistic river site (channel, banks with riprap and vegetation, animated water, box-girder deck and approaches) with an engineering cutaway below the riverbed. The bent is deformed at the first limit state for the chosen scour depth, with contour bands of lateral displacement or curvature, the original and scoured bed levels, the location of first damage, three camera views and two animations (load ramp to first damage, slowed cyclic sway). |
| **US inventory** | The 18,141 scour-critical bridges over water in the conterminous US (NBI 2025, item 113 = 0–3, culverts excluded), colored by the 1000-year rock PGA. Selecting a bridge passes its PGA to the assessment. |

## How the numbers are made

- Bent types (all proportioned to the Caltrans Seismic Design Criteria): a single 1.83 m column on a 4 × 4 group of 0.61 m drilled piles (the reference); a pile-extension bent of four 0.61 m piles continuing 5 m above the bed to a cap beam; two 1.22 m columns at 6.7 m, each on a 3 × 3 pile group; and two 1.22 m columns at 9.6 m on 7 m square spread footings embedded 3 m.
- Soils: sand (friction angle 30–40°, normally consolidated or keeping its pre-scour stresses), clay (Matlock p-y, su = 15–100 kPa; 60–150 kPa under footings), and liquefiable sand (8 m loose layer, (N1)60 = 6–20, simplified Idriss–Boulanger triggering with the liquefied p-multiplier of Boulanger et al. 2003).
- Model: OpenSeesPy fiber-section beam-on-nonlinear-Winkler-foundation models (PySimple1 p-y springs; QzSimple1/TzSimple1 bearing and sliding under footings), depth-varying free-field input from one-dimensional equivalent-linear site response.
- Analyses: 11 processed California records (CESMD) at up to 8 intensities and 7 scour depths per bent-soil combination, plus 120 Latin-hypercube analyses per combination over the soil and foundation parameters — about 5,300 nonlinear time-history analyses in total. The foundation models were checked against four published load-test campaigns (Matlock's Sabine River piles in soft clay, Chai and Hutchinson's full-scale pile-extension columns, the Treasure Island blast-liquefaction pile test, and rocking-footing test series).
- The tool evaluates the same Gaussian-process surrogates as the paper (exported in `index.html`), one per bent-soil family, record by record, and finds the limit-state PGA and the migration depth with the same algorithm. The browser values match the Python implementation to five decimals.

## Limits

General (uniform) scour only; transverse direction; one set of member sizes per bent type. The liquefaction treatment is a simplified total-stress approximation (no lateral spreading or dilation effects). Spread footings are analyzed to 3 m of scour (their embedment); deeper scour undermines the footing. Inputs outside the slider ranges are not supported. The hazard values are for site class BC (rock); amplification by the river deposits is handled inside the model by the site response of the soil column. This is a screening tool and does not replace a site-specific assessment.

## Data sources

- FHWA National Bridge Inventory 2025, https://www.fhwa.dot.gov/bridge/nbi/ascii2025.cfm (public domain).
- USGS revised 2023 National Seismic Hazard Model (CONUS 2023.R2): Altekruse JM, Powers PM, Milner KR (2026), mean hazard curves, USGS data release, https://doi.org/10.5066/P14VGAV4 (public domain). PGA for Vs30 = 760 m/s at 7% probability of exceedance in 75 years.
- Center for Engineering Strong Motion Data (CESMD), processed V2 records, https://www.strongmotioncenter.org.
- US Census Bureau cartographic boundary files 2023 (state outlines).

`data/nbi_scour_critical_pga.csv` lists every scour-critical bridge with its site PGA; `data/prototype_fragility.json` gives the fitted fragility functions of the reference bent, and `data/extended_fragility.json` those of the other bent-soil combinations. `data/annual_rates_reference_bent.csv` gives, for every scour-critical bridge, the annual rates of foundation damage (`rateF`) and of hidden foundation damage (`rateH`, foundation at its serviceability limit while the column has not yielded) for the reference bent at 0, 2, 4 and 6 m of scour in NC and OC sand, integrated over the USGS hazard curve of the site.

## License

Code: MIT license (see `LICENSE`). Data files are derived from public-domain US government sources; please cite the tool (see `CITATION.cff`) when you use it or the data.
