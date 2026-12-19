<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Aarti Singh: Financial Analyst" width="100%" />
</picture>

## ✦ About

I build financial analysis tools and data pipelines for lending, credit risk, and operations teams. I've developed a sharp eye for data integrity—catching discrepancies, validating records, and turning messy transaction data into actionable insights. I'm strongest at reconciliation work, operational risk assessment, and translating financial problems into code. Right now I'm focused on open-source tools that help finance teams automate reconciliation, audit sampling, and risk forecasting using Python, SQL, and modern data tools.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| [settlerec](https://github.com/Aartisingh08/settlerec) | DuckDB SQL reconciliation tool for retail finance | Automates month-end card sales, batch, deposit and bank-line matching | Python, DuckDB, SQL |
| [deposit-dashboard](https://github.com/Aartisingh08/deposit-dashboard) | Power BI deposit reporting for credit unions | Reports deposit balances, daily averages, funding costs and rate betas | Python, Power BI, DuckDB, SQL |
| [loan-roll-forecaster](https://github.com/Aartisingh08/loan-roll-forecaster) | dbt-DuckDB delinquency analytics | Computes roll rates, projects charge-offs, backtests forecasts | Python, dbt, DuckDB, SQL |
| [paidtwice](https://github.com/Aartisingh08/paidtwice) | Python duplicate-payment detection | Finds and ranks likely duplicate vendor payments without labeled examples | Python, Pandas, record linkage |
| [tapeaudit](https://github.com/Aartisingh08/tapeaudit) | Python auto-loan audit sampling tool | Checks sampled loan-tape rows against files, bounds exceptions in pool | Python |
| [countback](https://github.com/Aartisingh08/countback) | Tableau DSO analytics for credit managers | Separates seasonal sales effects from customer payment behavior | Python, DuckDB, Tableau |

<details><summary>settlerec, in depth</summary>

**The problem**: Retail finance teams spend days manually matching card sales, processor batches, deposits and bank lines to prove month-end clearing balances. Mismatches hide errors and slow close cycles.

**The approach**: Built a DuckDB SQL tool that accepts CSV exports from payment systems, processors and banks, then runs deterministic matching logic to reconcile transactions across all four sources in one pass.

</details>

<details><summary>loan-roll-forecaster, in depth</summary>

**The problem**: Credit-risk teams lack reproducible, testable code to compute delinquency roll rates and project charge-offs. Manual Excel models are fragile and hard to backtest.

**The approach**: Built a dbt-DuckDB pipeline that ingests loan-level payment history, computes roll-rate matrices by cohort and vintage, projects charge-off balances, and backtests forecasts against realized outcomes.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Jun 2026 – Sep 2026* | AI Workforce Development Intern | Bohler Family | Developed AI literacy materials and researched business use cases to support digital inclusion and career-readiness initiatives across Alabama's River Region. |
| *Jul 2023 – Jul 2024* | Risk Analyst | HSBC | Evaluated commercial credit documentation for Malta region, identified control weaknesses, and coordinated corrective actions with credit operations and compliance teams. |
| *Feb 2021 – Jul 2023* | Financial Analyst, Mortgage Operations | Wells Fargo | Reviewed mortgage applications and loan packages against underwriting guidelines, validated closing disclosures, and maintained operational trackers to monitor documentation gaps and processing delays. |
| *Mar 2020 – Jan 2021* | Financial Analyst | Paytm | Analyzed digital payment transaction data and reconciled settlement records across financial reports, identified variances and discrepancies, and standardized reporting templates to reduce manual errors. |

## ✦ Credentials

- **Master of Science** in Management Information Systems, Auburn University at Montgomery (Aug 2024 – Aug 2026)
- **Master of Business Administration** in Finance, Jawaharlal Nehru Technological University, Hyderabad (Jul 2018 – Oct 2020)
- **Bachelor of Science**, Indira Gandhi National Open University (Jul 2014 – Aug 2017)

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py&theme=dark&perline=8" alt="py" />
</p>

<p align="center"><a href="mailto:aarti.abli97@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/aarti-s-31368321a"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://github.com/Aartisingh08"><b>GitHub</b></a></p>

## ✦ Projects

- [hotel-pnl-report](https://github.com/Aartisingh08/hotel-pnl-report) — A USALI-style hotel P&L report for hotel finance teams, using Power BI to present departmental results, operating ratios, and hotel statistics.
- [receivables-sampler](https://github.com/Aartisingh08/receivables-sampler) — A live-formula Excel workbook and Python reference that help audit teams plan, select, and evaluate monetary unit samples of receivables.
- [milestone-tracker](https://github.com/Aartisingh08/milestone-tracker) — A Python and DuckDB project that builds reproducible mortgage-origination milestone snapshots for lenders, handling late, duplicate and reversed events.
- [credit-scorecard](https://github.com/Aartisingh08/credit-scorecard) — A Python credit-risk scorecard simulator for lenders, comparing reject-inference strategies against the hidden outcomes of declined applicants.
