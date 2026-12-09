# Use Cases

This document defines the five business modules of the Dealer Aftersales Intelligence Copilot.

The project is designed as one unified aftersales intelligence platform with a shared ingestion and normalization layer, and five module-specific analysis engines built on top of it.

Each module targets a specific source of dealer operational leakage, customer risk, or productivity loss.

---

## Platform goal

The overall platform should help an aftersales leader answer questions such as:

- Where is revenue leaking?
- Which demanded repairs are not getting billed?
- Which parts are stuck in stock or not ordered in time?
- Which customers are likely to give a poor score?
- Which workshop processes are causing avoidable delay?
- Where is accidental repair productivity being lost?

The system is intended to work with messy operational inputs and convert them into interpretable outputs.

---

## Shared design principle

All five modules should follow the same logic pattern:

1. Accept raw user input in practical dealer formats
2. Normalize the input into a common schema
3. Run module-specific business logic
4. Produce interpretable output for business users
5. Save explanation-ready outputs that are easy to defend in discussion or interviews

The preferred implementation approach is rules-first and AI-second.

That means:
- business rules should be explicit wherever possible
- AI should be used where it clearly adds value, such as text understanding, OCR support, summarization, or flexible field interpretation
- all outputs should remain explainable

---

## Module 1: CSI / NPS Projection from VOC

### Business problem

Customer dissatisfaction is often visible in feedback comments or call notes before it appears in the final CSI or NPS score.

In most real situations, the service team reacts only after the score is already submitted. By then, the loss has already happened.

### Purpose

This module predicts likely customer satisfaction direction from:
- customer comments
- feedback call transcripts
- complaint notes
- VOC text
- follow-up remarks

It should estimate the likely score trend and identify the probable dissatisfaction driver.

### Typical questions it should answer

- Which customer is likely to give a low rating?
- Which comments indicate dissatisfaction risk?
- What is the most probable complaint driver?
- Which cases need intervention before score submission?

### Expected inputs

Examples:
- customer ID
- RO / job card reference
- feedback comment
- call transcript
- complaint category
- service date
- advisor name
- outlet / dealer

### Expected outputs

Examples:
- predicted rating bucket or risk category
- likely dissatisfaction driver
- negative sentiment flags
- intervention priority
- case summary for action

### Value

This module helps dealer teams move from reactive CSI handling to proactive recovery.

---

## Module 2: TAT and Service Mix Gap Analysis

### Business problem

Workshop delay and service execution problems often hide inside daily reporting files.

Dealers may know that turnaround is poor, but not which service types, job stages, or recurring workshop misses are causing it.

### Purpose

This module analyzes TAT patterns and service mix reporting to identify:
- delay-heavy service types
- repetitive bottlenecks
- poor service execution patterns
- misses that can affect retention or customer experience

### Typical questions it should answer

- Which service categories are taking longer than expected?
- Where are recurring delays happening?
- Which workshop activities are affecting throughput?
- What operational misses are showing up repeatedly?

### Expected inputs

Examples:
- job card number
- vehicle number
- service category
- promised delivery time
- actual delivery time
- repair stage timestamps
- workshop daily reporting file
- advisor / technician / bay information

### Expected outputs

Examples:
- delay by service type
- recurring miss categories
- TAT variance
- bottleneck stage
- service mix summary
- priority problem areas

### Value

This module helps identify process issues before they become customer dissatisfaction or retention loss.

---

## Module 3: Bill vs Demand Gap Analysis

### Business problem

A customer may ask for repairs, or the workshop may identify recommended repairs, but the final bill often captures only part of that demand.

This creates a hidden revenue leakage that many dealers do not measure properly.

### Purpose

This module compares:
- demanded repairs
- recommended repairs
- captured repair requirements
against:
- final billed items

It identifies what was requested or needed but did not convert into billing.

### Typical questions it should answer

- Which demanded repairs were not billed?
- What is the billing conversion gap?
- Which repair categories show the highest leakage?
- Which advisor / outlet / period shows repeated misses?

### Expected inputs

Examples:
- job card number
- demanded repair lines
- recommended repair lines
- final invoice lines
- service advisor
- dealer branch
- date
- labor / parts billed values

