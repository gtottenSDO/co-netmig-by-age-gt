# Repository guidance

## Build and validation commands

Run R and Quarto commands from the repository root.

```sh
# Download public Census, CDPHE, and NCHS inputs
Rscript R/00-download-inputs.R

# Build annual county/state net migration by age
Rscript R/01-build-netmig-annual.R

# Aggregate annual rows into periods and publish output/ CSVs
Rscript R/02-build-periods.R

# Optional source comparison against Census PEP; writes check files only
Rscript R/03-compare-sdo-pep.R

# Required public-data disclosure guard
Rscript R/04-check-outputs.R
```

The normal local rebuild order is `R/00`, `R/01`, `R/02`, then `R/04`. `R/03`
is an optional diagnostic and writes only to `output-internal/`.

To render the published site after a rebuild:

```sh
QUARTO_R="$(Rscript -e 'cat(R.home("bin"))')" quarto render
```

In PowerShell:

```powershell
$env:QUARTO_R = Rscript -e 'cat(R.home("bin"))'
quarto render
```

The `QUARTO_R` override is needed on machines where Quarto inherited a stale or
corrupted R path. GitHub Actions does not run R or the build scripts; it renders
from the committed `_freeze/` directory. After changing R chunks or their
generated results, render locally and commit `_freeze/`.

There is no unit-test framework or single-test runner. Use `R/04-check-outputs.R`
for the repository's publication guard; rerun `R/02-build-periods.R` when
changing aggregation output and `R/01-build-netmig-annual.R` when changing the
annual residual or demographic method.

## Architecture

The project is a static Quarto website for Colorado net migration by age.

- `R/00-download-inputs.R` downloads public Census, CDPHE 2025 county report,
  and NCHS life-table inputs into the gitignored `data-raw/`.
- `R/sdo-lookups.R` provides public SDO lookups-service wrappers for
  `estimates.county_sya`-style population and `estimates.components_change`
  county components. It is sourced by `R/01` and `R/03`.
- `R/01-build-netmig-annual.R` builds the one-year, county, sex, and
  single-year-of-age residual for 1990-2025. County births and deaths are
  modelled from public totals and public age patterns; confidential county
  deaths must never enter the published path.
- `R/02-build-periods.R` sums annual rows into the 1990-2000, 2000-2010,
  2010-2020, and 2020-2025 periods, creates five-year and broad age groups,
  and writes the committed `output/` CSVs.
- `R/03-compare-sdo-pep.R` is a diagnostic comparison of SDO against Census
  PEP vintage 2025.
- `R/04-check-outputs.R` rejects publication files that leak county births or
  deaths, recorded-count fields, or unvetted `data/` files.

The core identity is:

`net migration = population end - population start - births + deaths`

Annual rows are the source of truth because intermediate populations cancel
over longer spans. The dashboard's custom 2020-2025 spans sum annual rows;
changing period or age-group logic should preserve this additivity.

The Quarto pages are `index.qmd` (landing page), `netmig-by-age.qmd` (method
and report), and `dashboard.qmd` (static OJS dashboard). `_quarto.yml`
explicitly renders those three pages and publishes `output/*.csv` as resources.
GitHub Pages uses `_freeze/` rather than executing R chunks.

## Repository conventions

- Use `here::here()` for repository-relative paths. Scripts are intended to run
  from the repository root, not by being sourced from an arbitrary directory.
- Preserve FIPS codes as strings with leading zeros, especially `08000` for
  Colorado and the 64 county codes. In OJS CSV loads, preserve `countyfips`
  before calling `d3.autoType`.
- Age labels describe age at the **end** of the period. The 2022-2025 custom
  span and the 18-24/broad-group rules depend on that convention.
- Preserve the two age groupings: `five` (18 groups, 0-4 through 85+) and
  `broad` (0-17, 18-24, 25-44, 45-64, 65+). `age_order` controls display order.
- Sex codes in R outputs are `1` (Male), `2` (Female), and `0` (Total).
- The state row is rebuilt from county sums in R/01/R/02 rather than treated as
  an independent SDO state population. Published statewide births and deaths
  are retained as state totals only; county birth/death columns must remain
  absent from published output.
- County deaths by age are modelled, not observed: NCHS Colorado life-table
  rates are interpolated over time, multiplied by county mortality ratios and
  person-years, then scaled to public county-year death totals. Do not replace
  this method with restricted recorded deaths or expose calibration details.
- Births are split by sex as 105 boys to 100 girls; county-year total births
  remain exact.
- Apply and disclose the Broomfield 1990-2000 boundary caveat for Adams,
  Boulder, Broomfield, Jefferson, and Weld. The 2000 territory transfer is
  recorded as migration in SDO estimates.
- Use the top age `90+` throughout 1990-2025, because the pre-2010 SDO table
  tops at 90+ while later tables top at 100+.
- `R/04` is a security-sensitive guard. Before changing it or adding files under
  `data/` or `output/`, update the vetted-file and restricted-column rules;
  do not weaken the guard merely to make a build pass.
- Commit generated `output/` results and `_freeze/`, but not `data-raw/`,
  `output-internal/`, `_site/`, or `internal/`.
- The OJS dashboard is static and runs without R/Shiny. Keep its data loading
  and custom-span calculations compatible with a GitHub Pages deployment.
