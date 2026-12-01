# Where Do Shoppers Drop Off? A Funnel Analysis of an Online Cosmetics Store

## The question
Shoppers move through a funnel: they view a product, add it to their cart, and (sometimes) buy it. I wanted to know where the store loses the most shoppers, and whether that changes with product price.

## The decision this supports
Which step of the shopping flow a product team should fix first, and for which price tier. The answer changes what gets tested next: product page improvements, cart nudges, or cart reminders.

## Data
Public Kaggle dataset "eCommerce Events History in Cosmetics Shop" (Michael Kechinov). I used December 2019 only: 3,533,286 events (views, add to cart, remove from cart, purchases), each tied to a user, a session, a product, and a price.

Data quality check: category was missing in 98.3% of rows and brand in 42.7%, so I did not analyze by category or brand. Price was never missing, so I split the funnel by price.

## Method
* **SQL (SQLite):** built a session level funnel with a CTE and CASE WHEN flags, then used a window function (NTILE) to split products into four equal price groups.
* **Python (pandas, matplotlib, statsmodels):** loaded the data, drew the chart, and ran two proportion z tests comparing the cheapest and most expensive groups.

## Results

**Overall funnel (sessions, one session is one visit to the store):**

| Step | Sessions | Share of previous step |
|---|---|---|
| Viewed a product | 794,417 | |
| Also added to cart | 130,125 | 16.4% |
| Also purchased | 19,819 | 15.2% |

Only 2.5% of viewing sessions ended in a purchase. Separately, 28,894 sessions contained a purchase, but only 19,819 of them also had a view and a cart in the same visit. That means about 3 in 10 purchase sessions skipped the browsing path.

**Funnel by product price (products grouped into four equal sized price tiers):**

| Price range | View to cart | Cart to purchase |
|---|---|---|
| $0.00 to $2.81 | 17.2% | 16.1% |
| $2.81 to $5.22 | 16.0% | 14.6% |
| $5.22 to $10.32 | 13.8% | 15.4% |
| $10.32 to $327.78 | 8.3% | 18.2% |

![Funnel conversion by product price](funnel_by_price.png)

Both differences between the cheapest and most expensive tiers were statistically significant (p < 0.001).

## Takeaways
1. **Price mainly affects the step from viewing to adding to cart.** Shoppers add the most expensive products to their cart about half as often as the cheapest (8.3% vs 17.2%).
2. **Price does not hurt the step from cart to purchase.** Shoppers who add an expensive item buy it slightly more often (18.2%) than shoppers who add a cheap one (16.1%). This could mean people who cart a pricey item were already serious about it, but this data can't confirm that.
3. **Most carts still do not convert.** Across all price tiers, only about 15 to 18 percent of products added to a cart were bought in the same visit.

## Recommendation (ideas to test, not proven conclusions)
* **For expensive products,** focus on the view to cart step. Test richer product pages, such as reviews, clearer product details, and trust signals.
* **For cheap products,** test a nudge at the cart, such as a bundle offer or a free shipping threshold.
* **For all products,** test a cart reminder. Many purchases appear to happen in a later visit than the one where the item was carted, so reminding shoppers could recover sales that are currently lost.

## A behavioral hypothesis (not tested here)
Adding a pricey item to the cart may signal more commitment, which would explain why those carts convert well even though fewer products get carted at all. Price may also act as a barrier at the first decision point, where shoppers are still comparing options. This analysis can't separate those explanations.

## Limitations
* I used one month of data, so seasonality (December) may affect the results.
* The same shopper and visit can appear in many rows, so the p-values look more certain than they really are. The direction of the findings is clear, but I would not rely on the exact p-values.
* This is observational data. Price tiers also differ in product type, so price may not be the only thing driving the differences.
* Items removed from the cart (664,655 removals vs 927,124 adds) were not analyzed, and could explain part of the cart drop off.
* The idea that shoppers return later to buy is a hypothesis. I did not track individual shoppers across visits.

## Files
* `cosmetics-funnel-analysis.ipynb`: the full notebook with SQL, Python, and results
* `funnel_by_price.png`: the chart above
* The dataset is too large for GitHub, so download it from Kaggle (link above)
