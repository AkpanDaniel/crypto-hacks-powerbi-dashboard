
# Crypto Hacks Intelligence Dashboard

An interactive Power BI report analysing 1,382 crypto hacks (2011–2026): how much was stolen, how much was recovered, and where the losses concentrate.

![Overview](images/page1_overview.png)

## Key findings
- $28B gross loss, $2B recovered (8.6% recovery rate)
- Top 10 incidents = 54% of all stolen value
- Mean hack is 27× the median, so averages mislead
- <img width="609" height="359" alt="image" src="https://github.com/user-attachments/assets/ccce8739-7e4f-48f1-af52-53c552224261" />


## What's inside
- **Page 1 – Executive Overview:** KPI flip cards, key finding banner, trend, concentration, target-type breakdown
- **Page 2 – Root Cause & Exposure:** attack classes, chain exposure, top 10 hacks, technique leaderboard
- Synced slicers: Year, Target type, Blockchain, Loss tier

## Tech
Power BI Desktop · DAX · Power Query · HTML Content Secure visual (flip cards)

## Data model
Star-style model: `dim_date` → `fact_hacks` → `bridge_hack_chains` ← `dim_chain`.
The bridge table is many-to-many, so a hack touching several chains is counted once per chain.

## Notable DAX
See [dax/measures.md](dax/measures.md): Recovery Rate %, Top 10 Share %, Skew (Mean ÷ Median), Gross Loss YoY %, and the HTML flip-card measures.

## Data
Source: [name + link]. [licence note]

## Caveat
The largest incident (2026) heavily influences totals; filter it out with the Year slicer to see the historical picture.

## Author
Daniel · [LinkedIn] · [Portfolio]