### Expected outputs

Examples:
- demand vs billed comparison
- unbilled demanded items
- leakage percentage
- leakage value
- category-wise conversion gap
- advisor-wise / outlet-wise exceptions

### Value

This module directly connects customer demand capture to realized workshop revenue.

It is one of the strongest revenue leakage use cases in the project.

---

## Module 4: Parts Stock Health Analysis

### Business problem

Parts operations often suffer from both over-ordering and under-ordering.

Some parts sit for months without movement, while other high-demand parts are not stocked in time, affecting billing and vehicle turnaround.

### Purpose

This module evaluates stock movement and ordering quality using:
- stock records
- parts order history
- billing/consumption history
- demand trends

It should classify parts into business-meaningful stock health categories.

### Typical questions it should answer

- Which parts are dead stock?
- Which parts are slow-moving?
- Which parts are fast-moving?
- Which high-demand parts are being under-ordered?
- Where is inventory money locked without return?

### Expected inputs

Examples:
- part number
- part description
- stock quantity
- stock value
- order date
- last movement date
- billing frequency
- consumption trend
- outlet / warehouse information

### Expected outputs

Examples:
- dead stock list
- slow-moving stock list
- fast-moving stock list
- under-ordered demand-linked parts
- aging buckets
- inventory health summary
- exception flags

### Value

This module connects inventory discipline to both working capital efficiency and revenue capture.

---

## Module 5: Accidental Job Productivity Analysis

### Business problem

In accidental repair or bodyshop work, jobs may remain open too long between job card opening and billing.

This creates lost throughput, poor bay utilization, delayed cash conversion, and lower productivity than the workshop capacity should allow.

### Purpose

This module analyzes accidental jobs using time, bay, and billing signals to estimate:
- turnaround inefficiency
- productivity loss
- underutilized bay capacity
- throughput gaps

### Typical questions it should answer

- How long are accidental jobs taking from opening to billing?
- How much revenue is delayed or lost due to low throughput?
- How many vehicles per bay are moving per month?
- Which outlet or workflow stage is the bottleneck?

### Expected inputs

Examples:
- job card number
- job opening date
- billing date
- job type
- billed amount
- number of bays
- vehicles completed per month
- dealer / outlet name
- stage movement dates if available

### Expected outputs

Examples:
- average TAT
- TAT by billing value band
- bay productivity
- vehicles per bay per month
- estimated productivity loss
- exception outlets / jobs
- bottleneck observations

### Value

This module helps bodyshop or accidental repair leadership understand whether workshop infrastructure is being converted into billed throughput effectively.

---

## Common input challenge

A major platform requirement is that user input may come in many forms, including:
- Excel
- CSV
- PDF
- screenshots
- unstructured exports
- inconsistent dealer report formats

Because of this, all modules depend on a shared ingestion and normalization layer.

That layer should:
- read practical dealer file formats
- map different column names into common fields
- validate required inputs
- create a standard structure that modules can reuse

---

## Module dependency model

The project should be built as one platform, not five unrelated scripts.

Recommended flow:

1. Raw file ingestion
2. Schema normalization
3. Validation
4. Module-specific business logic
5. Output generation
6. Explanation-ready documentation and summaries

Each module should remain independent enough to run separately, but all modules should share the same ingestion philosophy and project conventions.

---

## Prioritized implementation order

The implementation order should be:

1. Shared schema and normalization
2. Excel / CSV ingestion
3. Module 3: Bill vs Demand Gap
4. Module 4: Parts Stock Health
5. Module 5: Accidental Job Productivity
6. Module 2: TAT and Service Mix Gap
7. Module 1: CSI / NPS Projection
8. UI / dashboard integration

This order is intentional:
- it starts with more explainable, rule-based modules
- it builds confidence early
- it postpones the more AI-heavy VOC scoring logic until the platform foundation is stable

---

## Success criteria

The platform should be considered useful only if each module can:

- accept practical dealer input
- produce interpretable business output
- explain why the result was generated
- support configurable thresholds or assumptions
- be documented in a way that the project owner can explain confidently

The project is not only about detecting issues.

It is about making those issues visible, measurable, explainable, and actionable.
