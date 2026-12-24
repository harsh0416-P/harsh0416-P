<img src="./assets/hs-banner.svg" width="100%" alt="Harsh Sanchaniya — Data Analytics and Applied AI, Bengaluru" />

<p align="center">
  <a href="https://harsh-portfolio-sigma-bay.vercel.app/"><b>Portfolio ↗</b></a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/harsh-sanchaniya-10310b3a2/"><b>LinkedIn ↗</b></a>
  &nbsp; · &nbsp;
  <a href="mailto:harshsanchaniya2@gmail.com"><b>Email ↗</b></a>
</p>

I'm **Harsh Sanchaniya**, an MSc Data Science student at **REVA University, Bengaluru**, interested in Data Analytics, Machine Learning and Applied Artificial Intelligence.

I build Python and SQL applications that transform raw data into useful insights, automate analytical workflows and help people interact with data using natural language.

My current focus is developing intelligent applications using machine learning, NLP, data engineering and AI agents.

---

## 🚀 Currently Building · [RoleScope AI](https://github.com/harsh0416-P/rolescope-ai)

An AI-powered job market intelligence platform designed to help job seekers understand industry requirements, identify skill gaps and discover relevant career opportunities.

### Project Progress

| Metric | Result |
|---|---:|
| Job listings collected | 1,717 |
| Companies integrated | 5 |
| Unique job titles | 1,539 |
| Unique location labels | 326 |
| Duplicate records | 0 |
| Automated tests passed | 23 |
| Visualizations generated | 4 |

### Data Sources

Stripe · Airbnb · Coinbase · Cloudflare · Discord

### System Architecture

```mermaid
flowchart TD
    A[Greenhouse Job APIs] --> B[Data Collection]
    B --> C[Raw JSON Storage]
    C --> D[Data Cleaning and Validation]
    D --> E[Processed Dataset]
    E --> F[Exploratory Data Analysis]
    E --> G[Automated Testing]
    F --> H[Visualizations and Reports]
    F -.-> I[Feature Engineering]
    I -.-> J[NLP and Skill Extraction]
    J -.-> K[Recommendation Engine]
    K -.-> L[AI Career Assistant]

    style A fill:#1e3a5f,color:#ffffff
    style D fill:#155e75,color:#ffffff
    style E fill:#065f46,color:#ffffff
    style F fill:#5b21b6,color:#ffffff
    style L fill:#9a3412,color:#ffffff
```

*Solid connections represent implemented components. Dotted connections represent planned development.*

### Key Findings

- Stripe and Cloudflare account for 74.14% of collected listings.
- 56 listings matched six selected Data and AI job categories.
- Machine Learning Engineer represents 50% of matched positions.
- Airbnb recorded the highest number of matching Data and AI positions.
- 47 listings mentioned Bengaluru or Bangalore.

<details>
<summary><b>Job market analysis and technical implementation</b></summary>

### Company Distribution

| Company | Job Listings | Share |
|---|---:|---:|
| Stripe | 727 | 42.34% |
| Cloudflare | 546 | 31.80% |
| Coinbase | 219 | 12.75% |
| Airbnb | 198 | 11.53% |
| Discord | 27 | 1.57% |

### Data and AI Role Distribution

| Role | Listings |
|---|---:|
| Machine Learning Engineer | 28 |
| Data Scientist | 13 |
| Data Engineer | 7 |
| Data Analyst | 5 |
| AI Engineer | 2 |
| Business Analyst | 1 |

### Engineering Decisions

- Integrated multiple public job APIs.
- Developed reusable data ingestion modules.
- Standardized job titles and location fields.
- Removed duplicates using company and job ID.
- Preserved the latest version of each listing.
- Implemented automated data quality validation.
- Generated reproducible analytical reports.
- Created synthetic test datasets for reliable testing.

### Current Limitations

The dataset represents five selected companies. Job title classification currently uses regex-based matching, which can miss equivalent position names.

Seven listings matched multiple work modes, while 916 listings had no recognizable work mode in their location field.

### Development Roadmap

- [x] Environment configuration
- [x] API integration
- [x] Data cleaning and preprocessing
- [x] Multi-company data ingestion
- [x] Exploratory data analysis
- [x] Automated analytics testing
- [ ] Feature engineering
- [ ] Job description processing
- [ ] NLP-based skill extraction
- [ ] Resume analysis
- [ ] Semantic job matching
- [ ] Personalized recommendations
- [ ] AI career assistant
- [ ] Interactive dashboard
- [ ] Deployment

