# Module 4: Parts Stock Intelligence

## Objective
Classify parts into dead stock, slow moving, fast moving, and under-ordered using stock and movement patterns.

## Business Meaning
This module reduces inventory waste and improves parts availability by showing where stock is idle or where demand is not being supported by supply.

## Inputs
- part_number
- part_description
- current_stock_qty
- last_order_date
- last_issue_date
- monthly_issue_qty
- monthly_billing_qty
- demand_count
- vehicle_population_relevance
- reorder_level
- lead_time_days

## Output
- part_number
- stock_movement_class
- stock_risk_level
- suggested_action
- movement_score
- explanation

## Rule Logic
- Dead stock = no issue or billing movement for more than configured months.
- Slow moving = low average monthly issue quantity over configured period.
- Fast moving = high average monthly issue quantity over configured period.
- Under-ordered = demand_count suggests expected need, but stock or issue quantity repeatedly falls short.
- Excess stock = current stock is well above movement trend and reorder need.
- Add vehicle population relevance to prioritize important parts even if current movement is low.

## Example Thresholds
- Dead stock = no movement for more than 6 months
- Slow moving = average monthly issue between 0 and 2
- Fast moving = average monthly issue above 5
- Under-ordered = demand_count exceeds available support for 2 consecutive months

## Assumptions
- Monthly movement history is available or can be derived.
- Demand can be approximated from repair frequency if direct demand data is weak.
- Thresholds vary by part family and should be configurable.

## Edge Cases
- Newly introduced part with no history
- Seasonal part demand
- High-value part with low frequency but strategic importance

## Required Explainability
Example:
“Dead stock because last issue date was 8.4 months ago and movement threshold is 6 months.”

## Interview Explanation
This module turns inventory data into decisions. It helps distinguish between dead stock, low-velocity stock, and strategically important low-frequency parts.
