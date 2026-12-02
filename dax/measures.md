# DAX Measures

All measures live in the `KPI` table. Format each as noted.

## Core KPIs
```DAX
Gross Loss USD = SUM(fact_hacks[amount])
Recovered Funds USD = SUM(fact_hacks[returnedFunds])
Net Unrecovered Loss USD = SUM(fact_hacks[net_loss_usd])
Recovery Rate % = DIVIDE([Recovered Funds USD], [Gross Loss USD], 0)
Total Hacks = DISTINCTCOUNT(fact_hacks[hack_id])
Median Hack Loss USD = MEDIAN(fact_hacks[amount])
```

## Analyst measures
```DAX
Mean Hack Loss USD = AVERAGE(fact_hacks[amount])
Skew (Mean ÷ Median) = DIVIDE([Mean Hack Loss USD], [Median Hack Loss USD], 0)
Top 10 Share % =
VAR top10 = TOPN(10, VALUES(fact_hacks[hack_id]), [Gross Loss USD])
RETURN DIVIDE(SUMX(top10, [Gross Loss USD]), [Gross Loss USD], 0)
Mega Hack Share % =
DIVIDE(CALCULATE([Gross Loss USD], fact_hacks[loss_tier] = "$100M+ Mega Hack"), [Gross Loss USD], 0)
Gross Loss YoY % =
VAR prev = CALCULATE([Gross Loss USD], DATEADD(dim_date[Date], -1, YEAR))
RETURN DIVIDE([Gross Loss USD] - prev, prev)
Largest Hack USD = MAX(fact_hacks[amount])
Largest Hack Name = MAXX(TOPN(1, fact_hacks, fact_hacks[amount]), fact_hacks[name])
```

## Concentration chart
```DAX
Incident Share % =
DIVIDE([Total Hacks], CALCULATE([Total Hacks], ALLSELECTED(fact_hacks[loss_tier], fact_hacks[Tier Order])))
Gross Share % =
DIVIDE([Gross Loss USD], CALCULATE([Gross Loss USD], ALLSELECTED(fact_hacks[loss_tier], fact_hacks[Tier Order])))
```

## Key finding banner
```DAX
Key Finding =
"Top 10 hacks account for " & FORMAT([Top 10 Share %], "0%") &
" of all stolen value. The average hack is " & FORMAT([Skew (Mean ÷ Median)], "0") &
"× the median, and only " & FORMAT([Recovery Rate %], "0.0%") & " was ever recovered."
```

## Tier sort column (Power Query, Add Column > Custom Column, name: Tier Order)
```
if [loss_tier] = "Unquantified ($0)" then 0
else if [loss_tier] = "Under $100K" then 1
else if [loss_tier] = "$100K - $1M" then 2
else if [loss_tier] = "$1M - $10M" then 3
else if [loss_tier] = "$10M - $100M" then 4
else 5
```

## Flip cards (HTML Content Secure visual)
### Flip CSS
```DAX
Flip CSS =
"<style>
.card{width:220px;height:120px;perspective:800px}
.inner{position:relative;width:100%;height:100%;transition:transform .6s;transform-style:preserve-3d}
.card:hover .inner{transform:rotateY(180deg)}
.face{position:absolute;inset:0;border-radius:12px;padding:14px;box-sizing:border-box;color:#fff;font-family:Segoe UI;backface-visibility:hidden}
.front{background:#13151f;border:1px solid #23263a}
.back{background:#2a1019;border:1px solid #ff3b6b;transform:rotateY(180deg);font-size:13px}
.l{font-size:12px;color:#c9cee0}.v{font-size:32px;font-weight:700}
</style>"
```
### Flip Card Gross
```DAX
Flip Card Gross =
[Flip CSS] &
"<div class='card'><div class='inner'>
<div class='face front'><div class='l'>GROSS LOSS</div>
<div class='v'>" & FORMAT([Gross Loss USD]/1e9, "$0.0") & "bn" & "</div></div>
<div class='face back'>Mean hack: " & FORMAT([Mean Hack Loss USD]/1e6, "$0.0") & "M<br>Largest: " & FORMAT([Largest Hack USD]/1e9, "$0.00") & "bn<br>Mega-hack share: " & FORMAT([Mega Hack Share %], "0%") & "</div>
</div></div>"
```

The other seven flip cards (Recovered, Net, Recovery Rate, Total Hacks, Median, Skew, Top 10) follow the same pattern: `[Flip CSS] &` followed by a front face (label + value) and a back face with three supporting lines. Paste the remaining ones from your Power BI file.
