# Airbnb Market Intelligence – New York City

**Team:** Stelios Christopoulos · George Christodoulou · Sotiris Sampaziotis
**Program:** Data Science Bootcamp, Big Blue Data Academy (GitHub Project 1 – Exploratory Data Analysis)

## Business scenario

We are a property management consulting company. Our clients are property owners and investors who want to enter the New York Airbnb market. Before they invest, we answer three questions:

| Question | What we look at |
|---|---|
| **WHERE** should they compete? | Listings, prices and service fees by borough and neighbourhood |
| **WHO** are they competing with? | Individual hosts vs. multi-listing (professional) hosts |
| **HOW** should they operate? | Host verification, instant booking and cancellation policy vs. guest engagement |

## Dataset

- **Source:** Airbnb Open Data (New York City), Kaggle, file `Airbnb_Open_Data.csv`
- **Size:** 102,599 rows × 26 columns (raw) → 101,811 listings after cleaning
- **Tools:** Python, pandas, NumPy, Matplotlib, Seaborn

## Repository structure

```
airbnb-eda/
├── data/            Raw data (Airbnb_Open_Data.csv) and the shared cleaned file (clean.csv)
├── cleaning/        cleaning.ipynb – builds data/clean.csv used by every notebook
├── analysis/        One notebook per team member
│   ├── market_sotiris.ipynb        WHERE: market map (Sotiris Sampaziotis)
│   ├── host_concentration.ipynb    WHO: host concentration (Stelios Christopoulos)
│   └── georgepart.ipynb            HOW: host playbook (George Christodoulou)
├── figures/         PNG charts exported from the notebooks
├── presentation/    Final 10-slide presentation (WHY – HOW – WHAT)
└── README.md
```

## Data cleaning (`cleaning/cleaning.ipynb`)

- Dropped `license`, `house_rules`, `country`, `country code` (empty, free text or a single value)
- Removed 541 exact duplicate rows
- Converted `price` and `service fee` from text (`$1,060`) to numbers
- Kept only listings with a valid price (> 0)
- Fixed borough spelling errors (`brookln`, `manhatan`), leaving 5 boroughs
- Converted `last review` to a date and saved `data/clean.csv`

## Key findings

**WHERE – market map**
- Manhattan (42.7%) and Brooklyn (40.8%) hold 83% of all listings. The Bronx and Staten Island hold less than 4%.
- Average price is almost the same in every borough ($623–$630). Service fee (~$125) and construction year (~2012) barely change.
- Location decides how much competition you face, not what you can charge.

**WHO – host concentration**
- 62% of listings belong to single-listing hosts, but 38% belong to hosts with 2+ listings and 12% to hosts with 6+.
- Large hosts are most present in Manhattan: 17% of its listings, vs. 6% in Brooklyn.
- Hosts with 6+ listings are available 236 days a year on average, 2.2× more than single-listing hosts (106). Company names such as Blueground and Sonder lead the host ranking.

**HOW – host playbook**
- Median reviews per month hardly change with host verification (0.74 vs 0.74), instant booking (0.75 vs 0.74) or cancellation policy (flexible 0.75 vs strict 0.73).
- All 12 combinations of the three choices fall between 0.71 and 0.77 (7,000+ observations each). No combination is a clear winner.
- Entire apartments in Manhattan show lower review activity than the overall market under every combination.

## Recommendations

1. **Choose location by competition, not by average price.** Manhattan is the largest and most professional market, while prices are almost equal across boroughs.
2. **Do not expect settings to create demand.** Choose verification, instant booking and cancellation policy for trust and risk.
3. **Test by segment.** Segments behave differently; measure real bookings before scaling.

## Limitations

- The dataset appears modified for practice: prices are spread almost evenly between $50 and $1,200, and host IDs rarely repeat, so host size relies on the `calculated host listings count` column.
- Reviews per month are a proxy for engagement, not confirmed bookings.
- Availability shows open calendar days, not booked nights.
- Results are descriptive associations, not causes. Statistical significance was not tested.
