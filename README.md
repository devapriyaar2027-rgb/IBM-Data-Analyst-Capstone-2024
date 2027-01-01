# Stack Overflow Developer Survey 2024: Technology Trends & Compensation Analysis

## 📌 Project Overview
This project is part of the **IBM Data Analyst Capstone**. The objective is to analyze the **2024 Stack Overflow Annual Developer Survey** dataset (65,437 responses across 114 features) to uncover global trends in programming languages, database adoption, AI tool integration, and compensation benchmarks across different developer roles and experience levels.

The analysis follows the **PACE Framework (Plan, Analyze, Construct, Execute)** to translate raw survey data and exploratory analysis into actionable recommendations for technical hiring, upskilling, and career planning.

---

## 🎯 Business Objectives
* **Identify Technology Adoption:** Determine the most widely used programming languages and databases in 2024 compared to what developers plan to adopt next.
* **Evaluate AI Integration:** Measure the current adoption rate of AI tools among global software professionals.
* **Benchmark Compensation:** Analyze how developer roles and years of professional coding experience impact annual salary.
* **Deliver Actionable Insights:** Provide data-driven recommendations for tech recruiters, engineering leaders, and aspiring developers.

---

## 🛠️ Tools & Technologies
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Google Colab

---

## 🔄 Project Workflow (PACE Framework)

### 1. Plan
Defined the business problem, analytical scope, and key business questions focused on technology demand, AI adoption, and developer compensation benchmarks.

### 2. Analyze
* **Data Cleaning:** Inspected 65,437 records, selected 20 core analytical features, verified zero duplicate rows, handled missing values, standardized professional coding experience (`YearsCodePro`), and filtered extreme salary outliers (`< $1,000` or `> $500,000`).
* **Exploratory Data Analysis (EDA):** Evaluated distributions across programming languages, databases, AI tool usage, developer roles, and annual compensation.

### 3. Construct
* **Trend & Gap Analysis:** Parsed multi-select survey fields (`LanguageHaveWorkedWith`, `LanguageWantToWorkWith`, `DatabaseHaveWorkedWith`) to compare current industry usage against future developer demand.
* **Compensation Modeling:** Aggregated median annual salaries across top developer roles and mapped compensation growth against years of professional experience.

### 4. Execute
Synthesized analytical insights and visualizations into clear, practical recommendations for HR teams, engineering leaders, and aspiring developers.

---

## 📊 Key Findings & Results

### Top Programming Languages (Current vs. Desired)
* **Most Used in 2024:** JavaScript (37,492), HTML/CSS (31,816), Python (30,719), SQL (30,682), and TypeScript (23,150).
* **Most Desired for Future:** **Python (25,047)** ranks #1 as the top language developers want to work with next, followed by JavaScript (23,774) and SQL (22,480).

### Database Dominance & AI Adoption
* **Top Databases:** Relational databases lead industry infrastructure, topped by **PostgreSQL (25,536)**, **MySQL (21,099)**, and **SQLite (17,365)**.
* **AI Tool Integration:** Over **61%** of surveyed developers (**37,662**) actively use AI tools in their workflow, with an additional **13.8%** (**8,408**) planning to adopt them soon.

### Compensation & Experience Insights
* **Overall Median Annual Salary:** **$66,592**
* **Highest-Paying Top Roles:** Engineering Manager (**$115,000**), Data Engineer (**$77,261**), DevOps Specialist (**$74,874**), and Embedded Applications Developer (**$71,962**).
* **Experience Impact:** Median compensation demonstrates a strong, consistent upward trend as years of professional coding experience increase.

---

## 💡 Recommendations for Stakeholders
1. **Prioritize Core Data & Backend Skills:** Tech companies and HR teams should prioritize **Python, SQL, and PostgreSQL** in technical hiring to match both current infrastructure needs and future developer demand.
2. **Structured AI Upskilling:** Engineering leaders should integrate AI-assisted development tools and training into team workflows to capitalize on the >61% industry adoption trend.
3. **Career & Curriculum Alignment:** Aspiring analysts and developers should build strong foundations in **SQL and Python** to unlock high-demand, high-paying career tracks such as Data Engineering.

---

## 📂 Project Deliverables
* **Technical Analysis Notebook:** `IBM_Data_Analyst_Capstone_2024.ipynb` — Complete Python Exploratory Data Analysis (EDA), data cleaning, and visual storytelling following the PACE framework.
* **Business Requirements Document (BRD):** `Stack_Overflow_2024_BRD.pdf` — Formal business problem definition, stakeholder matrix, functional specifications, and key performance indicators (KPIs).
* **Executive Presentation:** `Stack_Overflow_2024_Presentation.pdf` — Stakeholder slide deck summarizing key survey insights, compensation benchmarks, and strategic recommendations.

```
