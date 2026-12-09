# Module 3: Bill vs Demand Gap

## Objective
Compare what the job required versus what was finally billed, and detect revenue leakage.

## Business Meaning
This module finds missed billing opportunities and incomplete conversion from workshop demand to actual revenue.

## Inputs
- job_card_id
- customer_id
- normalized_repair_key
- demand_description
- demand_quantity
- billed_quantity
- demand_estimated_value
- net_billed_value
- repair_category
- service_advisor_name
- technician_name

## Output
- job_card_id
- normalized_repair_key
- demand_quantity
- billed_quantity
- leakage_quantity
- demand_estimated_value
- net_billed_value
- leakage_amount
- leakage_flag
- explanation

## Rule Logic
- Match demand and billed records by job_card_id + normalized_repair_key.
- Compute leakage_quantity = demand_quantity - billed_quantity.
- Compute leakage_amount = demand_estimated_value - net_billed_value.
- If billed_quantity < demand_quantity, flag leakage.
- Summarize leakage by repair_category, service advisor, technician, and period.
- Highlight repeated leakage patterns across same category or person.

## Example Thresholds
- Minor leakage = leakage_amount below 200
- Medium leakage = 200 to 800
- Major leakage = above 800
- Chronic category leakage = same repair category shows leakage in more than 10% of jobs

## Assumptions
- Demand file and billed file use compatible repair naming or need normalization.
- Amount fields may need currency cleanup.
- Thresholds should be configurable.

## Edge Cases
- Repair item naming mismatch
- Duplicate billed entries
- Partial billing with bundled lines

## Required Explainability
Example:
“Leakage flagged because wheel alignment was demanded with quantity 1 but billed quantity is 0.”

## Interview Explanation
This module identifies revenue leakage between technical demand and final billing. It is one of the clearest business-value modules because it directly points to lost revenue.
