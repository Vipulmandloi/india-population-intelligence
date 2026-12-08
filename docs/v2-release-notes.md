## India Population Intelligence V2.0.0

[Open the live dashboard](https://india-population-intelligence-zqswauvqgeangeb7sgs6tw.streamlit.app/) · [Production pull request](https://github.com/Vipulmandloi/india-population-intelligence/pull/1)

V2 serves precomputed aggregates representing **1,500,000,000 synthetic people**, **397,105,805 distinct synthetic households**, and **36 States and UTs**. All outputs are synthetic scenario data. They are separate from official Indian statistics.

### What ships

- Twelve Streamlit workspaces covering geography, demographics, inclusion, education, employment, income, households and methodology.
- State profiles, national benchmarks, comparisons, map selection, rankings and configurable Explorer cross-tabs.
- Nineteen advanced aggregate tables and explicit eligibility and normalization rules for supported intersections.
- Scoped CSV exports and printable HTML reports.

### Engineering and verification

The offline pipeline processed 15,000 Parquet shards. Its DuckDB builders record batch outputs and checkpoint state transactionally. The published application, served on Linux Python 3.14, opens the baseline and advanced databases read-only and uses revision-aware caches.

The deployed commit passed **53 regression tests and 4,049 independent statistical checks**. All twelve hosted workspaces rendered during production verification, and the saved Delhi CSV and HTML reconciled with independent SQL. The bounded browser run measured **509 ms median** across twelve workspace transitions to a visible heading. It sampled one session and does not establish hosting capacity.

| Serving file in the tagged source | Bytes | SHA-256 |
| --- | ---: | --- |
| data/india_population_release.duckdb | 11,284,480 | e0f491fe2a9b42af228324a786142106826e129bd8af5b394fd696e4a6138939 |
| data/advanced-v1.duckdb | 5,779,456 | 05053a452415186c4d29a1b4d03c21734cbc492cc4f989890a0683829fb443ac |

The tagged source includes both sanitized serving files and the per-file manifest. The source excludes raw Parquet and private work databases. A separate duplicate database archive is unnecessary.

### Limitations

Calibration uses selected historical inputs and modeled assumptions. Income bands cannot establish exact percentiles, wealth labels describe synthetic people, and the Explorer supports intersections backed by stored aggregates. District and mother-tongue analytics are outside this release. Hosted resource telemetry, exhaustive export combinations and full accessibility compliance remain unverified.
