# India Population Intelligence

**[Open the live dashboard](https://india-population-intelligence-zqswauvqgeangeb7sgs6tw.streamlit.app/)** · [V2.0.0 release](https://github.com/Vipulmandloi/india-population-intelligence/releases/tag/v2.0.0) · [Technical case study](docs/portfolio-case-study.md)

![Release](https://img.shields.io/badge/release-v2.0.0-0078D4) ![Runtime](https://img.shields.io/badge/Python-3.12_QA_%7C_3.14_hosted-3776AB) ![DuckDB](https://img.shields.io/badge/DuckDB-analytics-FFD000) ![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B)

A data engineering and analytics portfolio project that turns production-scale synthetic population data into a responsive dashboard.

| Synthetic people | Synthetic households | States and UTs | Workspaces | Regression tests passed | Statistical checks passed |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1,500,000,000 | 397,105,805 | 36 | 12 | 53 | 4,049 |

**Synthetic-data disclosure.** Figures describe a generated scenario. They do not represent actual individuals or official Indian population statistics.

![Live production Executive Overview](docs/screenshots/production/executive-overview.jpg)

## What you can do

Explore modeled geographic differences, compare States and UTs against national benchmarks, and inspect synthetic education, employment, income and household distributions. The project demonstrates how analysts can prototype regional scorecards, validate denominator definitions and export reproducible scenario breakdowns.

| Geography and population | Social and economic analysis | Comparison and evidence |
| --- | --- | --- |
| Executive Overview | Education Intelligence | State Intelligence |
| Geographic Intelligence | Employment & Economy | State Comparison |
| Demographic Intelligence | Digital & Financial | Population Explorer |
| Social Composition | Households & Wellbeing | Data Quality & Methodology |

### Live screenshot gallery

[Executive Overview](docs/screenshots/production/executive-overview.jpg) · [Geographic Intelligence](docs/screenshots/production/geographic-intelligence.jpg) · [Population Explorer](docs/screenshots/production/population-explorer.jpg) · [State Profile](docs/screenshots/production/state-profile.jpg) · [Benchmark Comparisons](docs/screenshots/production/benchmark-comparison.jpg) · [Employment and Income](docs/screenshots/production/employment-income.jpg) · [Advanced Analytics](docs/screenshots/production/advanced-analytics.jpg) · [Data Quality and Methodology](docs/screenshots/production/data-quality-methodology.jpg) · [Mobile Overview](docs/screenshots/production/mobile-overview.jpg)

## Architecture

```mermaid
flowchart LR
    S["Selected Census and PLFS inputs + generated assumptions"] --> G["v3.4 synthetic generator"]
    G --> P["15,000 Parquet shards + ordered manifest"]
    P --> R["Bounded DuckDB aggregation + transactional batch ledger"]
    R --> B["42 baseline serving projections"]
    R --> A["19 advanced aggregate tables"]
    B --> Q["Independent reconciliation"]
    A --> Q
    B --> D["Read-only Streamlit queries + revision-aware cache"]
    A --> D
    D --> U["Plotly, tables, CSV and printable HTML"]
```

The offline pipeline amortizes expensive aggregation into compact serving files. It commits each batch and its checkpoint together, so restart can verify inputs and resume without doubling counts. The UI queries the two aggregate snapshots, about **16.27 MiB** combined. Rates use summed numerators and eligible denominators, and cached results are keyed by artifact revision. No dashboard interaction scans raw Parquet.

Production smoke testing observed **509 ms median** across twelve single-session workspace transitions to a visible heading. Separate laptop AppTest measurements found a **109 ms median** for the advanced Explorer with one session and **700 ms** with five. The latter run peaked at **219 MiB** process working set. These runs use different timing boundaries and do not establish production capacity.

## Run locally

Use Python 3.12 for the locally verified setup. Hosted deployment was verified on Linux Python 3.14.10. Clone the repository or extract the GitHub release source and run from its root.

```sh
python -m venv .venv
python -m pip install -r requirements.txt
python -m streamlit run app.py --server.address 127.0.0.1
```

Activate the virtual environment before the last two commands, or use `.venv/bin/python` on Linux and macOS or `.venv\Scripts\python.exe` on Windows. Both serving files are discovered in `data/`. Optional operator overrides are documented in the [release guide](docs/p5-release.md). The tagged source includes both materialized DuckDB files as ordinary Git blobs.

## Methodology, provenance and limits

Generation uses selected Census 2011 targets, including state and demographic calibrations, plus configured PLFS 2025 employment inputs. Telangana uses a documented proxy for some historical inputs. Income, household characteristics and many socioeconomic attributes use generated assumptions. Independent SQL reconciles national and state totals, joint distributions and metric denominators. Representative application tests inspect chart, table and export behavior. [Statistical validation](docs/p4d-validation.md) · [Production verification](docs/production-verification.md)

The release cannot provide official statistics, district estimates, exact income percentiles or household wealth estimates. Supported intersections are those preserved in actual aggregate grains. Hosted CPU and memory telemetry and full accessibility compliance remain unverified. The boundaries derive from DataMeet via geoBoundaries/GeoDataViewer under CC BY 2.5 India. Project rights and third-party attribution are described in [NOTICE.md](NOTICE.md). No project-wide open-source license is asserted.

[Architecture details](docs/architecture.md) · [Case study](docs/portfolio-case-study.md) · [Release notes](docs/v2-release-notes.md)
