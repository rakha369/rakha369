<p align="center">
  <img src="assets/banner.svg" alt="Ammar Yasser Rakha, Data Engineer" width="100%">
</p>

I'm Ammar Yasser Rakha, a data engineer in Dubai, UAE. I build data pipelines and warehouses with Python and SQL: collect the data, check its quality, model it, and deliver tables that analysts and AI projects can use.

**[Portfolio](https://rakha369.github.io)** · **[LinkedIn](https://www.linkedin.com/in/ammar-rakha/)** · **[Resume](https://rakha369.github.io/assets/Ammar_Rakha_CV.pdf)**

## Featured project: [Hoops Data Pipeline](https://github.com/rakha369/hoops-data-pipeline)

[![Pipeline status](https://github.com/rakha369/hoops-data-pipeline/actions/workflows/pipeline.yml/badge.svg)](https://github.com/rakha369/hoops-data-pipeline/actions/workflows/pipeline.yml)

An end-to-end batch pipeline that turns 69 seasons of professional basketball results into a DuckDB warehouse.

```mermaid
flowchart LR
    A[Source CSV] --> B[(Raw)]
    B --> Q{10 quality checks}
    Q -->|fail| X[Stop the run]
    Q -->|pass| S[Staging]
    S --> C[(Star schema)]
    C --> M[(Marts)]
    M --> O[JSON and Parquet]
```

- **Scale:** 126,314 raw rows modelled into 63,157 games
- **Quality:** 10 SQL checks, and one failure stops the run
- **Modelling:** staging layer, star schema (`fct_game`, `dim_franchise`, `dim_season`) and 5 marts
- **Automation:** tests and a full run on every push and every week, with GitHub Actions

## Tools

**Languages and databases**

<img src="assets/python.svg" alt="Python"> <img src="assets/sql.svg" alt="SQL"> <img src="assets/duckdb.svg" alt="DuckDB"> <img src="assets/postgresql.svg" alt="PostgreSQL"> <img src="assets/mysql.svg" alt="MySQL">

**Pipelines and quality**

<img src="assets/pandas.svg" alt="pandas"> <img src="assets/parquet.svg" alt="Parquet"> <img src="assets/pytest.svg" alt="pytest"> <img src="assets/github-actions.svg" alt="GitHub Actions">

**Analytics, AI and cloud**

<img src="assets/power-bi.svg" alt="Power BI"> <img src="assets/scikit-learn.svg" alt="scikit-learn"> <img src="assets/google-cloud.svg" alt="Google Cloud">

## More work

- **[BanGaea](https://github.com/rakha369/BanGaea):** crop recommendation from soil and weather data with pandas and scikit-learn. 2nd place, Orange Digital Center Egypt final ML project, 2022.
- **[AI training notebooks](https://github.com/rakha369/Instant-Training-):** computer vision, NLP and recommender systems.

## Background

- **MSc in Computer Engineering** (in progress), Mansoura University. Thesis on LLMs for PCB design generation and agentic AI in workflow automation.
- **BEng in Electronics and Communications Engineering**, Mansoura University, 2024.

<details>
<summary>Training, teaching and business</summary>

- **Business Intelligence training, ITI**, 2023: end-to-end BI solutions with SQL, ETL and Power BI.
- **Data science training, Orange Digital Center Egypt**, 2022: 1 of 60 selected from 3,000+ applicants.
- I teach calculus to university students.
- I am the founder of [RakTech Sports](https://rakha369.github.io/projects/raktech-sports/), a sports performance and video analysis company.

</details>
