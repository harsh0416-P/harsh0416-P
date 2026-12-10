<img src="https://capsule-render.vercel.app/api?type=waving&color=0:172554,55:075985,100:0F766E&height=195&section=header&text=Harsh%20Sanchaniya&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Data%20Analytics%20%7C%20Data%20Science%20%7C%20Artificial%20Intelligence&descAlignY=58&descSize=17" width="100%" alt="Profile Banner"/>

I’m an MSc Data Science student at **REVA University, Bengaluru**, and a data analytics intern at **Cynaris Solutions**. I build tools for asking questions of data, testing forecasts, and exploring the results.

[Portfolio](https://harsh-portfolio-sigma-bay.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/harsh-sanchaniya-10310b3a2/) · [Email](mailto:harshsanchaniya2@gmail.com)

## Internship in practice

[Explore the 12-week Cynaris portfolio](https://github.com/harsh0416-P/cynaris-internship-Harsh) · [Watch the capstone unfold in the final pull request](https://github.com/harsh0416-P/cynaris-internship-Harsh/pull/58)

![Animated capstone workflow: validate data, explore patterns, query with DuckDB, audit and report](https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&duration=1800&pause=800&color=0891B2&width=560&lines=01++Validate+the+dataset;02++Explore+patterns+with+automated+EDA;03++Query+and+benchmark+with+DuckDB;04++Audit+results+and+generate+reports)

### Which queries benefited most from DuckDB?

```mermaid
xychart-beta
    title "Speedup over Pandas on 100,000 benchmark rows"
    x-axis [City, Property, Transaction]
    y-axis "Speedup (times)" 0 --> 4
    bar [2.31, 1.68, 3.09]
```

Transaction aggregation saw the largest gain (**3.09×**), followed by city (**2.31×**) and property (**1.68×**). The benchmark repeated 600 synthetic records. [Benchmark results](https://github.com/harsh0416-P/ai-data-analyst-platform)

### How I tested the price forecast

```mermaid
pie showData
    title Historical months used for model evaluation
    "Training" : 18
    "Held out for testing" : 6
```

I trained on the first 18 months and evaluated the next six. Mean absolute percentage error was **11.44%** on that synthetic holdout. [Forecasting dashboard](https://github.com/harsh0416-P/real-estate-forecasting-dashboard)

## Featured Projects

### [AI Data Analyst Platform](https://github.com/harsh0416-P/ai-data-analyst-platform)

I brought querying, validation, caching, and reporting into one analytical pipeline. I used a **100,000-row synthetic benchmark** to compare DuckDB and Pandas and check how the cache behaved on repeat queries.

*Python · DuckDB · Pandas · NumPy*

| Project | What I built and tested |
| --- | --- |
| [AI-Powered NL-SQL Analyst](https://github.com/harsh0416-P/ai-powered-nl-sql-analyst) | Ask a question in plain English and query SQLite through a local language model. The prototype passed **9 of 9 SQL safety tests**. |
| [Real Estate Forecasting Dashboard](https://github.com/harsh0416-P/real-estate-forecasting-dashboard) | Explore six-month price forecasts with uncertainty intervals. The model recorded **11.44% mean absolute percentage error** on synthetic holdout data. |
| [Signova AI](https://github.com/harsh0416-P/Signova_AI) | Explore real-time Indian Sign Language recognition with computer vision and deep learning. |
| SkyGuardian AI | Explore air-quality data and AQI predictions in a dashboard built for the NASA Space Apps Challenge. |
| [Personal Portfolio](https://harsh-portfolio-sigma-bay.vercel.app/) | Browse my work, education, and internship experience. [Source code](https://github.com/harsh0416-P/Harsh_Portfolio) |

<details>
<summary>More analytics and development projects</summary>

| Project | Description |
|---|---|
| MLflow Experiment Management | Experiment tracking, model registry, A/B testing and model comparison |
| Automated Exploratory Data Analysis | PandasAI, AutoViz, SweetViz and automated data profiling |
| DuckDB Analytics Benchmark | Performance comparison between Pandas, Polars and DuckDB |
| Indian Business Analytics | Exploratory analysis, stakeholder reporting and executive dashboards |
| Sales Forecasting | ARIMA, Prophet, time-series analysis and anomaly detection |
| Indian Air Quality Analytics | Automated EDA on 3,752 records and 11 variables |
| [Django Registration System](https://github.com/harsh0416-P/django-registration-system) | Django forms, validation and backend development |

</details>

## Technical Skills

<div align="center">

<img src="https://skillicons.dev/icons?i=python,mysql,mongodb,sqlite,fastapi,django,git,github,vscode,sklearn&perline=10" alt="Technical Skills"/>

</div>

### Programming & Data Analytics

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white" alt="SQL"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&amp;logo=pandas&amp;logoColor=white" alt="Pandas"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&amp;logo=numpy&amp;logoColor=white" alt="NumPy"/>
<img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&amp;logo=duckdb&amp;logoColor=black" alt="DuckDB"/>
<img src="https://img.shields.io/badge/Polars-CD792C?style=for-the-badge&amp;logo=polars&amp;logoColor=white" alt="Polars"/>

</div>

### Artificial Intelligence & Machine Learning

<div align="center">

<img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=white" alt="Scikit Learn"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&amp;logo=ollama&amp;logoColor=white" alt="Ollama"/>
<img src="https://img.shields.io/badge/Llama-0467DF?style=for-the-badge&amp;logo=meta&amp;logoColor=white" alt="Llama"/>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&amp;logo=mlflow&amp;logoColor=white" alt="MLflow"/>
<img src="https://img.shields.io/badge/Prophet-075985?style=for-the-badge" alt="Prophet"/>
<img src="https://img.shields.io/badge/Vanna%20AI-7F1D1D?style=for-the-badge" alt="Vanna"/>
<img src="https://img.shields.io/badge/PandasAI-150458?style=for-the-badge" alt="PandasAI"/>

</div>

### Business Intelligence & Visualization

<div align="center">

<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&amp;logo=powerbi&amp;logoColor=black" alt="Power BI"/>
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&amp;logo=microsoftexcel&amp;logoColor=white" alt="Excel"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&amp;logo=streamlit&amp;logoColor=white" alt="Streamlit"/>
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&amp;logo=plotly&amp;logoColor=white" alt="Plotly"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib"/>
<img src="https://img.shields.io/badge/Apache%20Superset-20A6C9?style=for-the-badge&amp;logo=apachesuperset&amp;logoColor=white" alt="Superset"/>

</div>

### Backend & Development Tools

<div align="center">

<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI"/>
<img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&amp;logo=django&amp;logoColor=white" alt="Django"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite"/>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&amp;logo=mongodb&amp;logoColor=white" alt="MongoDB"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&amp;logo=jupyter&amp;logoColor=white" alt="Jupyter"/>

</div>

<details>
<summary><b>View detailed technical exposure</b></summary>

<br>

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Data Processing | Pandas, NumPy, Polars, DuckDB |
| Business Intelligence | Power BI, DAX, Excel, Looker Studio, Apache Superset |
| Visualization | Matplotlib, Seaborn, Plotly, Streamlit |
| Automated EDA | PandasAI, AutoViz, SweetViz, ydata-profiling |
| Data Quality | Great Expectations, validation and profiling |
| AI & LLM | Vanna, Ollama, Llama, Natural Language to SQL |
| Machine Learning | Regression, statistical modeling, anomaly detection |
| Forecasting | ARIMA, Prophet, time-series analysis |
| MLOps | MLflow, experiment tracking, model registry |
| Backend | FastAPI, Django |
| Databases | SQLite, MySQL, MongoDB |
| Development | Git, GitHub, VS Code, Jupyter Notebook |

</details>

---

## Professional Experience

### Data Analytics Intern

**Cynaris Solutions Private Limited**

October 2026 – December 2026

A three-month, project-based internship covering data analytics, business intelligence, statistical modeling, AI-assisted analytics, forecasting, and production-oriented analytical workflows.

### Key Contributions

- Developed SQL-based analytical queries and reporting workflows.
- Built automated exploratory data analysis pipelines.
- Created interactive business intelligence dashboards.
- Implemented Natural Language to SQL prototypes using local language models.
- Worked with MLflow for experiment tracking and model management.
- Developed forecasting and anomaly detection workflows.
- Benchmarked analytical operations on 100,000-row datasets.
- Implemented DuckDB query optimization and caching.
- Conducted automated security checks and validation.
- Integrated analytical components into a final capstone demonstration.

<div align="center">

<a href="https://github.com/harsh0416-P/cynaris-internship-Harsh">
<img src="https://img.shields.io/badge/Explore%20Full%20Internship%20Portfolio-075985?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Explore Full Internship Portfolio"/>
</a>

</div>

<details>
<summary><b>Complete 12-week internship journey</b></summary>

<br>

| Week | Focus | Practical Work |
|---|---|---|
| 01 | SQL Fundamentals | JOINs, aggregations, subqueries and CTEs |
| 02 | Python for Analytics | Pandas, NumPy, data cleaning and visualization |
| 03 | Business Intelligence | Power BI, DAX, Excel, Looker Studio and KPIs |
| 04 | Statistics & Predictive Analytics | Regression, probability and hypothesis testing |
| 05 | Advanced Analytics & AI Tools | PandasAI, AutoViz, SweetViz, DuckDB and Polars |
| 06 | AI-Powered Analytics | Vanna, Ollama, Llama, SQLite, FastAPI and Superset |
| 07 | Automated EDA | Profiling, AI-assisted analysis, reporting and validation |
| 08 | AI Analytics Applications | Executive summaries, recommendations and deployment workflows |
| 09 | MLflow & MLOps | Experiment tracking, model registry and A/B testing |
| 10 | Time-Series Forecasting | ARIMA, Prophet, anomaly detection and dashboards |
| 11 | Business Analytics & Storytelling | Stakeholder reporting, executive dashboards and Superset |
| 12 | Production Architecture & Capstone | Modular pipelines, DuckDB optimization, caching, security auditing, documentation and integrated demo |

</details>

---

## Education

### Master of Science in Data Science

**REVA University, Bengaluru**

2026 – Present

Areas of interest:

- Data Science and Statistical Analysis
- Machine Learning
- Data Structures and Algorithms
- Database Management
- Artificial Intelligence

### Bachelor of Computer Applications

**Atmiya University, Rajkot**

CGPA: 7.72 / 10

---

<details>
<summary>What I’m learning</summary>

| Learning Area | Focus |
|---|---|
| Advanced Python | Data structures, algorithms and software development |
| Advanced SQL | Query optimization and analytical databases |
| Machine Learning | Model development, evaluation and deployment |
| Generative AI | Large language models and intelligent applications |
| RAG | Retrieval-Augmented Generation |
| AI Agents | Agentic workflows and intelligent automation |
| MLOps | Experiment management and model deployment |
| AI Engineering | Reliable, production-oriented AI applications |

</details>

## GitHub Activity

<img src="https://komarev.com/ghpvc/?username=harsh0416-P&amp;color=DC2626&amp;style=flat-square&amp;label=PROFILE+VIEWS" alt="Profile views"/>

<div align="center">

<a href="https://github.com/harsh0416-P?tab=repositories">
<img src="https://img.shields.io/badge/Explore%20Repositories-075985?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Explore Repositories"/>
</a>

<a href="https://github.com/harsh0416-P">
<img src="https://img.shields.io/github/followers/harsh0416-P?style=for-the-badge&amp;logo=github&amp;color=DC2626&amp;label=Followers" alt="GitHub followers"/>
</a>

<br><br>

<a href="https://github.com/harsh0416-P">
View my live GitHub contribution history
</a>

</div>

### Contribution Animation

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake.svg"/>
  <img width="100%" src="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake.svg" alt="GitHub Contribution Animation"/>
</picture>

</div>

---

## Connect With Me

[Portfolio](https://harsh-portfolio-sigma-bay.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/harsh-sanchaniya-10310b3a2/) · [Email](mailto:harshsanchaniya2@gmail.com)
