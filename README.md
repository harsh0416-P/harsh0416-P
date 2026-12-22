<img src="./assets/hs-banner.svg" width="100%" alt="Harsh Sanchaniya — Data Analytics and Applied AI, Bengaluru" />

<p align="center">
  <a href="https://harsh-portfolio-sigma-bay.vercel.app/"><b>Portfolio ↗</b></a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/harsh-sanchaniya-10310b3a2/"><b>LinkedIn ↗</b></a> &nbsp; · &nbsp; <a href="mailto:harshsanchaniya2@gmail.com"><b>Email</b></a>
</p>

I’m an **MSc Data Science student at REVA University**. I build tools that help people explore data, from asking a database questions in plain English to tracking what employers look for in job postings.

> **Currently building [RoleScope AI](https://github.com/harsh0416-P/rolescope-ai)**  
> I’m collecting job listings from Greenhouse and checking for duplicate IDs, missing fields and invalid links before analyzing skill demand.

## Selected projects

| Project | What I built and tested |
| :--- | :--- |
| **[AI Data Analyst Platform](https://github.com/harsh0416-P/ai-data-analyst-platform)** | Built a reporting pipeline and compared DuckDB with pandas on **100,000 synthetic rows**. |
| **[Natural Language to SQL](https://github.com/harsh0416-P/ai-powered-nl-sql-analyst)** | Connected a local language model to SQLite. The prototype passed **9 of 9 SQL safety tests**. |
| **[Real Estate Forecasting](https://github.com/harsh0416-P/real-estate-forecasting-dashboard)** | Tested six months of price forecasts on synthetic holdout data. Mean absolute percentage error was **11.44%**. |

[Signova AI · Indian Sign Language recognition](https://github.com/harsh0416-P/Signova_AI) &nbsp; · &nbsp; [Cynaris internship portfolio](https://github.com/harsh0416-P/cynaris-internship-Harsh)

## How I check my results

<img width="100%" src="./assets/project-methods.svg" alt="RoleScope converts Stripe listings to rows, keeps the newest record per ID and tests the CSV. The forecasting model trains on the first 18 months and tests on the final six." />

**What counts as one job?** A company can update a listing without opening another position. I sort by update time and keep the newest record for each job ID. That keeps repeat listings from inflating the count. [Cleaning code](https://github.com/harsh0416-P/rolescope-ai/blob/main/src/processing/clean_jobs.py) · [Tests](https://github.com/harsh0416-P/rolescope-ai/tree/main/tests)

**How well did the forecast hold up?** I kept the last six months out of training so the model had to predict prices it had never seen. The 11.44% error describes this synthetic dataset. I’d need real sales data to evaluate performance in a local market.

### Tools I use

`Python` `SQL` `pandas` `DuckDB` `Power BI` `Streamlit` `Git`

### GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake-dark.svg" />
  <img width="100%" alt="Animated snake moving through my GitHub contributions" src="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake.svg" />
</picture>
