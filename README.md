# The "Last Mile" Logistics Auditor

I try to understand the recent spike in negative customer reviews at Veridi Logistics, an e-commerce aggregator that manages shipping across Brazil for thousands of online sellers. This was a recruitment exercise (April 2026), based on the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

[Notebook](Logistics_auditor.ipynb) ([PDF](Logistics_auditor.pdf)) | [Dashboard](https://public.tableau.com/app/profile/abc.1237160/viz/TheLastMileLogisticsAuditor/Tableaudebord1)

## Results

1. There is an overall decrease in user satisfaction as packages are late. On average, almost 1 review point is lost in the first 5 days of delay.

2. The total proportion of late orders is less than 10%, however the states of Alagoas and Maranhão are disproportionately affected. Respectively 24% and 20% of the orders from those states are late.

3. Late orders are more common when the buyer and the seller are far apart: 7% of the orders are late below 500 km, against 14% between 2000 and 2500 km.

4. The largest delays seem to occur between delivery to the carrier and delivery to the customer. This stage takes about 10 more days on average for orders up to 5 days late, and about 25 more days for the later ones.

I was not able to figure out the cause of the delays, but this shows where to look.

## Data cleaning

- I looked for duplicates (full rows or selected columns) and removed them where it didn't make sense to have duplicates.
- I tried to understand the different `order_status` so that I could identify scenarios that didn't make sense. Only delivered orders are used in the results.
- The Geolocation dataset was the toughest: the same zip code can have locations very far apart. I left out the worst zip codes based on inter-quartile distances, and settled for a median value where I wished I had a good average. None of the other free datasets I could find were as complete.

## Running the notebook

Put the Olist CSV files in the same folder as the notebook (the map is already in `map`). The packages needed are `numpy`, `pandas`, `matplotlib`, `geopandas` and `geopy`.
