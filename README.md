# Exploratory Data Analysis (EDA) — House Rent Analysis in Indian Metro Cities

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

An academic capstone project applying **Exploratory Data Analysis (EDA)** techniques to a real-world housing rental dataset, with the goal of uncovering rent patterns, cleaning erroneous data, and producing decision-ready insights for renters, property owners, and policymakers.

This project was completed as part of the IT program at **University of Technology and Applied Sciences (UTAS) – Ibra, Oman**, in line with Oman Vision 2040's focus on data-driven decision-making.

---

## 📌 Project Overview

Raw real-world data is rarely clean — it often contains missing values, type errors, and redundancies. Before any predictive model or machine learning system can be built, that data needs to be explored, understood, and cleaned. This project focuses entirely on that critical first step: **EDA**.

Using a dataset of nearly **4,700+ rental listings** (houses, apartments, and flats) across Indian metro cities, this project:

- Cleans and prepares raw CSV data for analysis
- Explores patterns, trends, and outliers using statistical and visual methods
- Answers nine specific research questions about rental behavior
- Produces clear, visual, data-driven insights — without building a predictive model (that is intentionally left as future work)

> **Note on scope:** This project does *not* build a machine learning model. It produces clean, well-understood data and the visual insights needed to brief decision-makers or feed a future modeling stage.

---

## ❓ Research Questions

The analysis is structured around nine guiding questions:

1. Which city has the most apartments listed in the data?
2. How are apartments distributed across different city areas?
3. Is there a preferred furnishing status for apartments?
4. What type of tenants are most commonly preferred by landlords?
5. Which city has the largest share of houses?
6. Do furnished or unfurnished houses have a higher average rent?
7. Is there a relationship between the number of bedrooms (BHK) and rent amount?
8. Are there any outliers in apartment size within each city?
9. Are there any noticeable patterns or trends in rent prices across different cities?

---

## 🗂️ Dataset

- **Source:** [magicbricks.com](https://www.magicbricks.com) (Indian real estate listings portal)
- **Size:** ~4,700+ residential property listings
- **Scope:** Limited to cities in India (not a global dataset)

| Column | Description |
|---|---|
| `BHK` | Number of Bedrooms, Hall, Kitchen |
| `Rent` | Monthly rent of the property |
| `Size` | Property size in square feet |
| `Floor` | Floor number and total floors in the building |
| `Area Type` | Super Area / Carpet Area / Build Area |
| `Area Locality` | Locality of the property |
| `City` | City where the property is located |
| `Furnishing Status` | Furnished / Semi-Furnished / Unfurnished |
| `Tenant Preferred` | Tenant type preferred by the landlord |
| `Bathroom` | Number of bathrooms |
| `Point of Contact` | Contact for the listing |

---

## 🛠️ Methodology

The EDA workflow followed these stages:

1. **Data Collection** — Raw listings sourced as CSV from the source portal
2. **Data Cleaning** — Handling missing values, correcting data type errors, removing redundancy
3. **Data Preparation** — Grouping, querying, aggregating, and transforming data with Python
4. **Exploration & Visualization** — Statistical summaries and charts (histograms, bar charts, pie charts, scatter plots, box plots) to answer each research question
5. **Interpretation** — Translating visual/statistical findings into decision-relevant insights

**Tools & Libraries:** Python, `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## 📊 Key Outcomes

- **Insights into Rental Patterns** — identification of key factors influencing rental prices across cities
- **Data-Driven Recommendations** — actionable insights for renters, property owners, and policymakers
- **Visualization Tools** — a clear set of charts answering each of the nine research questions

---

## 📁 Repository Structure

```
.
├── README.md              ← You are here
├── paper/
│   └── EDA_Paper.pdf       ← Full academic write-up (introduction, literature review,
│                              methodology, results, conclusions, references)
├── images/                 ← Supporting figures/visualizations (if included)
├── LICENSE
└── .gitignore
```

> This repository currently hosts the written research paper. Source code/notebooks for the analysis may be added in a future update.

---

## 👥 Team & Acknowledgements

This project was developed by an IT student team at UTAS–Ibra:

- Safa Mohammed Amur Alshukaili
- Owais Abdallah Said Alhajri
- Maryam Hamood Hamed Al Hasani
- Salim Abdallah Salim Al Salti
- Tariq Mohammed Nasser Al-Salti

With guidance and mentorship from the faculty at UTAS–Ibra, Oman.

---

## 📄 Full Paper

The complete academic report — including the introduction, literature review, requirements specification, system design, implementation details, results, and references — is available here:

📄 [`paper/EDA_Paper.pdf`](./paper/EDA_Paper.pdf)

---

## 📜 License

This work is shared under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license. You are free to share and adapt the material for non-commercial purposes, with appropriate credit. See [`LICENSE`](./LICENSE) for full terms.

---

## 📚 Selected References

- Tukey, J. (1977). *Exploratory Data Analysis*. Addison-Wesley.
- Velleman, P. & Hoaglin, D. (1981). *The ABC's of EDA*. Duxbury.
- Cleveland, W. (1993). *Visualizing Data*. Hobart Press.
- Tufte, E. R. (2001). *The Visual Display of Quantitative Information*. Graphics Press.
- McKinney, W. *Python for Data Analysis*.

*(Full reference list available in the paper.)*
