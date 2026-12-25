# Which seller groups need a closer look?

**Decision.** Review seller concentration alongside order volume before prioritising a category for supplier outreach.

![Five synthetic groups ranked by top-three share of delivered item value](seller-concentration.svg)

| State and category | Combined share of top three sellers | Delivered orders | Item value (BRL) |
| --- | ---: | ---: | ---: |
| RJ · sports | 100.00% | 6 | 601.26 |
| SP · electronics | 90.12% | 10 | 818.36 |
| RJ · food | 80.70% | 11 | 1,193.03 |

The three leading sports sellers in RJ accounted for all recorded item value in a very small group. Compare more periods and check seller availability, stock levels and substitution options before acting. A high concentration of purchases alone cannot establish supply risk.

## Explore the groups

[Filter the web report](https://dr-zohrehkaheh.github.io/sellers.html) or open the [Power BI project](../powerbi/). Try a minimum of ten orders in the web report. SP electronics moves to the top with 90.12%. In Power BI, select SP and electronics to check the underlying order count and item value.

## Calculation

1. Restrict the input to delivered orders. Group the item value by customer state, category and seller.
2. Calculate each seller’s share of the full group before selecting the top three. Filtering first would remove the rest of the denominator.
3. Add the three displayed seller shares within each group. The rounding of each share to two decimal places can affect the final digit. Count distinct orders separately because one order can involve multiple sellers.

[Category totals](../sql/01_category_demand.sql) · [Seller ranking](../sql/03_seller_concentration.sql) · [Synthetic demo](SYNTHETIC_DEMO.md)

## Reproduce the example

Run `python src/pipeline.py --mode synthetic` from a fresh checkout. Compare `01_category_demand.csv` with `03_seller_concentration.csv` in the output directory. The fixed seed is 47. All figures above come from artificial data.

In the separate [historical verification](VALIDATION.md), 1,603 of 112,650 order-item rows had no category. Keeping these as `unknown` makes them visible in reporting. Historical order counts were used for verification only.
