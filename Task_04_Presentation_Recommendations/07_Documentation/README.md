# Management Recommendation Analysis \| Task 04

**SWYNEX Technologies --- Data Analytics Internship**\
**Prepared by:** Nikhil Pentapalli\
**Analysis period:** January--May 2026

![Excel](https://img.shields.io/badge/Microsoft-Excel-217346) ![Power Query](https://img.shields.io/badge/Power-Query-217346) ![Business Analytics](https://img.shields.io/badge/Business-Analytics-183B5B)

## Project overview

This project translates transactional sales data into actionable management recommendations using data cleaning, financial KPI analysis, what-if modelling and weighted decision scoring. Three independent scenarios evaluate opportunities to improve gross profit and operational performance.

## Business objectives

-   Establish a reliable financial and operational baseline.
-   Identify cost, return and product profitability improvement opportunities.
-   Quantify conservative, expected and optimistic scenarios.
-   Prioritize recommendations using financial impact, feasibility, risk and implementation timeline.
-   Communicate findings through dashboards and a management presentation.

## Tools and methodology

  ----------------------------------------------------------------------------------------------------------------------
  Tool                                Application
  ----------------------------------- ----------------------------------------------------------------------------------
  Microsoft Excel                     Financial modelling, formulas, validation, charts and dashboards

  Power Query                         Data cleaning, transformation and preparation

  Power BI                            Business intelligence and earlier analytical insights in the internship workflow

  PowerPoint                          Executive presentation and recommendations
  ----------------------------------------------------------------------------------------------------------------------

The workflow progresses from raw data to cleaned data, baseline KPIs, business findings, scenario assumptions, independent financial models, recommendation ranking and quality assurance.

## Data preparation

  Metric                                 Result
  ------------------------------------ --------
  Raw records                               525
  Cleaned records                           483
  Excluded records                           42
  Data retention                            92%
  Duplicate order IDs after cleaning          0

Power Query transformations included duplicate removal, text trimming and cleaning, standardization, filtering, data type conversion and calculated columns for sales, costs, gross profit, profit margin and transaction indicators.

## Baseline performance

  KPI                                Baseline
  --------------------------- ---------------
  Net sales                     699,180.00 MU
  Total cost                    454,517.12 MU
  Gross profit                  244,662.88 MU
  Gross profit margin                  34.99%
  Total transactions                      483
  Returned transactions                    39
  Non-returned transactions               444
  Return rate                           8.07%

MU denotes monetary units; no specific currency is assumed.

## Key business findings

-   Product costs account for 65.01% of net sales.
-   Returns represent 8.07% of transactions and reduce recognized sales.
-   Home has the highest category gross profit (68,606.18 MU) and margin (36.02%).
-   Office has the lowest category margin (33.91%).
-   South has the lowest regional net sales (approximately 142.40K MU).
-   Monthly sales peaked in March and declined in April.

## Scenario assumptions

  Recommendation               Conservative   Expected   Optimistic
  -------------------------- -------------- ---------- ------------
  Cost optimization                      2%         5%           8%
  Return reduction                      10%        20%          30%
  Product mix optimization               5%        10%          15%

A scenario selector dynamically updates active assumptions. Cost optimization holds sales constant; return reduction recovers a proportion of existing returns and their associated sales and costs; product mix shifts a share of Office sales to Home while holding total sales and category margins constant.

## Expected scenario results

  --------------------------------------------------------------------------------------------------------------------------
  Recommendation               Additional gross profit (MU)   Projected gross profit (MU)   Profit growth   Projected margin
  -------------------------- ------------------------------ ----------------------------- --------------- ------------------
  Cost optimization                               22,725.86                    267,388.74           9.29%             38.24%

  Return reduction                                 4,113.44                    248,776.32           1.68%             35.02%

  Product mix optimization                           364.61                    245,027.49           0.15%             35.04%
  --------------------------------------------------------------------------------------------------------------------------

### Cost optimization

A 5% reduction in baseline costs projects total costs of 431,791.26 MU and a gross profit margin improvement of 3.25 percentage points. Supplier quality and service levels should be monitored.

### Return reduction

A 20% relative reduction in existing returns projects 7.80 recovered transactions, 11,158.00 MU in recovered sales, 7,044.56 MU in associated costs and a return rate of 6.46%. Fractional transactions represent modelled expectations, not actual order counts.

### Product mix optimization

Reallocating 10% of Office sales (17,242.00 MU) to Home projects an additional 364.61 MU in gross profit without increasing total sales. Demand and inventory availability may constrain implementation.

## Recommendation ranking

The weighted score uses a five-point scale normalized to 100, with weights of 50% for financial impact, 25% for feasibility, 15% for risk and 10% for timeline.

  -----------------------------------------------------------------------------------------------------------------
            Rank Recommendation               Weighted score Final priority   Proposed team           Timeline
  -------------- -------------------------- ---------------- ---------------- ----------------------- -------------
               1 Cost optimization                    87/100 High             Procurement & Finance   30--60 days

               2 Return reduction                     70/100 Medium           Quality & Operations    60--90 days

               3 Product mix optimization             60/100 Medium           Sales & Marketing       60--90 days
  -----------------------------------------------------------------------------------------------------------------

**Executive recommendation:** Prioritize cost optimization through procurement review and supplier negotiations, followed by return reduction and product mix improvements.

## Data validation and quality assurance

The workbook validation dashboard reports 28 of 28 checks passed under the Expected scenario, covering record counts, data quality, baseline financial KPIs, transaction metrics, reconciliation and scenario calculations.

  --------------------------------------------------------------------------------------------------------------------------
  Functional test                     Observed result
  ----------------------------------- --------------------------------------------------------------------------------------
  T01 --- Normal input                Expected scenario correctly populated active assumptions of 5%, 20% and 10%.

  T02 --- Missing input               Updated input worksheet displays blank active inputs and a warning rather than #N/A.

  T03 --- Constraint violation        Excel displayed a Stop alert when 120% was entered.
  --------------------------------------------------------------------------------------------------------------------------

Final functional sign-off requires confirming that dependent projections remain suppressed during T02 and that original values are restored after cancelling T03. Refer to the final validation CSV and evidence for confirmed status.

## Repository structure

Suggested layout (adjust filenames to match the final uploaded deliverables):

``` text
Task_04/
├── README.md
├── Scenario_Impact_Analysis.xlsx
├── Management_Recommendation_Analysis.pptx
├── Task_04_Validation.csv
└── Evidence/
    ├── T01_Normal_Input.webp
    ├── T02_Missing_Input(1).webp
    └── T03_Constraint_Violation.webp
```

## How to use the workbook

1.  Open the Excel workbook and refresh Power Query if the source data is available.
2.  Review the baseline KPIs and business findings.
3.  Open `Scenario_Inputs` and choose Conservative, Expected or Optimistic in E10.
4.  Review `Cost_Optimization`, `Return_Reduction` and `Product_Mix`.
5.  Compare recommendations in `Impact_Ranking` and review the management dashboard.
6.  Review the `Validation` worksheet and restore the Expected scenario before saving.

## Assumptions and limitations

-   All projected benefits are scenario estimates, not realized financial outcomes.
-   Recommendations are evaluated independently; their benefits should not be added without modelling interactions.
-   Implementation expenses are excluded from projected benefits.
-   Feasibility ratings, risk scores, responsible teams and timelines are proposed management assumptions.
-   Results depend on the quality and scope of the January--May 2026 dataset.

## Skills demonstrated

Data cleaning · Power Query · Excel financial modelling · KPI analysis · What-if analysis · Business intelligence · Data visualization · Decision scoring · Data validation · Executive reporting

## Conclusion

Under the Expected scenario, cost optimization provides the strongest modelled financial benefit and highest weighted priority. The project demonstrates how structured data analysis can support transparent, measurable management decisions.

## Author

**Nikhil Pentapalli**\
Data Analytics Internship \| SWYNEX Technologies\
Task 04 --- Presentation & Recommendations
