<img src="./assets/hs-banner.svg" width="100%" alt="Harsh Sanchaniya — Data Analytics and Applied AI, Bengaluru" />

<p align="center">
  <a href="https://harsh-portfolio-sigma-bay.vercel.app/"><b>Portfolio ↗</b></a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/harsh-sanchaniya-10310b3a2/"><b>LinkedIn ↗</b></a> &nbsp; · &nbsp; <a href="mailto:harshsanchaniya2@gmail.com"><b>Email</b></a>
</p>

I’m Harsh, an **MSc Data Science student at REVA University** in Bengaluru. I build Python and SQL tools for exploring data, testing forecasts and answering questions in plain English.

## Data Analyst Intern · Cynaris Solutions

During my **12-week internship**, I built a reporting pipeline around a property dataset. I started with 600 synthetic listings across eight cities and turned the analysis into a capstone with repeatable queries, tests and reports.

- **Data quality** — Checked the input data and summarized listing patterns across 24 months.
- **Query performance** — Compared DuckDB and pandas on 100,000 synthetic rows. Transaction aggregation showed the largest speedup at **3.09×**.
- **Forecasting** — Trained on the first 18 months and reserved the final six for evaluation. The mean absolute percentage error was **11.44%** on that synthetic test set.

[Internship portfolio](https://github.com/harsh0416-P/cynaris-internship-Harsh) · [Capstone pull request](https://github.com/harsh0416-P/cynaris-internship-Harsh/pull/58) · [Analytics platform](https://github.com/harsh0416-P/ai-data-analyst-platform)

<details>
<summary>Benchmark results by query</summary>

| Aggregation | DuckDB speedup over pandas |
| --- | ---: |
| Transaction | 3.09× |
| City | 2.31× |
| Property | 1.68× |

I expanded the original synthetic records for this benchmark. These timings describe the three queries I tested and may differ on other datasets.

</details>

## Currently building · [RoleScope AI](https://github.com/harsh0416-P/rolescope-ai)

Which skills do employers ask for most often? Before counting skills, I need to count each opening once. RoleScope collects Stripe listings from Greenhouse, cleans the fields and keeps the newest version of each job ID.

### How a listing enters the dataset

<img width="100%" src="./assets/rolescope-flow.svg" alt="Skip listings missing an ID, title or URL. Keep the newest record per ID, export the CSV and run tests." />

A missing location becomes `Unknown` so the listing still counts. The tests check for duplicate IDs, missing values, malformed URLs and invalid dates.

[Cleaning code](https://github.com/harsh0416-P/rolescope-ai/blob/main/src/processing/clean_jobs.py) · [Quality tests](https://github.com/harsh0416-P/rolescope-ai/tree/main/tests)

## Selected projects

**[Natural Language to SQL](https://github.com/harsh0416-P/ai-powered-nl-sql-analyst)**  
Ask a question in English and a local language model generates a SQLite query. The prototype passed all nine SQL safety tests.

**[Real Estate Forecasting Dashboard](https://github.com/harsh0416-P/real-estate-forecasting-dashboard)**  
Explore six months of projected listing prices alongside uncertainty intervals to see the range of plausible outcomes.

**[Signova AI](https://github.com/harsh0416-P/Signova_AI)**  
A computer vision project exploring real-time recognition of Indian Sign Language gestures.

## Tools I use

**Analysis** · Python, SQL, pandas, NumPy, DuckDB  
**Dashboards** · Power BI, Streamlit  
**Development** · Git, pytest, SQLite

### GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake-dark.svg" />
  <img width="100%" alt="Animated snake moving through my GitHub contributions" src="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake.svg" />
</picture>
