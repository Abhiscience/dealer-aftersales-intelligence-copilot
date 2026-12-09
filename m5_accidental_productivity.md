# Module 5: Accidental Job Productivity and Bay Utilization

## Objective
Measure bodyshop or accidental repair productivity by job cycle time, bay utilization, and throughput efficiency.

## Business Meaning
This module identifies where accidental repair operations are losing productivity, delaying delivery, or underutilizing bays and technicians.

## Inputs
- job_card_id
- accidental_job_flag
- bay_id
- bay_count
- vehicles_completed_count
- technician_name
- job_card_open_datetime
- billing_datetime
- stage_in_datetime
- stage_out_datetime
- actual_delivery_datetime
- estimated_labor_hours
- actual_labor_hours
- parts_wait_flag
- approval_wait_flag
- rework_flag

## Output
- job_card_id
- tat_hours
- vehicles_per_bay
- bay_utilization_status
- productivity_gap
- bottleneck_flag
- likely_loss_reason
- explanation

## Rule Logic
- Tat hours (cycle time) = actual_delivery_datetime minus job_card_open_datetime.
- Active labor time = stage_out_datetime minus stage_in_datetime.
- Productivity gap = estimated_labor_hours minus actual_labor_hours or mismatch against expected throughput.
- Bay Productivity (vehicles_per_bay) = vehicles_completed_count divided by bay_count, aggregated per month per outlet.
- Flag delays where waiting time dominates active labor time.
- Flag low bay utilization when bay occupancy is high but output is low.
- If rework_flag is true, increase severity.
- If parts_wait_flag or approval_wait_flag is true, classify likely loss reason accordingly.

## Example Thresholds
- Red TAT delay = total tat_hours (cycle time) exceeds estimate by more than 20%
- Low bay utilization = bay occupied but active work ratio below 50%
- Severe productivity gap = actual effective output materially below expected hours
- Bodyshop Productivity = low if no of vehicles per Bay is less than 10

## Assumptions
- Bodyshop timestamps are available and reasonably accurate.
- Waiting and active work may require approximation if raw event logs are incomplete.
- Thresholds should be configurable by job type.

## Edge Cases
- Job paused due to insurance approval
- Multi-bay or multi-tech jobs
- Reopened job cards

## Required Explainability
Example:
“Low productivity because bay was occupied for 18 hours, but active labor time was only 6.5 hours, with parts wait flagged.”

## Interview Explanation
This module separates actual working time from waiting and delay time in accidental repair. It helps identify hidden productivity loss inside bodyshop operations.