</details>

**Technology:** Python · Pandas · REST APIs · Regex · Matplotlib · Seaborn · Pytest · Jupyter

[Repository](https://github.com/harsh0416-P/rolescope-ai) ·
[Data Cleaning](https://github.com/harsh0416-P/rolescope-ai/blob/main/src/processing/clean_jobs.py) ·
[EDA Notebook](https://github.com/harsh0416-P/rolescope-ai/blob/day-05-exploratory-data-analysis/notebooks/01_eda.ipynb) ·
[Analytics Report](https://github.com/harsh0416-P/rolescope-ai/blob/day-05-exploratory-data-analysis/reports/eda_summary.md)

---

## 💼 Internship Experience

### Data Analyst Intern · Cynaris Solutions

**Duration:** 12 Weeks  
**Domain:** Data Analytics, Business Intelligence, Machine Learning and AI

During my internship, I developed an end-to-end analytics pipeline using a synthetic real estate dataset covering eight cities and 24 months.

The project progressed from SQL fundamentals and exploratory analysis to forecasting, automated reporting, machine learning experiment tracking and production-oriented analytics workflows.

### Key Achievements

| Metric | Result |
|---|---:|
| Internship duration | 12 weeks |
| Base property listings | 600 |
| Synthetic benchmark records | 100,000 |
| Cities analyzed | 8 |
| Historical data | 24 months |
| Maximum query speedup | 3.09× |
| Forecast evaluation MAPE | 11.44% |

### Technical Workflow

```mermaid
flowchart TD
    A[Raw Property Data] --> B[Data Validation]
    B --> C[SQL and DuckDB Analytics]
    C --> D[Exploratory Analysis]
    D --> E[Business Intelligence]
    D --> F[Statistical Analysis]
    D --> G[Machine Learning]
    E --> H[Business Reports]
    F --> H
    G --> I[Forecasting and Evaluation]
    I --> H
    H --> J[Integrated Analytics Pipeline]

    style A fill:#1e3a5f,color:#ffffff
    style C fill:#155e75,color:#ffffff
    style G fill:#5b21b6,color:#ffffff
    style J fill:#065f46,color:#ffffff
```

<details>
<summary><b>12-week internship learning and implementation</b></summary>

| Week | Focus Area |
|---|---|
| 01 | SQL and database analytics |
| 02 | Python and data visualization |
| 03 | Business intelligence and KPI development |
| 04 | Statistical analysis |
| 05 | AI-assisted exploratory data analysis |
| 06 | Natural language to SQL and Apache Superset |
| 07 | Competitive intelligence analytics |
| 08 | Automated business reporting |
| 09 | MLflow and model lifecycle management |
| 10 | Time-series forecasting and anomaly detection |
| 11 | Data storytelling and stakeholder reporting |
| 12 | Production pipeline and integrated capstone |

</details>

<details>
<summary><b>DuckDB vs Pandas performance benchmark</b></summary>

### Performance Optimization

Compared equivalent aggregation operations using DuckDB and Pandas on 100,000 synthetic records.

| Aggregation | DuckDB Speedup |
|---|---:|
| Transaction | 3.09× |
| City | 2.31× |
| Property | 1.68× |

The benchmark demonstrates how query performance varies across aggregation workloads. Results are specific to the tested dataset and execution environment.

</details>

<details>
<summary><b>Forecasting and production engineering</b></summary>

### Forecasting

- Developed time-series forecasting models using Prophet.
- Used chronological train-test splitting.
- Trained models on 18 months of historical observations.
- Evaluated predictions against the remaining six months.
- Achieved 11.44% MAPE on the synthetic holdout dataset.
- Visualized forecast uncertainty intervals.

### Production Engineering

- Modular Python architecture
- Configuration-driven execution
- Automated data validation
- LRU query caching
- Performance benchmarking
- Security auditing
- Automated testing
- Integrated business reporting

</details>

**Technology:** Python · SQL · DuckDB · Pandas · Polars · Prophet · MLflow · Streamlit · Apache Superset · PostgreSQL

[Internship Repository](https://github.com/harsh0416-P/cynaris-internship-Harsh) ·
[Capstone Pull Request](https://github.com/harsh0416-P/cynaris-internship-Harsh/pull/58) ·
[Analytics Platform](https://github.com/harsh0416-P/ai-data-analyst-platform)

---

### Mutual Fund Analytics · Bluestock Fintech

**Domain:** Financial Analytics, Investment Research and Business Intelligence

Developed a financial analytics project to evaluate mutual fund performance, investment risk, investor behavior and portfolio characteristics using Python, SQLite and Power BI.

### Dataset Overview

| Metric | Records |
|---|---:|
| Mutual funds | 40 |
| Historical NAV records | 46,000 |
| Investment transactions | 32,778 |
| Benchmark observations | 8,050 |
| Portfolio holdings | 322 |
| Database tables | 11 |

### Financial Analytics Architecture

```mermaid
flowchart TD
    A[Financial Datasets] --> B[Data Ingestion]
    B --> C[SQLite Database]
    C --> D[Performance Analytics]
    C --> E[Risk Analytics]
    C --> F[Investor Analytics]
    D --> G[Fund Scorecard]
    E --> G
    F --> H[Investor Cohort Analysis]
    G --> I[Power BI Dashboard]
    H --> I

    style A fill:#1e3a5f,color:#ffffff
    style C fill:#155e75,color:#ffffff
    style G fill:#5b21b6,color:#ffffff
    style I fill:#065f46,color:#ffffff
```

<details>
<summary><b>Financial performance and risk analytics</b></summary>

### Performance Metrics

- Daily and cumulative returns
- Compound Annual Growth Rate (CAGR)
- Benchmark comparison
- Alpha and Beta
- Rolling performance analysis
- Sharpe Ratio
- Sortino Ratio

### Risk Analysis

- Maximum drawdown
- Recovery period analysis
- Value at Risk (VaR)
- Conditional Value at Risk (CVaR)
- Volatility analysis
- Sector concentration using HHI

### Investor Behavior

- SIP continuity analysis
- Investment cohort analysis
- Investor segmentation
- Contribution frequency analysis
- Interrupted investment detection

</details>

<details>
<summary><b>Mutual fund ranking methodology</b></summary>

Developed a weighted scorecard to compare mutual funds across return, risk and cost metrics.

| Metric | Weight |
|---|---:|
| Three-year return | 30% |
| Sharpe Ratio | 25% |
| Alpha | 20% |
| Expense Ratio | 15% |
| Maximum Drawdown | 10% |
| **Total** | **100%** |

Lower expenses and smaller drawdowns receive more favorable scores.

The scorecard was developed for analytical and educational purposes.

</details>

**Technology:** Python · Pandas · NumPy · SQLite · SQL · Power BI · DAX · Financial Statistics

*Private internship repository.*

---

## 📊 Data Analytics & Machine Learning Projects

### 01 · [AI Data Analyst Platform](https://github.com/harsh0416-P/ai-data-analyst-platform)

An integrated analytics engineering platform that automates data processing, business analysis and reporting.

**Key Features**

- Automated data ingestion and validation
- Exploratory data analysis
- DuckDB-powered SQL analytics
- LRU query caching
- Performance benchmarking
- Automated security auditing
- Business reporting and visualization
- End-to-end pipeline orchestration

**Technology:** Python · DuckDB · Pandas · Matplotlib · SQL · Pytest

[View Repository ↗](https://github.com/harsh0416-P/ai-data-analyst-platform)

---

### 02 · [AI-Powered Natural Language to SQL Analyst](https://github.com/harsh0416-P/ai-powered-nl-sql-analyst)

A natural language analytics application that allows users to ask business questions in English and retrieve results from a relational database.

```mermaid
flowchart TD
    A[User Question] --> B[Local Language Model]
    B --> C[Generated SQL Query]
    C --> D{SQL Validation}
    D -->|Accepted| E[SQLite Database]
    D -->|Rejected| F[Validation Message]
    E --> G[Query Results]

    style B fill:#5b21b6,color:#ffffff
    style D fill:#9a3412,color:#ffffff
    style G fill:#065f46,color:#ffffff
```

**Key Features**

- Natural language query processing
- Local language model integration
- Automated SQL generation
- Query validation
- SQLite database execution
- Automated SQL safety testing

**Testing:** 9 out of 9 SQL safety test cases passed.

**Technology:** Python · SQLite · SQL · LLMs · Ollama

[View Repository ↗](https://github.com/harsh0416-P/ai-powered-nl-sql-analyst)

---

### 03 · [AI-Powered Automated EDA](https://github.com/harsh0416-P/ai-powered-automated-eda)

An automated exploratory data analysis application that helps users understand datasets through statistical summaries, visualizations and generated reports.

**Key Features**

- CSV upload and inspection
- Missing value detection
- Duplicate identification
- Automated descriptive statistics
- Interactive visualizations
- Rule-based natural language analytics
- Pandas and DuckDB cross-validation
- Automated Markdown reports

**Technology:** Python · Pandas · DuckDB · Plotly · Chart.js

[View Repository ↗](https://github.com/harsh0416-P/ai-powered-automated-eda)

---

### 04 · [Real Estate Forecasting Dashboard](https://github.com/harsh0416-P/real-estate-forecasting-dashboard)

An interactive time-series forecasting dashboard designed to explore historical property listing prices and future price projections.

**Key Features**

- Historical market trend analysis
- Monthly average price forecasting
- Six-month forecasting horizon
- Chronological train-test evaluation
- Forecast uncertainty intervals
- Interactive Streamlit dashboard
- Automated data validation

**Technology:** Python · Prophet · Streamlit · Plotly · Pandas · NumPy

[View Repository ↗](https://github.com/harsh0416-P/real-estate-forecasting-dashboard)

---

### 05 · [MLflow Model Lifecycle Management](https://github.com/harsh0416-P/mlflow-model-lifecycle)

An end-to-end machine learning workflow focused on reproducibility, experiment tracking, model registration and inference.

```mermaid
flowchart TD
    A[Dataset] --> B[Data Preprocessing]
    B --> C[Random Forest Training]
    C --> D[MLflow Experiment Tracking]
    D --> E[Model Evaluation]
    E --> F[Model Registry]
    F --> G[Model Versioning]
    G --> H[Inference]

    style C fill:#5b21b6,color:#ffffff
    style D fill:#155e75,color:#ffffff
    style H fill:#065f46,color:#ffffff
```

**Key Features**

- Synthetic dataset generation
- Automated data quality analysis
- Random Forest regression
- Categorical feature preprocessing
- Experiment tracking
- Parameter and metric logging
- Model registration and versioning
- Automatic selection of the latest ready model

**Technology:** Python · Scikit-learn · MLflow · SQLite · Pandas

[View Repository ↗](https://github.com/harsh0416-P/mlflow-model-lifecycle)

---

### 06 · [DuckDB Analytics Benchmark](https://github.com/harsh0416-P/duckdb-analytics-benchmark)

A performance engineering project comparing analytical workloads using DuckDB and Pandas.

**Key Features**

- Reproducible synthetic dataset generation
- SQL aggregation benchmarking
- Execution time measurement
- Query performance comparison
- Analytical result validation
- Performance reporting

**Benchmark Results**

| Workload | Speedup |
|---|---:|
| Transaction aggregation | 3.09× |
| City aggregation | 2.31× |
| Property aggregation | 1.68× |

**Technology:** Python · DuckDB · Pandas · SQL

[View Repository ↗](https://github.com/harsh0416-P/duckdb-analytics-benchmark)

---

## 🤖 Artificial Intelligence & Computer Vision

### 07 · [Signova AI](https://github.com/harsh0416-P/Signova_AI)

A team-developed AI application supporting two-way communication between Indian Sign Language users and speakers.

The project combines computer vision, sequential deep learning and speech technologies to explore accessible communication.

### My Contribution

- AI and machine learning modeling
- Feature engineering
- Bidirectional GRU optimization
- Gesture recognition model development

### Recognition Pipeline

```mermaid
flowchart TD
    A[Camera Input] --> B[MediaPipe Landmark Extraction]
    B --> C[Feature Engineering]
    C --> D[Temporal Sequence Processing]
    D --> E[Bi-GRU Model]
    E --> F[Gesture Classification]
    F --> G[Text Output]
    G --> H[Speech Output]

    style B fill:#155e75,color:#ffffff
    style E fill:#5b21b6,color:#ffffff
    style H fill:#065f46,color:#ffffff
```

**Key Features**

- Real-time gesture recognition
- Indian Sign Language support
- MediaPipe-based landmark extraction
- 75 upper-body landmarks
- 20-sign recognition vocabulary
- Sequential deep learning
- Two-way communication prototype

**Technology:** Python · MediaPipe · Computer Vision · Bi-GRU · FastAPI

[View Repository ↗](https://github.com/harsh0416-P/Signova_AI)

---

### 08 · [Face Recognition Attendance System](https://github.com/harsh8907-k/attendance-monitoring-system)

A computer vision application designed to automate attendance recording through facial recognition.

**Key Features**

- Camera-based facial recognition
- Automated attendance recording
- Identity-based attendance management
- Computer vision integration

**Technology:** Python · Computer Vision · Facial Recognition

[View Repository ↗](https://github.com/harsh8907-k/attendance-monitoring-system)

---

## 💻 Software Development Projects

<details>
<summary><b>09 · Django Registration System</b></summary>

### Student Registration and Management

A web application for collecting, validating and storing student registration information.

**Features**

- Student registration forms
- Server-side validation
- MongoDB integration
- Student record retrieval
- Database error handling

**Technology:** Python · Django · MongoDB · PyMongo · HTML

[View Repository ↗](https://github.com/harsh0416-P/django-registration-system)

</details>

<details>
<summary><b>10 · Personal Portfolio Website</b></summary>

### Developer Portfolio

A responsive personal portfolio presenting my technical projects, experience, education and professional interests.

**Features**

- Responsive interface
- Interactive animations
- Project showcase
- Professional experience
- Contact information

**Technology:** React · Vite · JavaScript · Framer Motion

[Live Website ↗](https://harsh-portfolio-sigma-bay.vercel.app/) ·
[Repository ↗](https://github.com/harsh8907-k/Harsh_Portfolio)

</details>

<details>
<summary><b>11 · Public Leadership Portfolio</b></summary>

A responsive public profile website developed for a local public representative in Rajkot, Gujarat.

The project presents professional information, leadership activities and public engagement through a structured digital interface.

[View Repository ↗](https://github.com/harsh8907-k/Political_Portfolio)

</details>

<details>
<summary><b>12 · Python Programming and NumPy</b></summary>

A collection of Python programs developed while strengthening programming fundamentals and numerical computing skills.

**Learning Areas**

- Python fundamentals
- Functions and recursion
- Object-oriented programming
- Array manipulation
- Matrix operations
- NumPy
- Problem solving

[View Repository ↗](https://github.com/harsh8907-k/python-codes)

</details>

---

## 🛠 Technical Skills

| Domain | Technologies |
|---|---|
| Programming | Python, SQL, C, JavaScript |
| Data Analysis | Pandas, NumPy, Polars, Excel |
| Machine Learning | Scikit-learn, Random Forest, Prophet |
| Deep Learning | Neural Networks, GRU, Bi-GRU |
| Applied AI | NLP, LLMs, Ollama, Computer Vision |
| Databases | MySQL, PostgreSQL, SQLite, MongoDB, DuckDB |
| Visualization | Power BI, Matplotlib, Seaborn, Plotly |
| Dashboards | Streamlit, Apache Superset |
| Development | FastAPI, Django, React |
| MLOps | MLflow, Experiment Tracking, Model Registry |
| Testing | Pytest, Data Validation |
| Tools | Git, GitHub, VS Code, Jupyter Notebook |

---

## 🎓 Education

### MSc Data Science
**REVA University** · Bengaluru, Karnataka

Currently pursuing my postgraduate degree with a focus on data science, artificial intelligence, statistical learning and database systems.

### Bachelor of Computer Applications
**Atmiya University** · Rajkot, Gujarat

CGPA: **7.72 / 10**

---

## 📚 Currently Learning

- AI Agents and Agentic Workflows
- Retrieval-Augmented Generation
- Natural Language Processing
- Vector Databases and Embeddings
- Advanced Machine Learning
- Data Structures and Algorithms
- Production Machine Learning Systems
- Data Engineering and Pipeline Automation

---

## 📈 GitHub Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake-dark.svg" />
  <img width="100%" alt="Animated snake moving through my GitHub contributions" src="https://raw.githubusercontent.com/harsh0416-P/harsh0416-P/output/github-snake.svg" />
</picture>

---

<p align="center">
  <b>Interested in Data Analytics, Machine Learning and AI Engineering opportunities.</b>
</p>

<p align="center">
  <a href="https://harsh-portfolio-sigma-bay.vercel.app/">Portfolio</a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/harsh-sanchaniya-10310b3a2/">LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="mailto:harshsanchaniya2@gmail.com">Email</a>
</p>
