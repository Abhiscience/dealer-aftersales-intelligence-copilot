# Module 2: TAT and Service-Mix Gap Analysis

## Objective
Measure turnaround time gaps across service types and identify where service execution is slower than expected.

## Business Meaning
This module highlights process inefficiencies, service bottlenecks, and delay patterns by job type, advisor, bay, or workshop category.

## Inputs
- job_card_id
- customer_id
- model_name
- service_type
- service_advisor_name
- bay_id
- job_card_open_datetime
- promised_delivery_datetime
- actual_delivery_datetime
- technician_name
- status
- repeat_visit_flag
- complaint_category

## Output
- job_card_id
- service_type
- tat_hours
- delay_hours
- tat_status
- likely_delay_reason
- risk_flag
- explanation

## Rule Logic
- Calculate TAT as actual_delivery_datetime minus job_card_open_datetime.
- Calculate promised gap as actual_delivery_datetime minus promised_delivery_datetime; this result maps to the delay_hours output field.
- Mark TAT miss if actual_delivery_datetime is later than promised_delivery_datetime.
- Group by service_type to compare average TAT by category.
- Flag high-risk services where TAT misses are frequent or severe.
- If repeat_visit_flag is true and TAT miss exists, increase severity.
- Identify likely delay reason from service type, bay load, repeat job, or pending part dependency if available.

## Example Thresholds
- Green = delivered on or before promised time
- Amber = delayed by up to 2 hours
- Red = delayed by more than 2 hours
- Chronic delay pattern = more than 20% of jobs in a category delayed

## Assumptions
- Timestamps are available and standardized.
- Missing timestamps should be flagged rather than guessed.
- Thresholds differ by service type and should be configurable.

## Edge Cases
- Missing promised_delivery_datetime
- Job still open
- Duplicate job entries

## Required Explainability
Example:
“Red TAT miss because general repair job was delivered 3.5 hours after promise time.”

## Interview Explanation
This module converts workshop timestamps into service-quality insight. It doesn’t just measure delay; it shows which service categories consistently fail customer promise windows.
