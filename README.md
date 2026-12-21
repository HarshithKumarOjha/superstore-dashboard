<div align="center">

# ðŸŒ Global Superstore â€” Sales Analytics & Dashboard

**SQL-powered sales analysis and a zero-dependency interactive HTML dashboard, built with Python, pandas and SQLite.**

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-in--memory-003B57?logo=sqlite&logoColor=white)
![HTML](https://img.shields.io/badge/Dashboard-HTML%20%2B%20SVG-E34F26?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## âœ¨ Highlights

| ðŸ’° Total Sales | ðŸ“ˆ Total Profit | ðŸ§¾ Unique Orders | ðŸŒ Coverage |
|:---:|:---:|:---:|:---:|
| **$12.64M** | **$1.47M** | **25,035** | **147 countries Â· 7 markets** |

> Dataset spans **2011 â€“ 2014** with **51,290** order line records.

- ðŸ”Ž **7 SQL exercises** â€“ filtering, sorting, `GROUP BY` and `HAVING` aggregations
- ðŸ“Š **Interactive dashboard** â€“ KPIs, monthly trend, region, category and top-product charts
- ðŸŽ›ï¸ **Live filters** â€“ Region, Category and Customer Segment update every metric instantly
- ðŸ“¦ **Self-contained** â€“ the dashboard is a single HTML file; no server, no JS libraries

---

## ðŸ“ Project Structure

```text
.
â”œâ”€â”€ Global_Superstore2.csv   # Raw dataset (cp1252 encoded)
â”œâ”€â”€ analysis.py              # SQL exercises run against an in-memory SQLite DB
â”œâ”€â”€ dashboard.py             # Generates the interactive dashboard
â”œâ”€â”€ dashboard.html           # Generated output â€“ open in any browser
â””â”€â”€ README.md
```

---

## ðŸš€ Quick Start

```bash
# 1. Clone the repo
git clone <your-repo-url>
cd <your-repo-folder>

# 2. Install the only dependency
pip install pandas

# 3. Run the SQL analysis
python analysis.py

# 4. Build the dashboard, then open dashboard.html in your browser
python dashboard.py
```

---

## ðŸ§  SQL Analysis (`analysis.py`)

The CSV is loaded with pandas into an **in-memory SQLite** table named `sales`, then each query result is printed as a table.

| # | Exercise | SQL concepts |
|---|---|---|
| 1 | First 10 profitable sales | `WHERE`, `LIMIT` |
| 2 | 10 most loss-making sales | `ORDER BY ... ASC` |
| 3 | Categories with total profit > 10,000 | `GROUP BY`, `HAVING SUM()` |
| 4 | Sales with discounts above 20% | `WHERE` on numeric field |
| 5 | Products with negative total profit | `HAVING SUM() < 0` |
| 6 | Regions with sales above 100,000 | `SUM()` aggregation |
| 7 | Categories with average profit > 100 | `HAVING AVG()` |

<details>
<summary><b>Example query</b></summary>

```sql
SELECT Category, SUM(Profit) AS TotalProfit
FROM sales
GROUP BY Category
HAVING SUM(Profit) > 10000
ORDER BY TotalProfit DESC;
```

| Category | Total Profit |
|---|---:|
| Technology | 663,778.73 |
| Office Supplies | 518,473.83 |
| Furniture | 285,204.72 |

</details>

---

## ðŸ“Š Interactive Dashboard (`dashboard.py`)

`dashboard.py` aggregates the data with pandas, embeds it as JSON and writes a polished, responsive **`dashboard.html`**.

**What's inside**

- ðŸ§® **KPI cards** â€“ Total sales, Total profit, Unique orders, Records
- ðŸ“ˆ **Monthly sales** â€“ SVG trend line
- ðŸ—ºï¸ **Sales by region** â€“ ranked bars
- ðŸ—‚ï¸ **Profit by category** â€“ ranked bars
- ðŸ† **Top 10 products by profit**
- ðŸŽ›ï¸ **Filters** â€“ Region Â· Category Â· Customer Segment

> ðŸ’¡ Add a screenshot: save it as `assets/dashboard.png` and uncomment the line below.
<!-- ![Dashboard preview](assets/dashboard.png) -->

---

## ðŸ—ƒï¸ Dataset

**Global Superstore** â€“ retail orders across worldwide markets. Key columns:

`Order ID` Â· `Order Date` Â· `Ship Mode` Â· `Customer Name` Â· `Segment` Â· `Country` Â· `Market` Â· `Region` Â· `Category` Â· `Sub-Category` Â· `Product Name` Â· `Sales` Â· `Quantity` Â· `Discount` Â· `Profit` Â· `Shipping Cost` Â· `Order Priority`

> âš ï¸ The file is **cp1252** encoded â€“ always read it with `encoding="cp1252"`.

---

## ðŸ› ï¸ Tech Stack

| Tool | Purpose |
|---|---|
| **Python** | Scripting |
| **pandas** | Loading, cleaning, aggregation |
| **SQLite** (`sqlite3`) | SQL queries on an in-memory DB |
| **HTML / CSS / SVG / JS** | Dependency-free interactive dashboard |

---

## ðŸ”® Roadmap

- [ ] Year-over-year growth & profit margin KPIs
- [ ] Market / country drill-down map
- [ ] Shipping-mode and discount impact analysis
- [ ] Export filtered views to CSV

---

<div align="center">

**Made with â¤ï¸ by Harshit Kumar**

â­ If you found this useful, consider giving the repo a star!

</div>
