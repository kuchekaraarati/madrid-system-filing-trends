# Madrid System Filing Trends, 1995-2025
Tableau dashboard analysing Madrid System international trademark filings by country and region, 1995-2025, using public WIPO statistics.


An interactive dashboard analysing 30 years of international trademark applications filed through WIPO's Madrid System, by applicant country and region.

**Live dashboard:** https://public.tableau.com/views/MadridSystemFilingTrends1995-2025/MadridSystemfilingTrends1995-2025?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Purpose

A personal portfolio project built from public WIPO statistics. It shows how I turn a raw statistical download into a clear dashboard that a non-technical reader can use to understand customer filing trends: who files, how volumes have changed over time, and where growth is coming from. It uses public data only. It does not use any WIPO internal or payment data.

## Questions

1. How have Madrid applications changed from 1995 to 2025?
2. Which countries of applicants file the most, and how concentrated is filing?
3. Which countries have grown fastest in the last ten years?
4. How do regions compare over time?

## Key findings

| Finding | Figure |
|---|---|
| Total applications, 1995 | 19,565 |
| Total applications, 2025 | 64,220 (about 4.0% average annual growth since 1995) |
| Peak year | 2021, with 73,763 applications |
| Change, 2024 to 2025 | -0.5% |
| Top applicant country, 2025 | United States of America, 10,993 |
| Next four | Germany 6,151; China 5,882; France 4,026; United Kingdom 3,827 |
| Share of the top 5 countries, 2025 | 48.1% of country-level applications |
| Fastest growth, 2015 to 2025 (countries with 300+ applications in 2025) | Canada 70 to 927; India 151 to 479; Republic of Korea 856 to 2,471; China 2,414 to 5,882 |
| Regions, 2015 to 2025 | Asia 8,018 to 16,572; Northern America 7,443 to 11,920; Europe 30,965 to 32,446 |

## Data

- **Source:** WIPO Statistics Database (IP Statistics Data Center), Madrid System, indicator 2a, *Applications by country of holder (by date of receipt at IB)*, yearly statistics 1995 to 2025.
- **Downloaded:** December 2026.
- **File in this repo:** `data/madrid_applications_by_holder_clean.csv` (5,580 rows: Level, Country, Code, Year, Applications).

## Method

1. Downloaded the indicator as CSV for all countries, 1995 to 2025.
2. Reshaped the table from one column per year to one row per country per year, so it works in Tableau.
3. Converted blank cells to 0 and removed thousands separators.
4. Added a **Level** column (Country, Region, Total, Unknown), because the download mixes country rows with regional subtotals and a total. Country charts filter to Level = Country, and the trend and KPI cards use Total.
5. Checked the data: the 2025 total of 64,220 is close to the figure in WIPO's Madrid Yearly Review (about 64,150, an estimate), and the US figure (10,993) is close to the review's 10,997.
6. Built four charts and four KPI cards in Tableau Public and assembled them into one dashboard.

## Limitations

- The data counts **applications** by holder country, not registrations, fees or payments. It says nothing about payment behaviour.
- The country rows differ from the Total row by a small unallocated amount (12 applications in 2025). Percentages in this project use the stated base.
- Growth percentages favour countries that start from a small base. Canada's rise (70 to 927) is measured from a small starting number, and I have not analysed the reasons for it.
- Recent years may be revised by WIPO.

## How this relates to Madrid customer data work

The same approach would apply to customer and payment data: clean and reshape the data, separate the totals from the detail, analyse trends by customer group, and present the findings in a dashboard that Finance and Madrid colleagues can use.

## Files

- https://github.com/kuchekaraarati/madrid-system-filing-trends: this file
-  cleaned dataset
-  image of the published dashboard
