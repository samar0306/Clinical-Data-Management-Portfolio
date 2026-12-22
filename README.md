# Clinical Trial Operations — Data Analyst Portfolio

By **Samarpreet Kataria** ([LinkedIn](https://www.linkedin.com/in/samarpreet-kataria-03055b237)) — M.Tech, IIT Roorkee (2026), moving into data analytics with a biotech/healthcare domain edge.

## What is this project?

Clinical trial operations portfolio focused on site performance and subject demographics analysis. Using a clinical trial dataset (500 subjects across multiple sites) to practise Data Analyst workflows that are relevant for healthcare and consulting domains.

This is not a pharma research project — it's Data Analyst role practice using clinical operations data to show I can work with sensitive operational data, site-level reporting, and diversity metrics.

## Dataset

- Subjects table — 500 rows
- Fields: `site_id`, age, sex, ethnicity, treatment group, weight, height, BMI
- Covers multiple trial sites with enrollment diversity and age distribution

## What I'm doing in this repo

- Analyzing site-wise enrollment — which sites have higher enrollment, age spread per site
- Demographics analysis — gender distribution, ethnicity diversity (% Hispanic per site)
- Treatment group analysis — average BMI per treatment, age gaps between oldest subjects per site
- Operational reporting patterns — top 2 oldest subjects per site, sites where average age is higher than overall average, sites with highest diversity

All analysis done in DB Browser (SQLite) as real app practice, not just an online editor.

## My plan

- **Phase 1 (Done):** Basic reporting — counts per site/sex/treatment, average age/BMI
- **Phase 2 (Done):** Window functions — RANK, LAG/LEAD, PARTITION BY `site_id` for site-level insights
- **Phase 3 (Planned):** Interview-level queries — site with highest Hispanic %, treatment with highest average BMI, oldest/youngest per site with gaps
- **Phase 4 (Planned):** Power BI dashboard for the same dataset — site performance visual

Phases 3 and 4 are planned work, not yet completed; the SQL for Phases 1–2 is in `04_Sql/`.

## Timeline

- Started Oct 2026, last SQL push Nov 2026

## Tools

SQLite, DB Browser, GitHub. Power BI is planned for Phase 4.

## Project structure

The folders in this repository are:

```text
01_Protocol/            Study protocol documents
02_CRF's/               Case report forms
03_Raw data/            Raw clinical trial data
04_Sql/                 My SQL analysis (Phases 1–2)
05_Data quality/        Data-quality checks
06_Query management/    Query management files
07_Reconciliation/      Reconciliation files
08_Documentation/       Supporting documentation
09_PowerBI/             Power BI files from the source portfolio
10_Final dataset/       Final dataset
README.md               This file
```

## Credit / source

Data taken from [PoojaGoud07-cdm/clinical-data-management-portfolio](https://github.com/PoojaGoud07-cdm/clinical-data-management-portfolio). The folders and source materials above come from that portfolio; my own work here is the SQL analysis described in Phases 1–2.
