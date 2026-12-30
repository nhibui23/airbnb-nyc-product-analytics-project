# HostLens – Airbnb NYC Growth Market Analysis

**Live app:** https://airbnb-nyc-appuct-analytics-project-qkl8xdb4vwltgjrb2k8ghd.streamlit.app/

Product feasibility study by Nhi Bui, Villanova University

![HostLens app](images/app.jpg)

## The question

Should Airbnb build an AI tool that helps highly rated hosts fill empty nights? And if Airbnb wants to grow in New York, which borough should it focus on?

HostLens is my own portfolio project, written as if Airbnb leadership had asked for the study. It is not an Airbnb product.

## What I did

- **Data:** the public [Airbnb Open Data](https://www.kaggle.com/datasets/arianazmoudeh/airbnbopendata) set from Kaggle, cleaned from 102,599 rows to 63,718 NYC listings
- **Python:** cleaning, exploration, Welch's t-tests, ANOVA and Tukey's HSD
- **PostgreSQL:** demand per listing by borough, plus queries that find, rank and route the hosts HostLens would target
- **Power BI:** a two-page dashboard with a guest view and a host view (screenshots below, the .pbix file is not in this repo)
- **Prototype:** a live Streamlit app that uses the Claude API to write recommendations for a chosen listing

## Key findings

**Python pointed to the Bronx, SQL pointed to Queens.** My first pass in Python looked for high ratings and low supply, and picked the Bronx ([notebook 09](notebook/09_bronx%20location%20analysis.ipynb)). When I measured reviews per listing in SQL, Queens came out on top ([question 4](sql/02_queries._question%204.sql)).

| Borough | Listings | Average rating | Reviews per month | Reviews per listing |
|---|---|---|---|---|
| **Queens** | 9,388 | 3.34 | **2.03** | **42.5** |
| **Bronx** | **2,049** | **3.36** | 1.85 | 37.2 |
| Staten Island | 759 | 3.39 | 1.76 | 39.2 |
| Brooklyn | 25,775 | 3.27 | 1.57 | 39.1 |
| Manhattan | 25,747 | 3.29 | 1.49 | 33.9 |

- The Bronx and Queens ratings are nearly the same, so demand is the clearer difference between them. I moved Queens to the main growth market and kept the Bronx as a second option.
- Staten Island has the highest rating, but I left it out because 759 listings is a small sample.
- Reviews stand in for demand here because the data has no bookings. Reviews per listing is measured after removing 362 duplicate rows.

**The market for HostLens looks large**

- 6,412 listings (10.1%) have a 5-star rating but an estimated occupancy under 50%
- They average 19% occupancy at $620 a night
- Getting all of them to 70% occupancy would be worth about $735M a year, or $114,647 per listing. This is a best-case ceiling, not a forecast.

**What relates to ratings and occupancy**

- Host verification showed no significant link to ratings (p = 0.91)
- Listings above $1,000 a night rate slightly lower than those from $50 to $1,000 (ANOVA p = 0.0008)
- Occupancy goes from 50.5% for listings with 0 to 10 reviews to 55.2% with 11 to 50, then stops improving. HostLens uses 50 reviews as its cutoff.

## A/B test: does Instant Book lead to more reviews?

I compared listings with Instant Book on and off, using reviews per month as the metric and a 0.05 significance level.

| | Instant Book off | Instant Book on |
|---|---|---|
| Listings | 32,142 | 31,576 |
| Reviews per month | 1.609 | 1.622 |

**Result: not significant (Welch's t-test, p = 0.379).** The 95% confidence interval for the difference runs from -0.016 to 0.042 reviews per month, which includes zero. The effect size is close to nothing (Cohen's d = 0.007). Ratings showed no significant difference either (p = 0.27).

**What that means:** I found no evidence that Instant Book brings in more reviews. With this many listings, any difference is likely too small to matter, so HostLens does not recommend it as a fix for empty nights.

**What it doesn't prove:** this was not a randomized experiment. Hosts chose their own setting, so the two groups could differ in other ways. A real test would assign hosts at random, and notebook 06 lays out three experiments to run before scaling HostLens.

The full test is in [notebook 08](notebook/08_instant%20book%20ab%20test.ipynb), and the ratings version is in [notebook 03](notebook/03_guest%20decision%20drivers.ipynb).

## How it works

1. **Pick a listing:** choose a borough and one of the highly rated, low-occupancy listings
2. **See the numbers:** the app shows its rating, estimated occupancy, price and revenue gap
3. **Route the host:** under 50 reviews gets advice on building reviews, and 50 or more gets advice on positioning
4. **Get recommendations:** Claude returns three prioritized actions based on the listing's data
5. **Check nearby venues:** the app finds the closest of 20 NYC venues within 1.5 miles and can suggest a new title, description and amenities

## Screenshots

**Picking a listing**
![Listing picker](images/listing_picker.jpg)

**Recommendations for a host**
![Recommendations](images/recommendations_1.jpg)
![Recommendations continued](images/recommendations_2.jpg)

**Power BI dashboard: host view**
![Power BI host view](images/powerbi_host_view.jpg)

**Power BI dashboard: guest view**
![Power BI guest view](images/powerbi_guest_view.jpg)

## Analysis output

**SQL: every underperforming host and their revenue gap**
![SQL find hosts](images/sql_find_hosts.jpg)

SQL shows 6,375 rows instead of 6,412 because duplicate listing IDs were removed first.

**SQL: top revenue-gap listings ranked within each borough (window function)**
![SQL rank by borough](images/sql_rank_by_borough.jpg)

**Python: occupancy by review count, where the 50-review cutoff comes from**
![Review curve](images/review_curve.jpg)

**Where the underperforming listings are**
![Unused revenue by borough](images/unused_revenue_by_borough.jpg)

## Repo structure

```
data/                 raw and cleaned Kaggle data
notebook/
  01_data prep        cleaning, from 102,599 to 63,718 rows
  02_eda              guest and host patterns
  03_guest decision drivers   tests on Instant Book, verification and price
  04_host revenue model       target segment and revenue gap
  05_review count curve       where the 50-review cutoff comes from
  06_final conclusion         recommendation and proposed experiments
  07_follow up Queens finding neighborhoods and room types in Queens
  08_instant book ab test     Instant Book on vs off, by reviews per month
  09_bronx location analysis  the first pass that picked the Bronx
sql/                  table setup, three HostLens queries (find, rank and route hosts)
                      and question 4 (borough demand, Queens and Bronx)
prototype/            the Streamlit app, prompts and app data
```

## Run it locally

```bash
git clone https://github.com/nhibui23/airbnb-nyc-product-analytics-project.git
cd airbnb-nyc-product-analytics-project/prototype
pip install -r requirements.txt
streamlit run app.py
```

The recommendations need an `ANTHROPIC_API_KEY` in `prototype/.env`. You can browse listings and see the nearest venue without it.

The notebooks also need `jupyter numpy scipy statsmodels matplotlib seaborn`. For the SQL, change the CSV path in `sql/01_schema.sql` to match your computer.

## Tech

Python (pandas, SciPy, statsmodels, matplotlib, seaborn), PostgreSQL, Power BI, Streamlit, Claude API

---
*Educational project based on public data. Occupancy is estimated from calendar availability, so a blocked night looks the same as a booked one. Ratings in this dataset are also spread much more evenly than real Airbnb ratings. Treat the results as directional.*
