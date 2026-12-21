# Week 2 — Sales Data Analysis Using Python

## 📌 Objective
Analyze a real-world sales dataset to identify trends, product performance, and business insights using Python (Pandas, NumPy, Matplotlib) in a Google colab Notebook.

## 🛠️ Tools Used
- Python 3
- Pandas — data loading, cleaning, aggregation
- NumPy — numerical operations
- Matplotlib — visualization
- Gogle colab Notebook — execution environment

## 📂 Dataset
- **File:** `sales_data.csv`
- **Rows:** 1,000
- **Columns:** 14
- **Date range:** 2023-01-01 → 2024-01-01
- **Fields:** Product_ID, Sale_Date, Sales_Rep, Region, Sales_Amount, Quantity_Sold, Product_Category, Unit_Cost, Unit_Price, Customer_Type, Discount, Payment_Method, Sales_Channel, Region_and_Sales_Rep

## 🧹 Data Cleaning Steps
1. Converted `Sale_Date` from `object` to `datetime64`
2. Dropped rows with missing dates or sales (0 dropped — data was clean)
3. Filled categorical missing values with `'Unknown'` (defensive step)
4. Removed duplicate rows (0 removed)
5. Engineered time features: `Year`, `Month`, `MonthName`, `YearMonth`
6. Derived business metric: `Profit = (Unit_Price − Unit_Cost) × Quantity_Sold`
7. Final cleaned shape: **(1000, 19)**

## 📊 Key Findings

### Monthly Sales Trend
- **Peak month:** 2023-01 → **$476,092.36**
- **Lowest full month:** 2023-09 → **$367,837.60**
- *Note:* 2024-01 ($19,328.01) is a **partial month** (only 2 records dated 2024-01-01) and is excluded from the "lowest full month" conclusion.

### Product Category Performance
| Category | Revenue | Share |
|----------|---------|-------|
| Clothing | $1,313,474.36 | 26.17% |
| Furniture | $1,260,517.69 | 25.11% |
| Electronics | $1,243,499.64 | 24.77% |
| Food | $1,201,773.54 | 23.94% |

- **Top category (revenue):** Clothing
- **Top category (units):** Clothing (6,922 units)
- **Top category (profit):** Furniture ($1,779,461.16) — ranks #2 in revenue but #1 in profit

### Regional Performance
| Region | Revenue |
|--------|---------|
| North | $1,369,612.51 |
| East | $1,259,792.93 |
| West | $1,235,608.93 |
| South | $1,154,250.86 |

- **Top region:** North
- **Top region–rep combo:** South-David ($311,416.99)

### Channel & Customer
- **Retail** ($2,560,431.30) slightly leads **Online** ($2,458,833.93)
- **Returning** ($2,513,006.90) ≈ **New** ($2,506,258.30) — near-even split

### Grand Total Verified
All groupings (category, region, channel, customer type) sum to **$5,019,265.23** — confirming no rows lost or double-counted.

## 📈 Visualizations
1. `monthly_sales_trend.png` — line chart with peak annotation
2. `product_category_sales.png` — horizontal bar chart with value labels
3. `sales_by_region.png` — vertical bar chart with value labels

## 🚀 How to Reproduce
1. Open `sales_analysis.ipynb` in Kaggle or Jupyter
2. Ensure `data/sales_data.csv` is in the same directory
3. Run all cells sequentially

## 📁 Files
| File | Description |
|------|-------------|
| `sales_analysis.ipynb` | Full analysis notebook |
| `data/sales_data.csv` | Raw dataset |
| `outputs/sales_data_cleaned.csv` | Cleaned data with derived columns |
| `outputs/*_summary.csv` | Aggregated summary tables |
| `outputs/*.png` | Chart images |

## 👤 Author
fnz78 — Week 2 Task, Data Analysis Internship
