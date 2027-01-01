# Dataset Profile and Findings

## Data scope
Orders: 51,290 rows and 30 original columns, with dates from 2012-01-01 to 2015-12-31.  
Returns: 1,079 rows.  
People: 24 rows.

## KPI snapshot
| KPI | Result |
|---|---:|
| Sales | $12,642,501.91 |
| Profit | $1,467,457.29 |
| Orders | 25,728 |
| Customers | 17,415 |
| Quantity | 178,312 |
| Average order value | $491.39 |
| Profit margin | 11.61% |
| Returned order IDs | 1,079 |
| Return rate (returned order IDs / distinct orders) | 4.19% |

## Findings
- Highest-sales category: Technology ($4,744,557.50).
- Highest-sales region: Western Europe ($1,731,929.67).
- Highest-sales market: Asia Pacific ($4,042,658.27).
- Highest-sales month: 2015-11 ($555,279.03).
- Lowest-profit sub-category: Tables ($-64,083.39).

## Data quality notes
- Exact duplicate rows detected: 0.
- Blank Postal Code values: 41,296. This field is not required for global sales analysis and should not be used as a blanket row-removal condition.
- Returns is at order-level while Orders is line-item-level. Avoid a direct many-to-many relationship on Order ID without a distinct Order dimension.
