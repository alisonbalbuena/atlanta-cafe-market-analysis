# Atlanta Cafe Market Analysis

Where is cafe demand in Atlanta actually strong, and where does it only look strong?

**[Try the Cafe Finder](https://alisonbalbuena.github.io/atlanta-cafe-market-analysis/cafe-finder.html)**

## Key finding
At first, Midtown looked like the strongest market: 1,327 reviews per cafe on average, nearly 4x every other neighborhood. The obvious conclusion was that Midtown could support more cafes.

Then I checked the median, which was only 226. Three cafes on Peachtree St were pulling up the whole average, while the rest of Midtown was in a normal range. Street-level location matters more than neighborhood, and a simple average almost led me to the wrong answer.

## Method
- Pulled 116 cafes across Gwinnett County and Atlanta from the Google Places API
- Used review count as a proxy for customer traffic
- Compared averages to medians, then checked individual outliers

## Files
- `Cafe_market_&_demand_analysis_across_Gwinnett_Atlanta.ipynb`: data pull, cleaning and analysis
- `cafe_market_data_gwinnett_atlanta.csv`: the cleaned dataset
- `cafe-finder.html`: interactive tool that recommends cafes by location and use

## Limitations
Review count is not the same as foot traffic. Use categories are inferred from ratings and review volume, not review text.

## Next step
Pull review text through Google's Place Details API, so use categories come from what customers actually say.

## Tools
Python, pandas, Google Places API, Google Sheets, HTML, CSS, JavaScript
