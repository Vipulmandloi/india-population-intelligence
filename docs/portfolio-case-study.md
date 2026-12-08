# India Population Intelligence V2 — technical case study

## Objective and audience

I wanted to show that one machine could prepare and serve interactive analytics for a 1.5-billion-record population simulation. The constraint was a Windows laptop with a Ryzen 7 4800H and 16 GB RAM. The intended use was scenario analysis and engineering demonstration. Census officials and policy analysts would need real, suitably collected data for decisions.

## Generation and calibration

The v3.4 generator created 15,000 sequential Parquet shards and a manifest. Selected Census 2011 geography, age, gender, settlement and social inputs were used where available. State calibration used a district-to-State/UT crosswalk. Some Telangana inputs use an undivided Andhra Pradesh proxy. Selected PLFS 2025 inputs informed generated employment participation and work mix. Household characteristics, income and many social or digital fields use modeled assumptions. Calibration supports internal scenario consistency and cannot establish representativeness or causal conclusions.

## Batch pipeline and failure recovery

Parquet compression and column projection let the builder read bounded batches. The manifest specifies planned files, order and input identities. The builder commits each batch's additive outputs and ledger entry in the same DuckDB transaction. A failure before commit leaves neither result nor ledger entry. An interruption after commit resumes at the verified boundary. The advanced builder checks shard-scoped identifiers and requires declared household sizes to match the number of members observed. Publication produces new aggregate files after reconciliation, preserving the previous release.

The P4B full advanced build represented all 1.5 billion records. Its elapsed time was about 9 hours 27 minutes including laptop sleep. The runbook's sleep-adjusted elapsed time was about 2 hours 33 minutes, an observational estimate rather than CPU time. Peak measured process working set during the build was about 1.05 GiB. Serving latency is measured separately.

## Serving design

The 11,284,480-byte baseline and 5,779,456-byte advanced DuckDB snapshots eliminate Parquet scans from interactive sessions. The baseline preserves 42 configured projections. The advanced artifact supplies 19 joint aggregate tables. Queries check the artifact revision and restrict identifiers to the grain and metric registry. DuckDB serving connections are read-only with external access disabled. Streamlit uses bounded caches, Pandas for small tables and Plotly for maps and charts. CSV and HTML carry the selected scope and a synthetic-data notice.

A key modeling challenge was protecting definitions when users changed dimensions. Working-age employed share uses generated employed people divided by people of eligible ages with known status. The outcome axis is excluded from that rate's filters. Rates and means combine additive numerator and denominator totals before division. The Explorer cannot reconstruct joint distributions from independent margins.

## Validation and measurable outcomes

Independent SQL and exact integer reference calculations reconciled all 36 State/UT populations and 397,105,805 households. The audit passed 4,049 aggregate checks and reproduced weighted benchmarks, rankings, income sums and cross-tab normalization. A bounded 100,000-record shard provided seven source-to-aggregate comparisons. The regression suite passed 53 tests, including fallback, export safety and persisted controls.

Production verification opened twelve workspaces and tested the geographic map, comparison heatmap, Top N, advanced row-normalized analysis and reporting. Saved Delhi CSV and HTML agreed with an independent DuckDB read of 20,797,643 people and 5,503,743 households. Twelve hosted navigation interactions had a 509 ms median to a visible heading. Local AppTest isolated the advanced Explorer at 109 ms median for one session and 700 ms for five sessions, with peak working set of 219 MiB in the latter run. These are bounded observations.

## Release engineering

The old production checkout used Git LFS for its 90,714,112-byte database. GitHub LFS retrieval and SHA-256 were independently checked before cutover, preserving a rollback route. V2 ships two compact ordinary Git blobs and a per-file SHA-256 manifest. A clean staging branch was deployed separately on Streamlit Community Cloud. The approved tree was then squash-merged into main, and the original app redeployed at the same URL. Hosted Linux Python 3.14.10 was confirmed, including Cloud's PyArrow substitution. A revert of the squash commit through a rollback PR would restore the previous code and LFS reference.

## Trade-offs and next steps

Precomputed joint grains keep memory bounded and yield reproducible rates. A new intersection requires a separate aggregate build. Security tests and package advisories are point-in-time evidence. Product improvements include testing more keyboard and screen-reader flows, sustained resource monitoring, adding approved new grains, and defining comparable benchmarks for hosted performance. Data improvements require independently documented assumptions and separate validation.

## My role and use of AI

I directed project scope, acceptance criteria and release approvals. I used Codex to assist in implementation, testing, audits and documentation. The claims in this case study are verified project outcomes.

[Architecture](architecture.md) · [Independent validation](p4d-validation.md) · [Production verification](production-verification.md)
