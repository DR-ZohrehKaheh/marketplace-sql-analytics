# Seller concentration by state and category

[Explore the same 30 groups in a browser](https://dr-zohrehkaheh.github.io/sellers.html) · [Calculation and interpretation](../docs/SELLER_REPORT.md)

Which sales groups deserve a closer look? Compare how much value the top three sellers account for with the number of delivered orders. All inputs are synthetic.

## Open in Power BI Desktop

Download or clone this repository. Keep the report and semantic model folders beside [Sellers.pbip](Sellers.pbip). Open the project in Power BI Desktop with Power BI projects and the enhanced report format enabled. Select **Refresh** to populate the local model. The [model](Sellers.SemanticModel/model.bim) embeds the 30 summary rows in a Power Query table. It needs no credentials, network connections or marketplace files.

Select a customer state and a product category. Compare the two bars with the table. Clear both slicers to return to the full ranking.

| State | Category | Top three share | Delivered orders | Item value (BRL) |
| --- | --- | ---: | ---: | ---: |
| RJ | sports | 100.00% | 6 | 601.26 |
| SP | electronics | 90.12% | 10 | 818.36 |
| RJ | food | 80.70% | 11 | 1,193.03 |

## Data and measures

The snapshot uses the synthetic pipeline with seed 47. Run `python src/pipeline.py --mode synthetic` from the repository root to regenerate the two SQL outputs. Match rows of `01_category_demand.csv` with `03_seller_concentration.csv` by customer state and category. Sum the displayed seller percentages for ranks 1 to 3 within each group.

Item value is stored as integer cents and the share as basis points. One percentage point equals 100 basis points. The report shows a share and an order count only when a single state-category pair is in scope. Orders can include several categories, so summing category order counts would double-count some orders. Item value can be summed across groups.

This is a fixed synthetic example. Refresh reads the embedded rows. The separate historical verification in the repository covers the SQL pipeline.
