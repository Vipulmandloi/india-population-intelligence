# P6B production verification

The original public application serves India Population Intelligence V2.0.0 from squash commit 64993b600d59ef81989728f2e2f61a22886828db. GitHub PR #1 merged into main. Its sole parent is the rollback checkpoint 6f369abc14d609f9eccd2cd547ed49fd415a981a, and its tree matches the tested staging tree 802b8d6c6b8c1aeb4b02a1d233438418bf98b30e. The staging branch remains at 8413157b784563fc8263f227de2cffa03e7a4a14.

- Production: https://india-population-intelligence-zqswauvqgeangeb7sgs6tw.streamlit.app/
- Staging: https://india-population-intelligence-v2-preview.streamlit.app/
- Pull request: https://github.com/Vipulmandloi/india-population-intelligence/pull/1

| Verification | Result |
| --- | --- |
| Runtime | Streamlit Community Cloud started main/app.py on Linux Python 3.14.10. Its standard runtime adjustment selected PyArrow 24.0.0. No startup exception was seen. |
| Serving data | 1,500,000,000 people, 397,105,805 households, 36 States and UTs, with P4B schema v1 advanced analytics active. Deployment settings were unchanged. The sidebar uses the default Development label with the approved production-scale bundled data. |
| Test transfer | The merged tree is identical to the tree that passed 53 regression tests and 4,049 independent aggregate checks. |
| Live UX | All 12 workspaces rendered without Streamlit exceptions. Map selection set Uttar Pradesh and displayed 247,528,460 people. Delhi/Kerala comparison rendered one relative-gap heatmap. Explorer Top N and advanced Delhi education Row % filters rendered. |
| Browser-saved exports | Saved and parsed the Delhi profile CSV and printable HTML. The 132-row CSV and HTML agreed with direct DuckDB queries on 20,797,643 people and 5,503,743 households. Checked the CSV's units, scope and synthetic notice, and the HTML's tables, disclosure and absence of script tags. |
| Responsive and disclosures | Methodology rendered at 1440 and 390 px without page-level horizontal overflow or exceptions. The UI showed the synthetic-data warning, P4D reconciliation report and 36-jurisdiction coverage. |
| Timing | Approximately 18.5 seconds from the first observed provisioning log to Uvicorn startup. One pass over 12 workspace navigation events took 403–1,327 ms, median 509 ms, to a visible heading. Three warm browser reloads took 8.36, 1.61 and 1.60 s to Overview. |
| Limitations | Timings are browser smoke measurements. Cloud memory/CPU telemetry, all export permutations and full accessibility compliance were not measured. One browser CSV automation operation was slow; it is not a server-side export benchmark. |
| Rollback | No critical defect observed. Rollback was not invoked. If triggered, revert the squash commit via a rollback PR, restore any cutover settings if applicable, and verify the original URL and legacy database against the original LFS SHA-256. |

Both approved serving hashes and all six protected production artifact hashes matched. Neither Streamlit app was deleted, no paid hosting was used, and no release tag was published during P6B.
