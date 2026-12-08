# India Population Intelligence V2 — career materials

## LinkedIn announcement draft

I’ve released India Population Intelligence V2, an AI-assisted data engineering and analytics project built around a practical question: how can you make a 1.5-billion-record population simulation explorable on a 16 GB laptop?

The project processes 15,000 Parquet shards into two compact DuckDB snapshots. The live Streamlit dashboard provides 12 analysis workspaces, including a multidimensional Explorer, State/UT profiles and benchmark comparisons. The release reconciles 397,105,805 synthetic households across 36 States and UTs. It passed 53 regression tests and 4,049 independent statistical checks.

I directed the scope, validation criteria and release decisions, with Codex assistance in implementation, testing and documentation. The data describes a generated scenario and is separate from official Indian statistics.

[Live dashboard](https://india-population-intelligence-zqswauvqgeangeb7sgs6tw.streamlit.app/) · [GitHub release](https://github.com/Vipulmandloi/india-population-intelligence/releases/tag/v2.0.0)

## LinkedIn Projects description

Designed and led an AI-assisted population intelligence platform using Python, Parquet, DuckDB, Streamlit and Plotly. Built a resumable aggregation and validated serving workflow for 1.5 billion synthetic records across 36 States and UTs. Delivered 12 workspaces, 19 advanced aggregate tables, and scoped CSV and HTML reporting on Streamlit Community Cloud.

## Resume

**India Population Intelligence | Python, SQL, Parquet, DuckDB, Streamlit, Plotly.** AI-assisted data engineering and analytics portfolio project delivering a validated, interactive dashboard over production-scale synthetic data.

- Designed a transactional, resumable Python and DuckDB pipeline over 15,000 Parquet shards representing 1.5 billion synthetic records and 397,105,805 households across 36 States and UTs.
- Delivered 12 Streamlit analytics workspaces and 19 advanced aggregate tables using two read-only DuckDB snapshots totaling about 16.27 MiB, eliminating raw-file scans during interaction.
- Validated data and application behavior with 4,049 independent SQL/statistical checks and 53 regression tests, then verified all 12 workspaces on the hosted Linux release.

## STAR interview explanation

- **Situation.** I wanted to explore a 1.5-billion-record synthetic scenario using a laptop with 16 GB RAM. The dashboard also needed to communicate eligibility and assumptions clearly.
- **Task.** Create a reproducible, resumable aggregation workflow and a compact serving layer that supports weighted rates, state comparisons and analyst exports.
- **Action.** I defined the milestones and acceptance criteria and used Codex to assist with execution. The builder processed Parquet shards in bounded batches and committed each batch result and ledger entry together. I used stored joint aggregates and exposed numerator and denominator definitions so users could see what a rate represented. The independent suite reconciled the serving artifacts, and the release went through a separate Cloud deployment before the original URL was upgraded.
- **Result.** The dashboard serves 12 workspaces from roughly 16.27 MiB of aggregate data. All 4,049 independent aggregate checks and 53 regression tests passed. Hosted navigation in one 12-operation run reached visible workspace headings in 509 ms median. That result measures a bounded smoke workflow.

## 20 technical interview questions and answers

1. **Why Parquet for generated source data?** Its columnar storage enables compression and projected reads of the columns needed for each batch.
2. **Why DuckDB for aggregation?** It queries local analytical files using SQL and produces a portable embedded database.
3. **Why separate offline and online computation?** It pays full-scale processing costs once and lets dashboard interactions operate on validated small tables.
4. **How is input order made reproducible?** A manifest records the planned, sequential shards and the identities used for resume validation.
5. **What happens when a batch fails before commit?** The transaction rolls back both partial results and its ledger entry.
6. **What happens when a process stops after commit?** Resume verifies the source plan and skips the already committed batch.
7. **What controls memory growth?** Bounded source batches, compact partial rollups, resource controls, and finite serving caches.
8. **How are synthetic households counted?** The builder validates household membership and reconciles separate household and person counts.
9. **Why store denominators as additive fields?** It permits weighted rates to be computed after filtering or regrouping.
10. **How is the national mean income computed?** The advanced metric divides total valid recorded income by its valid record count, including recorded zeros.
11. **When is an income percentile supportable?** Exact percentiles need underlying values or sufficient order information. The published grouped income bands cannot provide them.
12. **What makes an Explorer cross-tab valid?** One stored joint grain must cover the selected dimensions. Independent marginal tables cannot recover the joint cells.
13. **How do you validate a cross-tab?** Independently group matching source aggregates and compare counts and normalization for the appropriate row, column, or full selection.
14. **What is an independent regression check here?** A direct SQL or reference calculation recomputes an expected result without using the dashboard function being checked.
15. **How are stale cached results avoided?** Results are keyed to artifact identity, and the read path checks the file revision before accepting a cached result.
16. **How are dashboard queries constrained?** The app allowlists supported tables and dimensions, binds filter values, and opens DuckDB read-only with external access disabled.
17. **How are exports verified?** Representative generated payloads were tested, and the production Delhi files were saved, parsed, and reconciled to direct SQL.
18. **Why did the older release use LFS while V2 does not?** The prior branch tracked a larger database with LFS. The two approved V2 snapshots are compact ordinary Git blobs.
19. **How can a cutover be rolled back?** Revert the approved squash commit through a rollback PR and verify the restored original Git LFS artifact and application URL.
20. **How should performance be communicated?** Explain workload, environment and timing boundaries. The hosted 509 ms median reports one smoke pass, and the local AppTest benchmarks measure a separate workload.

## 60-second pitch

India Population Intelligence V2 is an AI-assisted engineering portfolio project that runs interactive analytics over a simulation representing 1.5 billion people. I led the scope and release verification. The pipeline processed 15,000 Parquet shards in bounded batches and used transactional checkpoints to recover from interruptions without double-counting. A compact baseline and 19 advanced aggregate tables serve 12 Streamlit workspaces without reading raw files at interaction time. I reconciled 397 million synthetic households and verified weighted metrics, filters and exports through independent SQL and automated tests. The public application demonstrates reproducible analytics and deployment engineering. Its numbers are generated scenarios.

## Five-minute live demonstration

| Time | Action and discussion |
| --- | --- |
| 0:00–0:45 | Open the production Overview. Read the synthetic notice and the national population, households and State/UT count. Explain that every number is generated. |
| 0:45–1:30 | Open Geographic Intelligence and select Uttar Pradesh on the map. Show the focus change and ranking, then reset geography. |
| 1:30–2:15 | Open State Intelligence, choose Delhi and show the population, household total and national ranks. Save the profile CSV or printable report. |
| 2:15–3:00 | Add Delhi and Kerala to comparison. Choose Relative-gap heatmap and explain the difference between a percentage-point gap and a relative gap. |
| 3:00–4:00 | Open Population Explorer, choose a supported advanced grain and demonstrate an education cross-tab or a ranking view. Discuss numerator and denominator choices. |
| 4:00–5:00 | Open Data Quality & Methodology. Show the independent audit counts, then summarize Parquet, transactional checkpoints, DuckDB and the Cloud release. End with one limitation and a proposed next step. |
