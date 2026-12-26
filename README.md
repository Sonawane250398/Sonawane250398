# Yash Sonawane

**Data Analyst** - SQL, Python, Tableau, Power BI

Data analyst with 4 years of experience in financial data analysis and investigations, plus robotics lab data operations. I build analysis and data tools on real datasets at real scale, and I publish the code, the evaluation, and the caveats.

## Featured projects

### SentinelMCP - Guarded AI Data Agent

An MCP data agent that answers natural-language questions over the full CFPB Consumer Complaint Database (20,097,836 records in DuckDB), with guardrails enforced in the server: SELECT-only queries, a table allowlist, row caps, read-only access, and a full audit log. On a 50-question benchmark with gold answers computed from SQL, the guarded agent scored 45/50 vs 41/50 unguarded, and handled 6/6 unsafe requests safely (unguarded 5/6, including executing a DELETE on its own copy of the data).

Repo: https://github.com/Sonawane250398/sentinel-mcp

### NYC 311 Service Request Analysis

19,670,947 NYC 311 requests (2020-2025) analyzed in Python and SQL (DuckDB over partitioned Parquet). Headline findings: 48.8% of all requests are 30-day repeats at the same location and type, and 59.0% of repeats were filed after the earlier request had already been closed. Demand forecasting with LightGBM reached 8.11% MAPE vs 10.07% for a seasonal-naive baseline on a 12-month rolling-origin backtest.

Repo: https://github.com/Sonawane250398/nyc-311-analysis - Live dashboard: https://nyc-311-analysis25.streamlit.app

### TypologyRAG

A retrieval-augmented assistant over public FinCEN, FATF, and FFIEC financial-crime guidance (204 chunks), answering with per-claim citations and refusing questions the corpus does not cover. Evaluated on a 25-question benchmark with strict citation scoring.

Repo: https://github.com/Sonawane250398/typology-rag

## Tools

SQL, Python, DuckDB, Tableau, Power BI, Excel, LightGBM, Streamlit, MCP

## Contact

LinkedIn: Yash Sonawane (search LinkedIn for the profile)
