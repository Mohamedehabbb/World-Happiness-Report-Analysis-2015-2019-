# World-Happiness-Report-Analysis-2015-2019-
📊 Multi-Year Data Cleaning, Integration &amp; Insight Discovery
🌍 World Happiness Report Analysis (2015–2019)
📊 Multi-Year Data Cleaning, Integration & Insight Discovery
📌 Project Overview

This project analyzes the World Happiness Report (2015–2019) dataset to understand:

What drives happiness across countries?

How did happiness scores change over time?

Which factors have the strongest impact on national happiness?

The dataset originally contained inconsistent schemas across different years, requiring full restructuring before performing analysis.

This project focuses on:

✔ Data Cleaning
✔ Schema Standardization
✔ Multi-Year Integration
✔ Exploratory Data Analysis (EDA)
✔ Correlation & Trend Analysis

📂 Dataset Description

We used five separate CSV files:

2015.csv

2016.csv

2017.csv

2018.csv

2019.csv

Each year had different column naming conventions, including variations like:

"Happiness Score" vs "Score"

"Economy (GDP per Capita)" vs "GDP per capita"

"Trust (Government Corruption)" vs "Perceptions of corruption"

This created a schema inconsistency problem.

🛠 Data Cleaning & Standardization
🔹 Step 1 — Inspect Column Differences

Each dataset had different column names and structures.

🔹 Step 2 — Rename Columns (Schema Unification)

All datasets were standardized into the following structure:

Country
Score
GDP
Social_support
Health
Freedom
Generosity
Corruption
Year
🔹 Step 3 — Add Year Column

Each dataset was labeled with its corresponding year.

🔹 Step 4 — Select Relevant Features

Only the core happiness indicators were retained.

🔹 Step 5 — Merge All Years

All cleaned datasets were concatenated into a single unified dataframe:

df = pd.concat([df15, df16, df17, df18, df19])

Final dataset shape:

~780+ records

9 unified features

5 years of data

📊 Exploratory Data Analysis (EDA)

Key analysis performed:

Distribution of Happiness Scores

Correlation Heatmap

GDP vs Happiness Relationship

Freedom vs Happiness Impact

Corruption vs Happiness Effect

Year-over-Year Trends

🔥 Key Insights
1️⃣ GDP is the strongest predictor of happiness

Countries with higher GDP per capita consistently show higher happiness scores.

2️⃣ Social Support significantly impacts happiness

Strong community and family support systems correlate with higher happiness.

3️⃣ Corruption negatively affects happiness

Higher perceived corruption leads to lower happiness scores.

4️⃣ Freedom improves national well-being

Countries where people feel free to make life choices score higher in happiness.

5️⃣ Happiness trends are relatively stable across years

Top-ranked countries maintain their positions over time.

📈 Business / Policy Perspective

Governments aiming to increase national happiness should focus on:

Economic growth (GDP)

Strengthening social structures

Improving healthcare systems

Reducing corruption

Expanding personal freedoms

Happiness is not random — it is structurally driven.

🧠 Technical Skills Demonstrated

Data Cleaning & Preprocessing

Schema Normalization

Feature Engineering

Multi-File Data Integration

Exploratory Data Analysis

Visualization (Matplotlib / Seaborn / Plotly)

Statistical Interpretation

🚀 Future Improvements

Add machine learning models to predict happiness score

Time-series analysis per country

Clustering countries based on happiness drivers

Feature importance modeling

📎 Why This Project Matters

Real-world datasets rarely come clean.

This project demonstrates the ability to:

Handle messy, inconsistent data

Build a unified analytical structure

Extract meaningful insights

Exactly the type of skill required in real Data Science roles.

⭐ If you found this helpful

Please consider:

⭐ Starring the repository

👍 Upvoting on Kaggle

💬 Leaving feedback or suggestions

👨‍💻 Author

Mohamed Ehab
Data Science & Machine Learning Enthusiast
