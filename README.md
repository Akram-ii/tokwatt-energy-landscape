# TokWatt Energy Landscape

**An interactive notebook and Panel dashboard for exploring the energy used by AI inference.**

Built on **TokWatt v0.1.0**, an open, boundary-annotated database of published estimates of AI inference energy. The project turns 10 CSV tables into a guided analysis and a fully interactive dashboard so you can compare published estimates, see what each one counts, explore why they differ by orders of magnitude, and place them in environmental and everyday context.

**Data:** CC BY 4.0 · **Code:** MIT · **Database version:** 0.1.0

---

## Contents

- [What this project is](#what-this-project-is)
- [Who it is for](#who-it-is-for)
- [Problems it solves](#problems-it-solves)
- [What it does](#what-it-does)
- [Quick start — how to run it](#quick-start--how-to-run-it)
- [Using the dashboard](#using-the-dashboard)
- [Notebook tour](#notebook-tour)
- [Data tables](#data-tables)
- [What “harmonised” means](#what-harmonised-means)
- [Data preparation and missing data](#data-preparation-and-missing-data)
- [Reference values at a glance](#reference-values-at-a-glance)
- [Limitations and caveats](#limitations-and-caveats)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Troubleshooting](#troubleshooting)
- [Citation, sources and licence](#citation-sources-and-licence)

---

## What this project is

Published estimates of “how much energy one AI request uses” disagree by one to three orders of magnitude — and sometimes far more. Most of that disagreement is not about physics. It comes from:

- **What is counted:** only the accelerator, the whole server, idle capacity, data-centre overhead (PUE), or embodied hardware.
- **What the unit of work is:** a short chat answer, a long-document chat, a reasoning chain, an image, a short video, an agent task, a coding-agent session or a full developer-day of coding agents.
- **How the number was produced:** measured, modelled, derived from token counts, disclosed by a company, estimated with a heuristic, or taken from a lifecycle assessment.

TokWatt records each published estimate with its functional unit, measurement boundary, method, source locator and verification status, then provides reproducible harmonised reference values per task.

This repository contains:

- `tokwatt_energy.ipynb` — the guided, interactive analysis notebook (Plotly) and final Panel dashboard.
- `data/` — the ten curated TokWatt v0.1.0 CSV tables.
- Supporting documentation (`DATA_DICTIONARY.md`, `DATASHEET.md`, `CHANGELOG.md`).

---

## Who it is for

- **Researchers and analysts** comparing published AI energy figures on a like-for-like basis.
- **Journalists and communicators** who need traceable numbers rather than isolated claims.
- **Policymakers and energy analysts** exploring the link between per-request energy and fleet-level electricity demand.
- **Engineers and product teams** wanting to understand the drivers of inference energy and the effect of workload and location.
- **Teachers and students** looking for an interactive way to explore measurement boundaries, uncertainty and scale.

---

## Problems it solves

1. **Apples-to-oranges comparisons.** Two numbers in watt-hours can describe completely different things. The project makes the five boundary components explicit and offers both reported and harmonised energy.
2. **Hidden spread and uncertainty.** Rather than showing a single number, it preserves ranges, intervals, extreme values and within-task disagreement.
3. **Evidence quality is easy to miss.** It exposes which sources dominate the database, whether values are measured or modelled, how many independent sources support each task, and how boundaries are reported.
4. **Environmental data is sparse.** It shows reported water and CO₂e only where sources actually report them, without inventing values.
5. **Location matters for emissions.** It combines task energy with country-level grid carbon intensity and makes the difference between a clean and a dirty grid visible.
6. **Per-request numbers feel abstract.** It places inference energy on an everyday energy ladder and scales it to the “1 billion people” thought experiment.
7. **Individual estimates are hard to connect to the big picture.** It links estimate-level evidence to data-centre electricity demand and projections.
8. **Filtering and exploration were manual.** The Panel dashboard makes all estimate filters, country context, tables and CSV export interactive.

---

## What it does

### Guided interactive notebook

`tokwatt_energy.ipynb` walks through the database in 11 sections:

- **Sections 0–2:** setup, database inventory and the measurement boundary.
- **Sections 3–5:** the task landscape, within-task spread, method/token/model-access drivers and evidence strength.
- **Sections 6–9:** reported carbon and water, grid carbon intensity by country, macro data-centre demand, and everyday-scale comparisons.
- **Section 10:** conclusions and limitations.
- **Section 11:** the interactive Panel dashboard.

The analysis contains **19 Plotly figures**. Every chart supports hover details, zooming and legend toggling, and many include dropdown selectors for switching metrics or scenarios.

### Interactive Panel dashboard

Section 11 composes the estimate-level views into a **Panel** application served from the same notebook. It includes:

- A **searchable country selector** and a **clickable choropleth map** in the sidebar.
- A **KPI strip** summarising the filtered evidence and selected grid.
- Six tabs: **Landscape, Drivers, Evidence, Carbon & water, Macro, Everyday**.
- **19 interactive charts**, interactive tables and a **CSV download** of the selected estimates.
- Linked filtering: the sidebar filters update every compatible chart and table together.

### Country-aware carbon views

The dashboard lets you set a country context by searching or clicking the map:

- The sidebar map highlights the selected country.
- The grid map, grid-intensity distribution and country-adjusted CO₂e views respond to the selection.
- “World” uses the **median grid intensity across all 220 rows (468 gCO₂e/kWh)** as a global proxy.
- Country-adjusted CO₂e is a **derived scenario**: selected energy ÷ 1,000 × selected grid intensity. It is not a reported country-specific measurement.
- The 134 estimate rows are **not country-tagged**, so country selection does **not** filter which estimates are shown.

### What the dashboard does not do

- It does not modify `data/`.
- It does not fetch live grid, macro or source data from the internet.
- It does not assign countries to estimates.
- It does not impute missing values or recalculate harmonisation factors.
- It does not replace the cited sources or the dataset documentation for interpretive decisions.

---

## Quick start — how to run it

### Requirements

- A recent Python 3 environment.
- The packages in `requirements.txt`:
  - `numpy>=2.0`
  - `pandas>=2.2`
  - `plotly>=6.0`
  - `panel>=1.11`
  - `jupyter>=1.0`

### 1. Create an environment and install dependencies

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Run the guided notebook

```bash
jupyter lab tokwatt_energy.ipynb
```

or:

```bash
jupyter notebook tokwatt_energy.ipynb
```

Select the kernel that uses the environment where you installed the requirements, then run all cells. Sections 0–10 contain the guided analysis; Section 11 renders the Panel dashboard inline. The notebook already contains saved outputs, but re-running all cells regenerates every chart and the dashboard.

To execute the whole notebook headlessly and refresh its saved outputs:

```bash
jupyter nbconvert --to notebook --execute --inplace tokwatt_energy.ipynb
```

### 3. Serve the dashboard as a standalone app

```bash
panel serve tokwatt_energy.ipynb --show
```

Panel will start a local web server (by default at `http://localhost:5006/tokwatt_energy`) and `--show` opens it in your browser. To choose a different port:

```bash
panel serve tokwatt_energy.ipynb --port 5007 --show
```

For a remote machine or container:

```bash
panel serve tokwatt_energy.ipynb --address 0.0.0.0 --port 5006
```

Then open `http://<your-host>:5006/tokwatt_energy` from your browser. If you use a reverse proxy, make sure WebSocket forwarding is enabled.

> **Internet note:** Plotly’s browser library is normally loaded from the Plotly CDN in notebook/Panel views. The CSVs themselves are local and require no network access. If you need fully offline rendering, configure Plotly/Panel to use local assets.

---

## Using the dashboard

### Sidebar controls

| Control | What it does |
|---|---|
| **Country** | Searchable list containing `World` plus the 212 country/region names that have ISO codes. Sets the grid-carbon context and derived CO₂e calculations. |
| **Country map** | Click a country to select it. The selected country is outlined. Clicking does not filter the estimate table rows. |
| **Task family** | Filter to one or more of Text, Agentic, Image, Video or Classic ML. Task options update to match. |
| **Task** | Filter to specific task labels. |
| **Source** | Filter to specific source IDs. |
| **Method** | Filter by reported method (Measured, Modelled, GPU ×2 heuristic, Estimated from tokens, Disclosed, LCA, Secondary report). |
| **Energy metric** | Switch between **Harmonised** (default) and **Reported** energy for estimate-level charts and derived CO₂e. |
| **Measured rows only** | Keep only rows whose method is directly measured. |
| **Minimum sources per task** | Slider from 1 to 5 to keep only tasks whose reference set has at least that many independent sources. |
| **Search** | Free-text search over estimate ID, source ID, model and task label. |
| **Reset filters** | Restores all filters, the country selection, summary metric and everyday scale to defaults. |

### KPI strip

The summary strip at the top reports filtered values for:

- Estimates
- Tasks
- Sources
- Median selected energy (Wh)
- Measured share (%)
- Water / CO₂e reporting rows
- Grid carbon intensity for the selected country (or World median)

### Dashboard tabs

| Tab | Views |
|---|---|
| **Landscape** | Every estimate by task (box plot, log scale); method profile showing median and p10–p90 range per method; reference value per task with a selectable summary and reported range; within-task spread (max/min ratio). |
| **Drivers** | Median energy by **categorical** output-token bucket with p25–p75 error bars (buckets: ≤300, 301–500, 501–1k, 1–1.5k, >1.5k; unused buckets omitted); static energy-per-million-token bar chart from the six token factors. |
| **Evidence** | Estimate counts per source stacked by task family; estimates vs independent sources per task; boundary-component coverage; measurement-method mix per source; selected-estimates table; download button for the filtered estimates as `tokwatt_selected_estimates.csv`. |
| **Carbon & water** | Full-range country grid-carbon map; grid-carbon distribution with p10/median/p90 and the selected country line; country-adjusted CO₂e bar chart and table; reported water-intensity bars with the WUE reference line; implied carbon-intensity table; all reported environmental rows. |
| **Macro** | Full-width heatmap of data-centre electricity demand by source/region and year (point estimates and ranges; hover for details); stacked bar chart of AI-optimised vs conventional server electricity (2025–2027). Global/static: not affected by estimate filters. |
| **Everyday** | Energy ladder placing selected AI tasks among everyday reference activities; 1-billion-people rule chart showing average GW for 1, 10 or 100 tasks per person per day against a 1 GW reactor line. |

Notes:

- **Reference values are not recomputed from filtered estimates.** The task summary uses the curated `task_defaults.csv` rows, restricted to the tasks that remain after filtering. The summary selector switches between Reference median, Geometric mean and Median of all rows.
- **Token factors are static reference data** from the six-row `token_factors.csv` table.
- **Macro charts are global reference charts** and do not respond to the estimate filters.
- **Tables** use Tabulator with local pagination; the selected-estimates download reflects the active filters in the selected energy metric.

---

## Notebook tour

| Section | Topic |
|---|---|
| 0 | Setup: load the ten CSVs, plotting style, task taxonomy merge. |
| 1 | Meet the database: table inventory, evidence by source, evidence behind each task. |
| 2 | The measurement boundary: five components and what harmonisation changes. |
| 3 | The task landscape: six orders of magnitude, reference values and within-task disagreement. |
| 4 | What drives the spread: method, output tokens and token-level factors. |
| 5 | How solid the evidence is: source × method and intervals. |
| 6 | Carbon and water where reported. |
| 7 | Around the world: grid carbon intensity, distribution and task × grid sensitivity. |
| 8 | Zooming out: data-centre demand, forecasts and server electricity mix. |
| 9 | Everyday perspective: the energy ladder and the “1 billion people” rule. |
| 10 | Conclusions and limitations. |
| 11 | Interactive Panel dashboard. |

---

## Data tables

All files are UTF-8 CSV with a header row. Empty cells mean “not reported” or “not applicable”. Energy values are in watt-hours (Wh).

| File | Rows × Columns | Contents |
|---|---:|---|
| `data/estimates.csv` | 134 × 38 | One row per published estimate: task, model, hardware, tokens, energy with interval, boundary components, method, harmonisation, CO₂e/water where reported, data period, locator, verification, notes. |
| `data/sources.csv` | 22 × 14 | Bibliographic records: short name, title, authors, year, source type, peer review, venue, URL, DOI, notes. |
| `data/tasks.csv` | 20 × 6 | Task taxonomy: task ID, family (text, agentic, image, video, classic), label, description, reference-set rule, in-app flag. |
| `data/task_defaults.csv` | 19 × 16 | Precomputed per-task reference values: central, low/high range, geometric mean, median of all rows, counts, estimate IDs, rule/parameters. |
| `data/token_factors.csv` | 6 × 8 | Energy per million tokens for input, output, cache-read and blended token types from published factors. |
| `data/macro.csv` | 31 × 15 | Data-centre electricity, power demand, server electricity and related indicators from IEA, Gartner and LBNL with units, year, kind and scenarios. |
| `data/grid_carbon.csv` | 220 × 5 | Life-cycle grid carbon intensity (gCO₂e/kWh) by region/country and year; 212 rows have ISO codes, 8 are aggregates without ISO codes. |
| `data/equivalents.csv` | 10 × 7 | Everyday reference energies and their basis/units. |
| `data/boundary_components.csv` | 5 × 3 | Vocabulary and allowed values for the five measurement-boundary components. |
| `data/parameters.csv` | 5 × 4 | Harmonisation and scenario parameters: accelerator-to-full factor, PUE reference, WUE, default electricity price and reactor unit. |

Key counts:

- **134 estimates** from **13 sources** across **20 tasks** in **5 task families**.
- **19 tasks** have reference values in `task_defaults.csv`; **44 estimates** are in reference sets.
- **132 estimates** have an energy value (reported and harmonised).
- **96 estimates** have positive output tokens and energy for the token analysis.
- **3 estimates** report both water and energy; **2** report both CO₂e and energy; **4** report either water or CO₂e.
- **220 grid-carbon rows:** 220 used in the distribution (including 8 aggregates and one zero value), 212 used in ISO-coded maps.
- **10 data-centre electricity rows** and **6 AI/conventional server electricity rows** in `macro.csv`.

See `DATA_DICTIONARY.md` for column-level definitions and `DATASHEET.md` for collection, provenance, intended use and preprocessing details.

---

## What “harmonised” means

Each estimate in `estimates.csv` has two energy fields:

- `energy_wh` — the value as reported by the source, on that source’s own measurement boundary.
- `energy_wh_harmonized` — the reported value multiplied by a documented boundary adjustment:

```text
energy_wh_harmonized = energy_wh × harmonization_factor
```

The factor takes three values in v0.1.0:

| Factor | Meaning | Rows |
|---:|---|---:|
| 1.00 | Left unchanged | 110 |
| 1.13 | PUE / data-centre overhead scaling | 19 |
| 1.72 | Accelerator-only → comprehensive boundary scaling | 3 |

Notes:

- Two rows have no energy value (`TWE0126` and `TWE0128`) and therefore no harmonised energy; one of those also lacks a harmonisation factor.
- Harmonised energy is a **transparent scenario adjustment** to align known boundary differences. It is not “measured truth”, “cleaned data”, or an imputation.
- It does not fill every missing component: embodied hardware and idle capacity remain absent or unquantified in most rows. It also cannot remove differences in hardware efficiency, batching, model size or utilisation.
- The multipliers are documented in `data/parameters.csv` (`PUE_REF = 1.13`, `F_ACCELERATOR_TO_FULL = 1.72`).
- The notebook uses the precomputed `energy_wh_harmonized` and `harmonization_factor` columns; it does not recalculate them.
- In the dashboard, the **Energy metric** switch chooses Harmonised or Reported energy for estimate-level charts and derived CO₂e. The curated reference values in `task_defaults.csv` remain fixed.

---

## Data preparation and missing data

The CSV tables in `data/` are treated as already-curated source tables. The notebook loads them with pandas, never writes back to `data/`, and performs only light, chart-specific preparation:

- Merges the task taxonomy (`family`, `label`) onto estimates.
- Derives display labels and method groups.
- Drops rows missing the specific fields a chart needs.
- Filters to positive tokens/energy when a log axis requires it.

It deliberately does **not** perform:

- deduplication,
- missing-value imputation,
- outlier trimming or winsorising,
- raw unit conversion,
- recomputation of harmonised energy or `task_defaults.csv`.

Examples of per-chart exclusions:

| View | Rows used / rule |
|---|---|
| Energy charts | 132 rows with a harmonised or reported energy value |
| Token analysis | 96 rows with positive `tokens_out` and energy |
| Water chart | 3 rows with both `water_ml` and `energy_wh` |
| Implied carbon table | 2 rows with both `co2e_g` and `energy_wh` |
| All environmental rows | 4 rows reporting either `water_ml` or `co2e_g` |
| Country grid map | 212 rows with ISO codes |
| Grid distribution/extremes | All 220 grid rows, including 8 aggregates and one zero value |
| Data-centre macro heatmap | 10 rows for `data_centre_electricity`; range-only cells use their midpoint for colour and show the range |
| Server electricity mix | 6 rows for AI-optimised and conventional server electricity, 2025–2027 |
| Energy ladder | 19 task reference values + 8 everyday equivalents (`TWQ01`–`TWQ08`) |

Extreme values are intentionally retained. For example, grid carbon intensity includes 0 gCO₂e/kWh (Central African Republic) and 1,306.3 gCO₂e/kWh (Turkmenistan). The notebook’s exploratory world map caps its colour scale at 800 for readability; the dashboard map uses the full 0–1,306.3 range.

---

## Reference values at a glance

Selected harmonised task reference values from `data/task_defaults.csv` (median of the curated reference set; range = widest reported interval):

| Task | Central (Wh) | Range (Wh) | Estimates | Sources |
|---|---:|---:|---:|---:|
| Text classification | 0.00226 | 0.00113 – 0.00339 | 1 | 1 |
| Short chat answer | 0.34 | 0.16 – 0.99 | 7 | 5 |
| Generate one image | 1.22 | 0.63 – 12.98 | 3 | 2 |
| Chat over a long document | 2.88 | 2.45 – 5.97 | 3 | 2 |
| Reasoning answer | 4.74 | 1.14 – 34.0 | 10 | 2 |
| Generate one short video | 123.7 | 4.28 – 944.4 | 3 | 2 |
| One task delegated to an AI agent | 150 | 60 – 290 | 1 | 1 |
| One coding-agent session | 320.5 | 41 – 1,200 | 2 | 2 |
| One developer-day of coding agents | 2,150 | 1,200 – 5,900 | 2 | 2 |

Reference values span roughly six orders of magnitude. Many tasks rely on a single source and should be treated as indicative anchors rather than settled measurements.

---

## Limitations and caveats

- **Curated sample, not a census.** TokWatt v0.1.0 covers 134 estimates from 13 sources, mostly from 2023–2026; it is not exhaustive.
- **Concentrated evidence base.** 91 of 134 rows (68%) come from one source, the Jegham et al. 2025 benchmark. Most source–task combinations are thin.
- **Mostly modelled.** Approximately 73% of rows are modelled and 16% are measured; the largest claims rely on token-log models, not direct measurements.
- **Single-source tasks.** 12 of the 19 tasks with reference values rest on a single source.
- **Agentic uncertainty.** Agent estimates rely on token counts and per-token factors; cache-read assumptions and workload definitions are major unknowns.
- **Video coverage.** Video estimates come from open models at modest resolutions, not frontier closed video systems.
- **Harmonisation is boundary-only.** It does not remove differences in utilisation, hardware, batching or model size, and does not impute missing boundary components.
- **Environmental reporting is sparse.** Only a handful of estimates report water or CO₂e; absence means “not reported”, not zero.
- **No country labels on estimates.** Country-adjusted CO₂e is a derived grid-intensity scenario, not a reported measurement.
- **Macro data are static and global.** The macro heatmap and server-mix chart do not respond to estimate filters or country selection.
- **Log scales and extreme values.** Charts intentionally show orders of magnitude; values include a zero and very high grid intensities.
- **Not for ranking products or compliance.** Nothing here should be used to rank named commercial products or as audited/regulatory reporting.

---

## Project structure

```text
tokwatt-energy-viz/
├── tokwatt_energy.ipynb     # guided analysis (Sections 0–10) + Panel dashboard (Section 11)
├── requirements.txt         # Python dependencies
├── README.md                # this guide
├── DATA_DICTIONARY.md       # column-by-column data definitions
├── DATASHEET.md             # motivation, collection, preprocessing, intended use
├── CHANGELOG.md             # version history
└── data/                    # the ten TokWatt v0.1.0 CSV tables
    ├── estimates.csv
    ├── sources.csv
    ├── tasks.csv
    ├── task_defaults.csv
    ├── token_factors.csv
    ├── macro.csv
    ├── grid_carbon.csv
    ├── equivalents.csv
    ├── boundary_components.csv
    └── parameters.csv
```

---

## Documentation

- **`DATA_DICTIONARY.md`** — definitions of columns, derived fields, units and missing-value conventions for every CSV.
- **`DATASHEET.md`** — why the dataset was created, how sources were collected and verified, preprocessing, intended and non-intended uses, maintenance.
- **`CHANGELOG.md`** — version history.
- **`tokwatt_energy.ipynb`** — executable documentation; markdown cells explain each analytical step and takeaway.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: No module named 'panel'` / `'plotly'` | Activate the correct environment and run `pip install -r requirements.txt`. |
| `panel serve` says the port is already in use | Choose another port, e.g. `--port 5007`. |
| Notebook plots are blank or Panel widgets do not render | Restart the kernel and run all cells after installing dependencies. Check browser console/network access to the Plotly CDN. |
| Panel dashboard does not update when served remotely | Ensure the browser can reach the host/port and, behind a reverse proxy, that WebSocket forwarding is enabled. |
| Filters hide all charts | Click **Reset filters** in the sidebar; the checkbox, search, task/source filters and minimum-sources slider all apply together. |
| Country selection does not change the list of estimates | Expected: `estimates.csv` has no country column; country selection drives grid-carbon views and derived CO₂e only. |
| Need to confirm execution after edits | Run `jupyter nbconvert --to notebook --execute --inplace tokwatt_energy.ipynb` and check for errors. |

---

## Citation, sources and licence

**Database citation:**

> Bahi, A. (2026). *TokWatt: an open, boundary-annotated database of AI inference energy* (v0.1.0) [Data set]. CC BY 4.0.

Project links from the notebook:

- GitHub: https://github.com/AraoufBh/tokwatt
- Kaggle: https://www.kaggle.com/datasets/abderaoufbahi/tokwatt-ai-inference-energy-database
- Paper DOI: https://doi.org/10.48550/arXiv.2610.39846

**Licences and attribution:**

- TokWatt data (`data/`) © the TokWatt authors, released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Grid-carbon data derive from Our World in Data / Ember (CC BY 4.0).
- Code in this repository is released under the MIT licence.
- Published estimates remain attributable to their original authors; always cite the underlying source listed in `sources.csv` when using a specific figure.
