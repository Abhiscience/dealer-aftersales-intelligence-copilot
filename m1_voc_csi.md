# Module 1: VOC to CSI/NPS Projection

## Objective
Use customer voice, complaint themes, visit history, and service experience signals to estimate CSI/NPS risk and identify likely retention risk.

## Business Meaning
This module helps identify customers who are likely to give poor feedback, not return for service, or require proactive intervention.

## Inputs
- customer_id
- job_card_id
- billing_date
- model_name
- sale_date
- last_service_date
- service_advisor_name
- promised_delivery_datetime
- actual_delivery_datetime
- repeat_visit_flag
- feedback_text
- complaint_category
- previous_psf_score
- previous_psf_complaint_status
- previous_csi_score
- previous_nps_score
- service_type
- net_billed_value
- upsell_declined_flag

## Output
- customer_id
- job_card_id
- csi_risk_level
- nps_risk_level
- sentiment_label
- dissatisfaction_driver
- retention_risk_level
- recommended_action
- explanation

## Rule Logic
- High CSI risk if feedback_text contains strong negative themes, previous CSI/NPS is low, or TAT miss is significant.
- Medium CSI risk if complaint exists but prior history is mixed and delay is moderate.
- High retention risk if vehicle is due for repeat service, prior complaints exist, last experience was weak, and customer has not returned in expected interval.
- If repeat_visit_flag is true and complaint_category repeats, increase risk level.
- If upsell was declined together with complaint or delay, mark likely trust/experience issue.

## Example Thresholds
- High delay = actual_delivery_datetime exceeds promised_delivery_datetime by more than 2 hours
- Low previous psf = below 6/10
- Low previous CSI = below 7/10
- Low previous NPS = below 8/10
- High retention risk = no return within expected interval + low previous CSI + low previous NPS+negative complaint+open status last psf complain

## Assumptions
- Feedback text may be noisy and should be normalized before analysis.
- Sentiment may be rule-based first, LLM-assisted later.
- Thresholds should be configurable.

## Edge Cases
- Missing previous CSI/NPS
- No feedback text available
- First-time customer with no history

## Required Explainability
Every output must state why the customer was flagged, for example:
“High retention risk because prior CSI was 6, complaint mentions delay, and customer has not returned for 9 months.”

## Interview Explanation
This module predicts service-experience risk using customer voice, prior service history, and operational misses. It is not just sentiment analysis; it ties workshop behavior to likely customer response.
