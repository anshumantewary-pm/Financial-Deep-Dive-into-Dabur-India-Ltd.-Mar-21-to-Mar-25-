# Financial Deep Dive: Dabur India Ltd. (Mar-21 to Mar-25)

An independent analysis of **Dabur India Ltd.**'s financial health over five fiscal years, FY21 to FY25. It covers the balance sheet, the P&L, solvency and coverage ratios, and the weighted average cost of capital (WACC), and ends with strategic recommendations. The repository has two parts: an Excel model with the statements, ratio and WACC calculations and charts, and a written report that explains the results from the shareholder, competitor and industry perspectives.

> Built for academic and educational purposes from publicly available data. This is not investment advice, and it is not affiliated with Dabur India Ltd.

## Dataset

- **Statements:** consolidated balance sheet and P&L for Mar-21 to Mar-25, 12 months each, in ₹ crore
- **Sources (as cited in the report):** Moneycontrol and Prowess. The workbook credits Dion Global Solutions Limited for the statement data.
- **Peer data:** the workbook also includes consolidated balance sheet and P&L sheets for Godrej as a reference. The report does not analyse them.

## Approach

1. **Data collection.** Five years of consolidated statements from secondary financial databases.
2. **Balance sheet and P&L review.** Line-by-line commentary on equity, borrowings, assets, liquidity, revenue, costs and profitability.
3. **Ratio analysis.** Debt-to-equity, equity, debt, capital gearing, proprietary and interest coverage ratios.
4. **Cost of capital:**
   - cost of equity from CAPM (Rf 7%, beta 0.9, market premium 6%)
   - after-tax cost of debt
   - capital-structure weights (E/V, D/V)
   - WACC for each year
5. **Multi-perspective interpretation.** What the results mean for shareholders, competitors and the FMCG industry, followed by recommendations.

## Key Findings (from the report and workbook)

| Metric | Mar-21 | Mar-22 | Mar-23 | Mar-24 | Mar-25 |
|---|---|---|---|---|---|
| Total operating revenues (₹ cr) | 9,546.60 | 10,888.68 | 11,529.89 | 12,404.01 | 12,563.09 |
| Profit for the period (₹ cr) | 1,695.96 | 1,744.10 | 1,702.96 | 1,811.82 | 1,739.87 |
| Total assets (₹ cr) | 10,847.13 | 12,284.53 | 13,654.37 | 15,122.68 | 16,232.28 |
| Debt-to-equity | 0.06 | 0.10 | 0.11 | 0.12 | 0.07 |
| Interest coverage (x) | 67.77 | 59.83 | 29.38 | 20.00 | 14.81 |
| After-tax cost of debt | 5.3% | 3.4% | 6.0% | 8.2% | 17.3% |
| WACC | 11.8% | 11.6% | 11.8% | 12.1% | 12.3% |

- **Conservative capital structure.** Debt-to-equity stayed at 0.06–0.12, and equity and proprietary ratios stayed above 0.65. Debt was only 5–8% of total assets.
- **Revenue growth slowed in FY25.** Net revenue from operations grew 5.7% in FY23 and 7.3% in FY24, but only 1.1% in FY25, while costs grew faster than revenue.
- **Stable but flat profits.** PAT stayed in a narrow range of about ₹1,700–1,850 cr. Dividends of about ₹921–975 cr a year mean roughly 50–55% of profit is paid out.
- **Falling interest coverage.** Coverage dropped from 67.77x to 14.81x as finance costs rose from ₹30.81 cr to ₹163.50 cr, though it stays above the 10x level the report treats as safe.
- **WACC trending up.** WACC moved within 11.6–12.3%. Cost of equity held at 12.4% throughout, so the increase came from a volatile cost of debt, which reached 17.3% after tax in FY25 even though the company cut its borrowing.

## Recommendations (from the report)

- **Optimise debt usage.** Moderate use of low-cost debt could lower WACC and lift shareholder returns.
- **Improve equity returns** through innovation, cost efficiency and market expansion.
- **Watch the interest-rate environment** and lock in long-term borrowing at good rates.
- **Benchmark WACC against FMCG peers.**

## Tools & Tech

- Microsoft Excel (financial statement modelling, ratio analysis, CAPM/WACC, bar, line, pie and waterfall charts)
- Microsoft Word (written report)

## Repository Structure

```
.
├── Dabur India Ltd..xlsx                                                   # Statements, ratios, WACC and charts (+ Godrej reference sheets)
├── FINANCIAL ANALYSIS AND STRATEGIC RECOMMENDATIONS FOR COMPANY DABUR INDIA LTD..docx   # Full written report
└── README.md
```

## How to Open

1. Clone the repository:
   ```bash
   git clone https://github.com/anshumantewary-pm/Financial-Deep-Dive-into-Dabur-India-Ltd.-Mar-21-to-Mar-25-.git
   ```
2. Open the `.docx` report in Microsoft Word (or Google Docs) for the full narrative.
3. Open `Dabur India Ltd..xlsx` in Excel 2016 or later to see the calculations and charts. The sheets are `Dabur BS`, `Dabur P&L`, `Ratios`, `WACC`, `Godrej BS` and `Godrej P&L`.

---

**Author:** Anshuman Tewary · [GitHub](https://github.com/anshumantewary-pm) · [LinkedIn](https://www.linkedin.com/in/tewary-anshuman/)
