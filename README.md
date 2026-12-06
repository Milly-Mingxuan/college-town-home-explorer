# Where Can You Afford a Home?

## What this site is for

Campus Home Explorer helps prospective buyers and people interested in college-town housing compare historical sale prices using one purchase budget. Users can adjust their budget, filter by state, and sort cities by the share of transactions within budget, median sale price, or number of matching sales.

## Live site

https://milly-mingxuan.github.io/college-town-home-explorer/

## Data notes

- The original CSV contains 35,442 completed sales. The affordability explorer, Q1, and Q4–Q6 use the 35,371 rows with prices from $10,000 to $5,000,000 inclusive, across 18 cities. The 71 excluded transactions have unusually low or high reported prices.
- Q1 ranks city-and-state pairs by median eligible sale price. Q2 uses all 35,442 rows to compare each city’s mean and median. The percentage gap is (mean − median) / median × 100.
- Q3 ranks cities by unrounded mean sale price, highest first, using all sales and then using valid-price sales. Equal means share a rank.
- Q4 uses the calendar year of the closing date. The change is (2025 median − 2024 median) / 2024 median × 100 for each campus area.
- Q5 calculates median days from listing to contract. It uses the 28,028 valid-price sales with both dates, including 383 same-day contracts. Date coverage varies by campus.
- Q6 divides total annual taxes by total sale prices for the same 34,683 qualifying transactions, then multiplies by 100. It uses positive annual taxes strictly below 10% of the corresponding sale price.
- Q4–Q6 group by the recorded university. All six questions are independent of the affordability controls.
- Budget match = number of eligible city sales at or below the selected budget / all eligible sales in that city. The overall share is weighted by the number of eligible sales. Median prices use all eligible sales in the city, regardless of budget.
- No street-address deduplication is performed; different units and repeated sales can share addresses. The original dataset listing ID identifies each sale.
- This is a historical comparison, not an active inventory search or a measure of borrowing eligibility. All prices exclude financing and other transaction costs.
- The five supplied data files remain unchanged.

## Tools we used

ChatGPT Work Mode coding agent, plain HTML, CSS, and JavaScript, GitHub, and GitHub Pages. The browser reads the original CSV and computes results dynamically. See [AGENT_LOG.md](AGENT_LOG.md) for the collaboration record.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026. See [data description sheet](docs/data_description_sheet.md).
