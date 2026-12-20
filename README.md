# Executive Sales Performance Dashboard

An interactive **Tableau** dashboard that turns four years of retail orders (2013–2016, 9,994 line items, $2.30M in sales) into answers for management. It covers where the money comes from, where profit is lost, and what to do about it.

![Executive Overview dashboard showing KPI cards, monthly sales and profit trend, and sales by region, category and segment](screenshots/Dashboard1.png)

## Key findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | **Heavy discounting causes the losses.** | Orders discounted more than 20% made **–$135K profit (–37% margin)**. Undiscounted orders earned a 30% margin. |
| 2 | **Furniture sells but barely profits.** | $742K in sales at a **2.5% margin**, compared with about 17% for Technology and Office Supplies. Tables (–$17.7K) and Bookcases (–$3.5K) lose money. |
| 3 | **Central is the weakest region.** | **7.9% margin**, about half of West's 14.9%, even though Central's sales are third-highest. |
| 4 | **Revenue is concentrated.** | The top 20% of the 793 customers account for **48% of sales**. |
| 5 | **Technology leads.** | Highest sales ($836K) and highest margin (17.4%) of any category. |

## Recommendations

| Finding | Recommendation |
|---------|----------------|
| Deep discounts lose money | Cap discounts at 20% unless an exception is approved, and review where Central and Furniture discounts come from |
| Furniture margins are weak | Reprice or renegotiate supplier costs for Tables and Bookcases, or stop selling the loss-making items |
| Central underperforms | Compare Central's discounting and product mix with West's, then copy what works in West |
| Revenue is concentrated | Start a loyalty and retention programme for the top 20% of customers |
| Technology performs well | Put more inventory and promotion behind Technology |

## Business problem

A nationwide office-supply retailer had only static reports, so management couldn't easily see sales trends, profitable products, high-value customers or regional performance. This project gives them one interactive view for making data-driven decisions.

| Stakeholder | What they need from it |
|-------------|------------------------|
| CEO | Overall company performance |
| Sales Manager | Regional sales performance |
| Product Manager | Product profitability |
| Operations Manager | Returns and shipping performance |

## Dashboards

### 1. Executive Overview
KPI cards (Total Sales, Profit, Profit Margin, Orders, Average Order Value), a monthly sales and profit trend, a geographic sales map, and sales by region, category and segment. You can filter by year and region.

### 2. Product Performance
Top and bottom 10 products, a sales vs. profit scatter plot, a category heatmap and a product treemap.

![Product Performance dashboard](screenshots/Dashboard2.png)

### 3. Customer & Regional Performance
Top customers, sales by regional manager, segment analysis, shipping-mode analysis, returns analysis and a regional performance map.

![Customer and Regional Performance dashboard](screenshots/Dashboard3.png)

### Tableau Story
A four-page guided presentation: **Executive Summary → Product Analysis → Regional Analysis → Recommendations**.

<details>
<summary>Show story screenshots</summary>

![Story page 1: Executive Summary](screenshots/Story1.png)
![Story page 2: Product Analysis](screenshots/Story2.png)
![Story page 3: Regional Analysis](screenshots/Story3.png)
![Story page 4: Executive Recommendations](screenshots/Story4.png)

</details>

## Data

The project uses the **Sample Superstore** dataset, which has three related tables:

- **Orders:** the transaction table (order, customer, product, geography, sales, quantity, discount, profit)
- **Returns:** returned orders, joined on Order ID to measure how returns affect profit
- **People:** maps each region to its regional manager

**Preparation:** I checked data types and number formats, removed fields not used in the analysis, and set currency and percentage formatting.

**Calculated fields**

| Field | Purpose |
|-------|---------|
| Profit Margin | `SUM([Profit]) / SUM([Sales])` |
| Average Order Value | Sales per distinct order |
| Return Status | Flags returned orders |
| Returned Profit | Profit tied to returned orders |

## How to view it

1. Download [`workbook/Executive Dashboard.twbx`](workbook/Executive%20Dashboard.twbx).
2. Open it in [Tableau Public](https://public.tableau.com/app/discover) (free) or Tableau Desktop.
3. Use the year and region filters, click charts to cross-filter, then open the Story tab for the guided presentation.

## Repository structure

```
.
├── README.md
├── workbook/
│   └── Executive Dashboard.twbx    # Tableau packaged workbook
├── dataset/
│   └── Sample-Superstore.xls       # Orders, Returns, People
└── screenshots/                    # Dashboard and story images
```

## Skills demonstrated

**Tableau:** dashboard design, KPI cards, calculated fields, interactive filters and dashboard actions, maps, heatmaps, scatter plots, treemaps, Story
**Analysis:** relationship modelling across three tables, profitability and discount analysis, customer concentration, regional comparison
**Business:** turning findings into specific recommendations for each stakeholder

## Future improvements

- Publish to Tableau Public for a link that works without downloading
- Connect to a SQL database with scheduled refreshes
- Add sales forecasting

---

**Ammar Fahmi**: feedback welcome. Open an issue or reach out on [LinkedIn](https://www.linkedin.com/in/ammar-fahmi).
