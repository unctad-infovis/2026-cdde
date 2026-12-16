# CDDE data specification

Purpose: describe every input the dashboard needs, so UNCTAD Statistics can produce the files automatically from UNCTADstat and the dashboard can swap them in with minimal manual change. Written for the 2023–2025 update.

Status: draft. The "Proposed UNCTADstat source" column is a proposal based on the Data Centre's report metadata and has not yet been reconciled against the current numbers. Items marked **TBC** need confirmation from Statistics.

## 1. Conventions

- **Economy key:** ISO 3166-1 alpha-3 (`ISO3`), the Excel files have 195 economy rows, of which 191 end up with data in the JSON outputs. The files also carry numeric ISO (zero-padded text such as `004` in some files, integer `4` in others) and alpha-2. The converters read only the alpha-3 column, so the position of that column must stay fixed, or the new files should use named columns (preferred, see section 4).
- **Years:** the dashboard shows annual series 1995–latest, plus 3-year averages (currently 2012–2014 as the baseline and 2022–2024 as the latest). The update moves these to 2013–2015 (TBC) and 2023–2025.
- **Units:** trade values in million US$ at current prices; shares as fractions 0–1 in the Excel files (converters multiply by 100); GDP in million constant 2020 US$; population in thousands.
- **Rounding:** done by the converters, not required of the source data.
- **Commodity definition:** primary commodities incl. precious stones and non-monetary gold = SITC 0 + 1 + 2 + 3 + 4 + 68 + 667 + 971 (UNCTADstat product aggregate `A11`). Dependence = commodity exports / total (all allocated) merchandise exports; an economy is *commodity dependent* when the share is at least 60% (TBC that this is `A11 / TOTAL`).

## 2. Inputs, outputs and proposed sources

All outputs live in `public/assets/data/` and are loaded at runtime. "Input" is the Excel file in `data/` that the current converter reads.

### 2.1 Trade-derived (all from UNCTADstat report `US.TradeMatrix`, proposed)

`US.TradeMatrix` dimensions: Economies, Partners, Products (SITC, incl. aggregates `A11`, `A14`, `A04`, `TOTAL`), Flows (`01` imports, `02` exports), Years 1995–2025.

