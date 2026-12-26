# Ammar Yasser Rakha

**Data Engineer · Dubai, UAE**

I build data pipelines and warehouses with Python and SQL: collect the data, check its quality, model it, and deliver tables that analysts and AI projects can use.

[Portfolio](https://rakha369.github.io) · [LinkedIn](https://www.linkedin.com/in/ammar-rakha/) · [Resume](https://rakha369.github.io/assets/Ammar_Rakha_CV.pdf)

## Featured project: [Hoops Data Pipeline](https://github.com/rakha369/hoops-data-pipeline)

[![pipeline](https://github.com/rakha369/hoops-data-pipeline/actions/workflows/pipeline.yml/badge.svg)](https://github.com/rakha369/hoops-data-pipeline/actions/workflows/pipeline.yml)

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

| Area | Tools |
|---|---|
| Languages | Python, SQL |
| Databases and warehouses | DuckDB, PostgreSQL, MySQL |
| Pipelines and quality | ETL, dimensional modelling, SQL data checks, pytest, GitHub Actions |
| Analytics | Power BI, pandas, Parquet |
| AI | machine learning, NLP, LLMs, RAG |
| Cloud | Google Cloud |

## More work

- [BanGaea](https://github.com/rakha369/BanGaea): crop recommendation from soil and weather data with pandas and scikit-learn. 2nd place, Orange Digital Center Egypt final ML project, 2022.
- [AI training notebooks](https://github.com/rakha369/Instant-Training-): computer vision, NLP and recommender systems.

## Background

- **MSc in Computer Engineering** (in progress), Mansoura University. Thesis on LLMs for PCB design generation and agentic AI in workflow automation.
- **BEng in Electronics and Communications Engineering**, Mansoura University, 2024.
- **Business Intelligence training, ITI**, 2023: end-to-end BI solutions with SQL, ETL and Power BI.
- **Data science training, Orange Digital Center Egypt**, 2022: 1 of 60 selected from 3,000+ applicants.
- I also teach calculus to university students, and I am the founder of [RakTech Sports](https://rakha369.github.io/projects/raktech-sports/).
