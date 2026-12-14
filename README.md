# Uganda Healthcare Electrification Using Energy Access Explorer

**Geospatial and techno-economic assessment for budget-constrained energy planning**

A data-driven framework for prioritizing healthcare electrification in Uganda using **[Energy Access Explorer (EAE)](https://www.energyaccessexplorer.org/about/)** and Python. The project integrates EAE geospatial indicators with healthcare facility records to assess energy access gaps, estimate potential population coverage, compare electrification technologies, and optimize investment allocation under a USD 1 million budget. The techno-economic model compares standalone solar PV with battery storage against grid connection with critical-load backup.

Developed as Case Study 4 for **04-782: Energy Data Analytics, Carnegie Mellon University**, November 2026.

## 1. Project background

Reliable electricity supports essential healthcare services, including lighting, refrigeration, diagnostics and maternity care. This case study considers how Uganda's Ministry of Health could prioritize electrification investments under a hypothetical **USD 1 million budget**.

The objective is to identify facilities recorded as having no electricity, compare estimated technology costs, and allocate limited resources to maximize potential healthcare population coverage. Alternative objectives examine facility count and equity.

## 2. Data

| Dataset | Records | Role in the analysis |
| --- | ---: | --- |
| `Uganda_Health_Facilities_Converted.csv` | 4,938 | Facility coordinates, clinical level, reported electrification status, modelled daily energy and peak power |
| `202611091344-eae-energy-access-potential-high-priority-areas.csv` | 243,316 | Spatial population estimates, solar irradiation (GHI), transformer proximity, relative wealth index and EAE priority classifications |

### Role of Energy Access Explorer (EAE)

Energy Access Explorer provides the spatial evidence used to connect healthcare demand with electricity supply opportunities. The project uses an exported EAE dataset containing population estimates, solar irradiation, transformer proximity, relative wealth index, and energy-access priority classifications. These indicators support facility-level spatial matching, catchment estimation, solar sizing, grid eligibility screening, equity-weighted optimization, and sensitivity testing of EAE priority areas. The subsequent costing and budget optimization are implemented in Python, rather than within EAE.

Both inputs were supplied for the case study. The EAE layer dates and original priority-weight configuration were not provided. Electricity status is reported rather than independently verified; energy demand is modelled, not metered.

## 3. Methodology

1. **Data preparation and screening:** audit facility records, electricity status and spatial input quality. Restrict investment candidates to HC II and HC III facilities recorded as having no electricity. Of 580 such facilities, 579 have valid inputs for costing.
2. **Spatial linkage:** match facilities to the approximately 1 km EAE lattice, within a 0.8 km distance tolerance. Assign population cells exclusively to the nearest mapped facility within 5 km, including facilities outside the candidate cohort, to avoid double-counting. Test a 2 km catchment as an alternative.
3. **Techno-economic modelling:** size solar PV, batteries and inverters using modelled daily energy, peak demand and GHI. Estimate grid extension/connection works and critical-load battery backup using transformer proximity. Grid eligibility is conditional on reported proximity of at most 2 km in the base case.
4. **Cost comparison:** compare five-year packages (capital costs, maintenance and grid electricity where applicable), selecting the lower-cost eligible technology. Calculate a separate 20-year discounted net present cost.
5. **Budget optimization:** use 0/1 knapsack dynamic programming, rounding package costs up to USD 100 blocks. Compare maximum population coverage, maximum facility count (population breaks ties), and equity-weighted population objectives.
6. **Sensitivity analysis:** re-optimize under alternative technology prices, grid distances, tariffs, battery autonomy, reserve levels, catchment radii and a strict EAE priority filter.

### Base-case assumptions

| Parameter | Assumed value |
| --- | --- |
| Total budget / contingency reserve | USD 1,000,000 / 5% |
| Package budget | USD 950,000 |
| PV installed cost (excluding battery and inverter) | USD 1,750/kWp |
| Battery / inverter cost | USD 400/kWh / USD 250/kW |
| PV performance ratio / battery depth of discharge | 80% / 80% |
| Standalone battery autonomy / delivery efficiency | 1 day / 90% |
| Grid line cost / route multiplier | USD 10,000/km / 1.2 |
| Grid connection works | USD 2,000/facility |
| Grid tariff | USD 0.20/kWh |
| Annual maintenance | 2% solar/backup CAPEX; 1% grid works CAPEX |
| Grid backup | 50% peak power, 25% daily energy share, 6 hours |
| Economic comparison | 5-year undiscounted package; separate 20-year NPC at 5% real discount |

These are scenario assumptions, not verified Uganda procurement prices. See the notebook and generated `results/assumptions.json` for the full model.

## 4. Key results

The population-coverage objective selects **89 health facilities**, with an estimated potential catchment population of **1.45 million**.

| Metric | Coverage portfolio |
| --- | ---: |
| HC II / HC III facilities | 88 / 1 |
| Standalone solar + storage | 88 |
| Grid + critical-load backup | 1 |
| Estimated potential catchment residents | 1,445,666 (approx.) |
| Capital expenditure | USD 851,665 |
| Five-year operating expenditure | USD 94,201 |
| Five-year package cost | USD 945,866 |
| Contingency reserve | USD 50,000 |
| Unallocated budget | USD 4,134 |
| Package cost per potential catchment resident | USD 0.65 |

### Alternative investment objectives

| Objective | Facilities | Potential catchment population | Five-year package cost |
| --- | ---: | ---: | ---: |
| Maximum population coverage | 89 | 1.446 million | USD 945,866 |
| Maximum facility count | 100 | 1.154 million | USD 945,836 |
| Equity-weighted coverage | 84 | 1.369 million | USD 946,338 |

The equity objective weights HC III facilities by 2 and facilities with negative Relative Wealth Index by 1.5; these are policy assumptions, not observed health benefits.

### Sensitivity findings

- Lower PV and battery prices increase estimated coverage to 1.69 million across 109 facilities.
- Increasing battery autonomy to two days reduces estimated coverage to 1.15 million across 65 facilities. This represents a different storage service level.
- Restricting candidates to EAE High/Medium-High priority areas selects 87 facilities covering approximately 1.11 million potential residents.
- A 2 km catchment radius reduces the estimated coverage to approximately 773,000 residents, reflecting a different population coverage definition.

The numerical results above were reproduced from the uploaded datasets using the notebook's computational cells in dependency order.

## 5. Repository structure

Suggested layout after renaming the uploaded files:

```text
uganda-healthcare-electrification/
├── README.md
├── uganda_spatial_technoeconomic_assessment.ipynb
├── Uganda_Health_Facilities_Converted.csv
├── 202611091344-eae-energy-access-potential-high-priority-areas.csv
├── assets/                         # Optional Uganda boundary GeoJSON
└── results/                        # Generated when the notebook runs
    ├── charts/                     # 15 editable SVG figures
    ├── facility_spatial_audit.csv
    ├── costed_candidates.csv
    ├── excluded_candidates.csv
    ├── portfolio_coverage.csv
    ├── portfolio_facility_count.csv
    ├── portfolio_equity.csv
    ├── portfolio_eae_priority_filter.csv
    ├── portfolio_summary.csv
    ├── county_summary.csv
    ├── sensitivity.csv
    ├── standard_archetypes.csv
    ├── grid_affordability.csv
    ├── assumptions.json
    ├── audit.json
    ├── source_manifest.json
    └── report_data.json
```

## 6. Getting started

### Requirements

- Python 3.10 or later
- NumPy
- pandas
- Jupyter Notebook / JupyterLab (IPython for displaying charts)

Install dependencies:

```bash
python -m pip install numpy pandas jupyter
```

### Run the analysis

1. Clone or download the repository and open a terminal in its root directory.
2. Place the two CSV datasets beside the notebook. Rename the EAE download to the exact filename shown in the repository structure (remove the upload suffix `(2)`). The health-facility input supports filename variations, but the standardized name is recommended.
3. **Notebook execution-order fix:** in the uploaded notebook, the cell beginning `# Rank districts by qualifying unelectrified facilities` uses `c` before it is defined. Move that cell below the cost-engine cell ending `c = costs(candidates, BASE)` before restarting the kernel and running all cells.
4. Launch Jupyter:

   ```bash
   jupyter notebook uganda_spatial_technoeconomic_assessment.ipynb
   ```

5. Restart the kernel and run all cells in order. Results are automatically written to `results/`.

The optional map outline can be placed at `assets/uganda_boundary.geojson`; the notebook works without it. The input hashes and Python/NumPy/pandas versions are exported to `results/source_manifest.json`.

## 7. Visualization and outputs

The notebook generates 15 SVG figures covering electricity-access gaps, regional distribution, population catchments, transformer proximity, technology costs, portfolio comparisons, budget allocation, geographic distribution and sensitivity scenarios. Facility-level CSVs preserve the evidence behind the shortlist.

After running the notebook, preview the following charts:

- [Budget breakdown](results/charts/08_budget_breakdown.svg)
- [Selected facilities map](results/charts/11_selected_sites_map.svg)
- [Sensitivity analysis](results/charts/12_sensitivity_population.svg)

## 8. Limitations and decision implications

- Population is a spatial proxy for potential healthcare coverage, not measured patients served, health outcomes, household connections or additional healthcare access.
- Straight-line catchments do not account for road networks, travel time, referral patterns or service-specific demand.
- Reported electricity status, transformer capacity, actual connection route and service reliability require local verification.
- The solar and grid options have different backup provisions; equivalent reliability has not been demonstrated. Annual irradiation does not capture seasonal or hourly solar variability.
- The spatial audit flags 3 unmatched facilities, 734 district-name discrepancies, 7 population cells with missing data and 93,993 unscored EAE cells.
- Costs are indicative planning values, and the optimization is exact only for the discretized budget and stated additive objective. It does not model shared grid infrastructure or regional quotas.

The resulting portfolio is a decision-support shortlist, not a final procurement or engineering design. Verify shortlisted facilities, electrical loads, local costs, utility capacity, maintenance responsibility and system performance before implementation.

## 9. References

- Sinclair Lecaros et al. (2023). *A GIS-Based Demand Assessment Methodology to Estimate Electricity Requirements for Health Care Facilities: A Case Study for Uganda*. World Resources Institute. [DOI](https://doi.org/10.46830/writn.21.00093)
- [Energy Access Explorer](https://www.energyaccessexplorer.org/about/). Spatial energy-access indicators.
- WHO, World Bank, IRENA and SEforALL (2023). [*Energizing health: accelerating electricity access in health-care facilities*](https://www.who.int/publications/i/item/9789240066984).
- Moner-Girona et al. (2021). *Achieving universal electrification of rural healthcare facilities in sub-Saharan Africa with decentralized renewable energy technologies*. Joule. [DOI](https://doi.org/10.1016/j.joule.2021.09.010)
- Carnegie Mellon University (2026). *04-782: Energy Data Analytics — Lecture 18: Healthcare Electrification*, October 29, 2026.

For additional provenance and assumptions, see the notebook's sources section. The references are those cited by the supplied project; external publications were not independently reviewed for this README.

## 10. Data and licensing

Confirm the source datasets' redistribution terms and course-material permissions before making the repository public. No software or data license has been specified in the supplied materials.