| Output | Input (sheet) | Needed columns | Transformation | Proposed query |
|---|---|---|---|---|
| `cdde_dependence_over_time.json` | `CommodityDependency.xlsx` | ISO3, one column per year (fraction) | ×100, 1 decimal, per ISO3 `[{year, pct}]` | exports `A11` / exports `TOTAL`, per year |
| `cdde_exports_over_time.json` | `CommodityExports.xlsx` | ISO3, one column per year (million US$) | ÷1000 → billion US$, 2 decimals | exports `A11`, per year |
| `cdde_imports_over_time.json` | `CommodityImports.xlsx` | ISO3, one column per year (million US$) | ÷1000, 2 decimals | imports of commodity aggregate (TBC: the file's definition lists SITC 0, 1, 2, 3, 4 and 667, not `A11` exactly) |
| `cdde_food_imports.json` | `FoodImports.xlsx` | ISO3, one column per year | ÷1000, 3 decimals | imports `A14` (SITC 0 + 22 + 4) |
| `cdde_energy_imports.json` | `EnergyImports.xlsx` | ISO3, columns named `Fuels, <year>` | ÷1000, 3 decimals | imports `A04` (SITC 3) |
| `cdde_net_imports.json` | `FoodNetImports.xlsx`, `EnergyNetImports.xlsx` | ISO3, two columns (baseline avg, latest avg) | 1 decimal; keys `food_early/recent`, `energy_early/recent` | (imports – exports) of `A14` / `A04` as % of total imports, 3-year averages |
| `cdde_dependence_map.csv`, `cdde_export_composition.json` | `Commodity dependence(MAPS).xlsx` | ISO3, ISO2, name, region, `SCD computed`, Agricultural, Energy, Mining, Manufactures (fractions, latest 3-year avg) | ×100; dominant group = largest of agri/energy/mining if dependence ≥ 60%, else `non-dependent` | exports by product group / total exports (group definitions in `Sources.xlsx`, TBC) |
| `cdde_leading_exports.json` | `Top3Commodities.xlsx` | ISO3, product label (SITC 3-digit, Rev. 3), percent; 3 rows per economy | grouped by ISO3, 1 decimal | exports by 3-digit SITC, 3-year avg, share of total exports, top 3 |
| `cdde_top_markets.json` | `Top3Destinations.xlsx` | ISO3, partner label, percent; 3 rows per economy | grouped by ISO3, 1 decimal | commodity exports by partner (EU27 as one partner), top 3, share of commodity exports |
| `cdde_profile_stats.json` | `CountryprofileMainFigures.xlsx` (`Sheet7`) | ISO3, leading commodity %, dependence %, leading market % | 1 decimal | derived from the three rows above |
| `cdde_ranking_indicators.json` | `Additional_Data_For_Comparison.xlsx` (3 sheets) | ISO3 (col B), value (col E) | 3 decimals; keys `commodity_exports`, `food_imports`, `energy_imports` (million US$, 3-year avg) | same as above, 3-year averages |

### 2.2 Aggregates and derived group tables (computed by the CDDE team today)

| Output | Input | Contents | Notes |
|---|---|---|---|
| `cdde_status_changers.json` | `Status_Change.xlsx` | Economies crossing the 60% threshold between the baseline and latest 3-year average (ISO3, name, old, new) | status derived in script; ISO2 and display-name fixes are hard-coded in the script |
| `cdde_dependence_movers.json` | `Change_IN-Dependence(10leading).xlsx` (`FINAL `) | 10 largest increases and 10 largest declines in dependence | same hard-coded ISO2 and name fixes; could be computed from `cdde_dependence_over_time` instead |
| `cdde_dependence_by_group.csv` | `Commo_Dep_by_Country_Group.xlsx` | per country group: counts of non-dependent, 60–80%, >80% economies | could be computed from per-economy dependence plus the country groupings |
| `cdde_dependence_by_level.csv` | `Commo_Dep_by_Country_Group(Right).xlsx` | per group: mean dependence; economy counts (37, 32, 44, 55, 48) are hard-coded in the script | same |
| `cdde_exports_by_region.csv` | `Treemap_CommodityExports.xlsx` | commodity exports by region, subregion, country (3-year avg, million US$) | region/subregion totals are summed from countries |

### 2.3 Macro and social context

| Output | Input | Proposed source |
|---|---|---|
| `cdde_macro_context.json` | `Macro_context_data.xlsx` (`Constant GDP`: ISO3, GDP in million constant 2020 US$, GDP per capita) | UNCTADstat `US.GDPTotal` (constant prices, latest year) |
| `cdde_social_context.json` | `Population.xlsx` (thousands) | UNCTADstat `US.PopTotal` |
| | `HumanDevelopmentIndex.xlsx` (rank, value, category) | UNDP (not UNCTADstat) |
| | `Employment.xlsx`, `EmploymentFemane.xlsx` (employment to population, 15+, total and female, 2024) | World Bank WDI / ILO modelled estimates (not UNCTADstat) |
| `cdde_commodity_prices.json` | `Commodity_price_Indices.xlsx` (monthly: Total, Energy, Agriculture, Mining, Precious metals; 2010=100, nominal US$) | World Bank Pink Sheet (not UNCTADstat; UNCTADstat's commodity-price tables are discontinued) |

### 2.4 Reference and metadata (hand-maintained, change rarely)

`Sources.xlsx` → `cdde_sources.json` (per-indicator title, unit, definition, comments, source, link, date extracted), `cdde_commodity_groups.json` (country groupings: geographic and SIDS/LLDC/LDC/other developing/developed/EU27), `cdde_sitc3.json` (SITC Rev. 3 labels). These must be edited by hand for each update (dates extracted, period labels, and any changes in the country groupings; UNCTAD published a revised classification on 14 Sep 2026).

`world_countries.json` and `world_borders.json` are map geometry and are not data-driven.

## 3. Known quirks to resolve in the new pipeline

- Several converters are Python and need `openpyxl` (not installed on the dev machine); six have a Node (`.mjs`) twin; the `data:all` npm script covers only part of the set.
- Inputs mix ISO code formats and rely on fixed column positions (for example column index 1 = ISO3, 4 = value).
- Hard-coded per-country tables inside converters (ISO2 codes and display names for status changers and movers; economy counts per group).
- Some converters also write to `dist/`, others only to `public/`.
- Period labels such as "2022–2024" and "2012–2014" are hard-coded in about 65 places across 16 files in `src/` (`Main.mdx`, `CountryData.mdx`, `CompareView.jsx`, `CountryRankings.jsx`, `CommodityPrices.jsx`, `NetImportInsight.jsx`, and others). These need a single configuration source before the refresh.
- Excel date serials in `Sources.xlsx` ("Date extracted") and a typo in the second "Net Food Imports" block (actually net energy imports) are patched in the script.

## 4. What Statistics would deliver

Preferred: a small set of long-format CSV files (UTF-8, comma separated, one header row), refreshed by a script against the UNCTADstat API (`unctadstat-user-api.unctad.org/<report>/cur/Facts`, authenticated with a ClientId and ClientSecret created under "My Home" on the Data Centre):

| File | Columns | Source report |
|---|---|---|
| `trade_matrix.csv` | `iso3, year, flow, product, partner, value_musd` | `US.TradeMatrix`; products: `TOTAL`, `A11`, `A14`, `A04`, SITC 0–9 groups used for agri/energy/mining, all 3-digit SITC codes; partner `0000` (world) plus all partners for destination markets |
| `gdp.csv` | `iso3, year, gdp_musd_const2020, gdp_per_capita_usd_const2020` | `US.GDPTotal` |
| `population.csv` | `iso3, year, population_thousands` | `US.PopTotal` |
| `economies.csv` | `iso3, iso2, m49, name, region, subregion, groups` | classification (SIDS, LLDC, LDC, developed, other developing) |

Until these exist, the current Excel layout is accepted as-is: replace the files in `data/` and run the converters.

Externally sourced inputs (commodity price indices, HDI, employment) stay as separate small files with the layouts in section 2.3, with owner and refresh date noted in `Sources.xlsx`.

## 5. Open questions for Statistics

1. Who creates the API credentials, and where are the delivered files stored (shared folder, storage.unctad.org, repository)?
2. Confirm the dependence definition (`A11 / TOTAL`) and rounding; confirm whether the baseline moves to 2013–2015.
3. Country list: still 191 member states? Naming policy (the files use UN names with "(the)" suffixes that the converters clean up).
4. Who provides the World Bank price indices, HDI and employment data each year?
5. Preferred delivery format: long-format CSV (section 4) or the existing Excel layouts?
