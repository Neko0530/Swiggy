
# Swiggy Restaurant & Cuisine Intelligence Dashboard

A Power BI report built on a star schema, covering restaurant density, cost against rating, and cuisine performance across Indian cities.

---

## What it does

* **Star schema**: a dimensional model with a bridge table, so a restaurant listing several cuisines resolves cleanly instead of fanning out.
* **Bi-directional cross filtering**: picking a cuisine updates city density and price-segment measures across the page.
* **Two pages**:
  * **Page 1 (Executive Overview)**: High-level market concentration, city rankings, price tier distribution, and top-level KPIs.
  * **Page 2 (Cuisine Intelligence & Value Matrix)**: Rating vs. cost scatter quadrant analysis, market share breakdowns, and an interactive restaurant performance leaderboard with conditional status formatting.
* **Theme**: an 8-colour palette matching Swiggy's brand (`#FC8019`, `#002B49`, `#11999E`).
* **DAX measures**: active outlet counts, rating distributions, and high-value outlet flags.

---

## Data Model & Schema Design


```

```
                 +-----------------------+
                 |       Dim_City        |
                 +-----------------------+
                             | (1)
                             |
                             | (*)

```

+-------------------+ (1)  (*) +-------------------+ (*)  (1) +-----------------------+
|   _Measures       | -------- |  Fact_Restaurant  | -------- | Bridge_Rest_Cuisine   |
|  (Calculations)   |          |     (swiggy)      |          +-----------------------+
+-------------------+          +-------------------+                      | (*)
|
| (1)
+-----------------------+
|      Dim_Cuisine      |
+-----------------------+

```

### Relationship Configuration
1. **`swiggy` $\leftarrow$ `Dim_City`**: `1:Many` single direction on `city`.
2. **`swiggy` $\leftrightarrow$ `Bridge_Restaurant_Cuisine` $\leftrightarrow$ `Dim_Cuisine`**: `1:Many` with **Bi-directional Cross Filtering (`Both`)** to handle multi-valued cuisine text arrays cleanly without duplication errors.

---

## Executive Dashboard Pages

### Page 1: Executive Overview & Market Density
* **KPI Ribbon**: Quick visibility into Total Outlets, Average Rating, Avg Cost for Two, and Total Rated Outlets.
* **Top 10 Cities Concentration**: Horizontal bar visualization showing top market presence.
* **Price Tier Segmentation**: Categorized cost metrics into *Budget ($\le$ ₹200)*, *Mid-Range (₹201–₹400)*, and *Premium (> ₹400)* tiers.
* **Header Slicers**: Instant filtering by city dropdowns and numeric rating sliders.

### Page 2: Cuisine Intelligence & Value Matrix
* **Rating vs. Cost Value Matrix**: Scatter graph using median reference lines (₹250 cost / 3.9 rating) to segment outlets into four distinct performance quadrants:
  * **Sweet Spot**: High Rating / Low Cost
  * **Premium Dining**: High Rating / High Cost
  * **Mass Budget**: Low Rating / Low Cost
  * **Value at Risk**: Low Rating / High Cost
* **Cuisine Share Treemap & Bar Chart**: Multi-valued cuisine distribution powered by the bridge model.
* **Performance Leaderboard**: High-density table featuring background conditional formatting (`#2ECC71` for top tier, `#E74C3C` for low tier).

---

## Key DAX Expressions

### Total Active Outlets
```dax
Total Restaurants = COUNTROWS('swiggy')

```

### Average Customer Rating

```dax
Avg Rating = AVERAGE('swiggy'[rating])

```

### High Value Outlets ($\ge 4.2$ Rating)

```dax
High Value Outlets = 
CALCULATE(
    [Total Restaurants],
    FILTER(
        'swiggy',
        NOT(ISBLANK('swiggy'[rating])) && 'swiggy'[rating] >= 4.2
    )
)

```

### Calculated Price Segments

```dax
Price Segment = 
VAR CostVal = 'swiggy'[cost]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(CostVal), "Unpriced",
        CostVal <= 200, "1. Budget (<= ₹200)",
        CostVal <= 400, "2. Mid-Range (₹201-₹400)",
        "3. Premium (> ₹400)"
    )

```

---



---

## How to Run This Project

1. Clone or download this repository to your local machine.
2. Open `swiggy-analytics.pbix` in **Power BI Desktop** (October 2023 build or newer recommended).
3. If prompted for data source updates, point the file path to `data/swiggy.csv`.
4. Use **`Ctrl + Click`** on page navigation buttons to explore interactively within Desktop mode.



```

```
