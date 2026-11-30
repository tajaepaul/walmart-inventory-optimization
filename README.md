# Walmart Inventory Optimization with Excel

I built an Excel model to decide which of 10 grocery products at one Walmart store should receive safety stock under a $1,000 budget. The model uses historical sales to simulate replenishment and compares how different inventory policies affect unmet demand.

![Excel results comparing the baseline and budget inventory policies](walmart_inventory_results.png)

## Key finding

Excel Solver selected **three products** for safety stock at a modeled cost of **$546**. In the final four weeks, the allocation reduced simulated lost sales from **161 to 114 units**, a **29% reduction** compared with the baseline. The model left **$454** of the budget unallocated.

| Metric | Baseline | Budget policy |
|---|---:|---:|
| Simulated units lost, weeks 5–8 | 161 | 114 |
| Products with safety stock | 0 | 3 |
| Safety-stock allocation cost | $0 | $546 |

## How the model works

1. **Selected products.** I filtered the Walmart M5 sales data to the `CA_1` store and `FOODS_3` department. I chose the 10 highest-volume products that recorded sales in at least 48 of the 52 training weeks.
2. **Set inventory targets.** I used average weekly sales to set baseline targets and weekly sales variability to calculate safety stock. The model assumes weekly inventory reviews and a one-week replenishment lead time.
3. **Simulated replenishment.** I compared a baseline without safety stock with a policy that buffered all 10 products over eight weeks. The full buffer raised the simulated fill rate from **98.78% to 100%**, while average weekly ending inventory increased from **633.4 to 1,733.1 units** across the 10 products.
4. **Allocated the budget.** I used Excel Solver with a binary decision for each product. Solver used weeks 1–4 to maximize the number of simulated lost sales prevented within the $1,000 limit. I then evaluated the selected allocation against later demand in weeks 5–8.

## Data and assumptions

The project uses historical daily unit sales and calendar data from the [Walmart M5 Forecasting dataset](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data). Recorded sales serve as a proxy for demand. The **$2 unit cost**, **$1,000 safety-stock budget**, and **one-week lead time** are model assumptions. The budget applies to extra safety stock, and the results are simulated.

## Open and run the workbook

1. Download [walmart_inventory_model.xlsx](walmart_inventory_model.xlsx) and open it in desktop Excel.
2. Download `sales_train_evaluation.csv` and `calendar.csv` from Kaggle. The workbook's two source tabs are empty for upload.
3. Paste `sales_train_evaluation.csv`, including its headers, into cell **A1** on **Raw Sales**.
4. Paste `calendar.csv`, including its headers, into cell **A1** on **Calendar**.
5. Open **Results** to view the recalculated analysis. To test a different budget, open **Budget Model**, change the budget, and re-run Excel Solver.

## Excel skills demonstrated

Dynamic array formulas, weekly demand aggregation, safety-stock modeling, inventory simulation, binary optimization with Solver, and validation on later demand.
