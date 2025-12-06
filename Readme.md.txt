# Zomato Bangalore Restaurant Analytics

End-to-end analysis of Zomato restaurant data for Bangalore — data cleaning (70k → 51k), EDA, basic recommendation logic and a 4‑page Power BI dashboard with business recommendations.

Table of Contents

Project Overview

Folder Structure

Dataset

Data Cleaning Summary

Exploratory Data Analysis (EDA)

Models / Analytics

Power BI Dashboard

Key Findings & Recommendations

How to Run

Requirements

Future Improvements

Author

License

Project Overview

This project analyses Zomato restaurant listings for Bangalore to identify:

High-opportunity areas for launching new restaurants

Under-served cuisines

Price vs. rating dynamics

Location-wise risks and opportunities

Data-driven business recommendations through Power BI

The original dataset had ~70,000 rows. After cleaning, ~51,000 rows were used for analysis.

Folder Structure
Zomato-Bangalore-Analytics/
├─ data/
│  ├─ raw/
│  ├─ processed/
│  └─ sample_for_github.csv
├─ notebooks/
│  ├─ Zomato_analysis.ipynb
│  ├─ Zomato_dashboard.pbit
├─ images/
│  ├─ exec_view.png
│  └─ ...
├─ requirements.txt
├─ README.md
└─ LICENSE

Dataset

Source: Zomato Bangalore dataset (loaded via a GitHub path in the notebook)

Rows before cleaning: ~70,000

Rows after cleaning: ~51,000

Key columns:
name, location, cuisines, average_cost_for_two, aggregate_rating, votes, price_segment, rating_category

Common data issues observed: missing ratings, inconsistent cuisine formatting, duplicates, wrong datatypes, currency symbols, irregular text formatting, and multi-cuisine strings requiring normalization.

Data Cleaning Summary

Removed exact and near duplicates (same name + location)

Normalized cuisine values (splitting multi-cuisine strings, trimming, formatting)

Converted cost and vote columns to numeric

Removed or imputed missing ratings

Created derived features:

price_segment (Budget / Moderate / Expensive / Premium)

rating_category (Excellent / Very Good / Good / Average / Poor)

cuisine_opportunity_score (custom opportunity scoring metric)

Exploratory Data Analysis (EDA)

Major analyses performed:

Top cuisines by popularity and average rating

Price segment distribution and rating trends

Cost vs. rating relationship

Location-wise restaurant density and average rating

Vote distribution and outlier inspection

Models / Analytics
Cuisine Opportunity Score

A custom metric created using:

Average rating

Average votes

Cuisine supply (number of restaurants)

Formula used:

score = normalized(avg_votes)*0.5 + normalized(avg_rating)*0.4 - normalized(restaurant_count)*0.1

Recommendation Logic

Combine cuisine score + location demand indicators

Filter by rating category & price segment

Generate a ranked list of high-opportunity cuisine–location pairs

Power BI Dashboard

A 4-page Power BI dashboard is included (Zomato_dashboard.pbit):

Executive View – KPIs, top cuisines, price vs. rating

Cuisine & Price Analysis – cuisine comparisons, vote patterns

Market Coverage & Growth – location heatmap, density, risk & opportunity

Business Recommendations – top recommended cuisines & areas based on opportunity score

To use the dashboard:

Open the .pbit file in Power BI Desktop

Load data/processed/zomato_cleaned.csv when prompted

Key Findings & Recommendations

Top opportunity locations: Church Street, Lavelle Road, Indiranagar, Koramangala (ranked using density + rating gaps)

High-potential cuisines: Continental, Chinese, North Indian (high score + low supply mismatch)

Price sweet spot: Restaurants priced between ₹300–₹600 for two showed consistently higher ratings

Business recommendation: Focus on moderate-priced Continental and Chinese restaurants in Church Street, Lavelle Road, and Indiranagar for best ROI based on demand–supply imbalance


How to Run

Clone the repository:

git clone https://github.com/<yourusername>/Zomato-Bangalore-Analytics.git


Create and activate a virtual environment:

python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux


Install dependencies:

pip install -r requirements.txt


Open the notebook:

jupyter lab


Open: notebooks/Zomato_analysis.ipynb

To view the dashboard: open Zomato_dashboard.pbit → load zomato_cleaned.csv

Requirements
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
openpyxl

Future Improvements

Add KMeans clustering for location segmentation

Perform sentiment analysis on reviews

Build a Flask web app for interactive analytics

Create automated ETL pipeline (Power Query/Python)

Author

Rivu Biswas — Data Analyst

Email: your.email@example.com

LinkedIn: https://www.linkedin.com/in/your-profile

License

MIT License

