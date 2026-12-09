# Dealer Aftersales Intelligence Copilot

A portfolio-grade, AI-assisted analytics platform for automotive dealer aftersales operations.

This repository is designed to detect revenue leakage, process inefficiency, customer dissatisfaction risk, parts inventory issues, and accidental repair productivity loss from real-world dealer operational data.

The project is built from the perspective of an aftersales operator using AI-assisted engineering — not as a generic AI demo, but as a practical business intelligence system grounded in actual dealer workflows.

---

## Why this project exists

Dealer aftersales operations often suffer from hidden leakage across multiple stages of the service lifecycle.

Examples include:
- demanded repairs that never convert to billing
- poor workshop turnaround time
- dissatisfaction visible only after the customer score is submitted
- parts ordered but not moving
- accidental repair jobs consuming time without enough billing throughput

Most reports only show end results.  
This project is designed to identify the **operational causes** behind those results and make them explainable.

---

## Project objective

Build a unified dealer aftersales intelligence system that can ingest messy operational inputs from different formats and analyze them through five business modules:

1. **CSI / NPS Projection from VOC**
2. **TAT and Service Mix Gap Analysis**
3. **Bill vs Demand Gap Analysis**
4. **Parts Stock Health Analysis**
5. **Accidental Job Productivity Analysis**

The long-term goal is one integrated platform where all modules share a common ingestion and normalization layer.

---

## What the system does

### 1. CSI / NPS Projection from VOC
This module analyzes customer comments, feedback call transcripts, complaint notes, or VOC text and predicts the likely customer rating, CSI score direction, or dissatisfaction risk.

It also highlights probable complaint drivers before the final score is submitted.

### 2. TAT and Service Mix Gap Analysis
This module reviews workshop reporting and service process flow data to understand where delays, misses, or poor service patterns are appearing.

It helps identify service categories or operational gaps that may later affect customer retention or workshop performance.

### 3. Bill vs Demand Gap Analysis
This module compares demanded or recommended repairs against final billed repairs.

Its purpose is to reveal revenue leakage where service advisors or workshops capture customer demand but fail to convert it into billed work.

### 4. Parts Stock Health Analysis
This module evaluates parts ordering, stock, and movement against actual billing or demand trends.

It classifies parts into:
- dead stock
- slow-moving stock
- fast-moving stock
- high-demand but under-ordered parts

### 5. Accidental Job Productivity Analysis
This module measures bodyshop or accidental repair productivity using job card opening date, billing date, number of bays, throughput, and billing value.

It estimates turnaround inefficiencies, bay productivity loss, and possible operational bottlenecks.

---

## Core design philosophy

This project follows a **rules-first, AI-second** approach.

That means:
- explicit business logic is preferred wherever possible
- AI is used where it adds real value, such as text understanding, OCR support, schema interpretation, or flexible extraction
- outputs must remain explainable to a business user
- thresholds, benchmarks, and assumptions should stay configurable

The system should help answer questions such as:
- Where is revenue leaking?
- Which parts are unhealthy in stock?
- What is causing poor TAT?
- Which customer is likely to submit a poor score?
- Where is accidental repair productivity being lost?

---

## Input flexibility

Dealer data is rarely clean or standardized.

This platform is intended to work toward handling:
- Excel files
- CSV files
- PDF reports
- image-based files or screenshots
- inconsistent files with different column names
- user inputs in multiple practical dealership reporting formats

To support this, the platform includes a shared ingestion and normalization layer that maps inconsistent input into a standard schema before module-level analysis.

---

## Architecture overview

```text
dealer-aftersales-copilot/
├── AGENTS.md
├── README.md
├── config/
│   └── rules.yaml
├── docs/
│   ├── use-cases.md
│   ├── build-plan.md
│   ├── common-schema.md
│   ├── architecture.md
│   └── understanding/
├── data/
│   ├── sample_excel/
│   ├── sample_pdf/
│   ├── sample_images/
│   └── normalized/
├── app/
├── src/
│   ├── ingestion/
│   ├── modules/
│   ├── llm/
│   └── utils/
└── tests/
```

---

## Build scope

This repository is a **full 5-module implementation**, not a single-module showcase.

All five modules are part of the intended final product:
- VOC to CSI / NPS projection
- TAT and service mix gap analysis
- Bill vs Demand gap analysis
- Parts stock health analysis
- Accidental job productivity analysis

Module-by-module delivery is acceptable, but the implementation goal is one connected platform across all five use cases.

---

## Build sequence

The recommended implementation order is:

1. Create project structure
2. Define the common schema
3. Build ingestion and normalization
4. Add Excel / CSV support
5. Add PDF / image extraction support where needed
6. Build Module 3: Bill vs Demand Gap
7. Build Module 4: Parts Stock Health
8. Build Module 5: Accidental Job Productivity
9. Build Module 2: TAT and Service Mix Gap
10. Build Module 1: CSI / NPS Projection
11. Build lightweight dashboard / UI integration

This order is intentional.

It begins with modules that are highly explainable and strongly rule-based, then gradually adds more AI-heavy components such as VOC analysis.

---

## Technical direction

Planned stack:
- **Python** for implementation
- **Pandas** for tabular data processing
- **LLM/OpenRouter support** for text understanding and flexible extraction tasks
- **OCR/PDF extraction tools** for non-tabular inputs
- **Streamlit** for simple demo UI
- **Markdown documentation** for explanation and learning support

The implementation should stay simple, modular, readable, and easy to explain.

---

## Documentation approach

Every meaningful implementation should create two outputs:

1. working code
2. a separate explanation document

Each code module must have a matching explanation file under:

```text
docs/understanding/
```

Example:

```text
src/modules/bill_demand_gap.py
docs/understanding/bill_demand_gap.md
```

Each explanation file should cover:
- business problem
- input schema
- output schema
- logic flow
- function-by-function explanation
- assumptions
- edge cases
- example
- test guidance
- interview explanation
- concepts the project owner should understand

This ensures the repository is both a portfolio project and a structured learning asset.

---

## Who this project is for

This repository is especially useful for:
- aftersales leaders moving into AI-enabled strategy or digital roles
- automotive domain experts building technical credibility
- recruiters evaluating practical AI use in operations
- dealer or OEM stakeholders looking for explainable analytics instead of black-box automation

---

## Positioning

This project is built from the point of view of an aftersales operator, not a pure software engineer.

Its value comes from:
- real dealer operating logic
- explainable business rules
- modular leakage analysis
- practical AI usage where it adds measurable value
- strong interview defensibility because the business reasoning is explicit

---

## Current status

This repository is being implemented as a complete 5-module dealer aftersales intelligence platform.

Implementation includes:
- shared architecture and planning
- common schema definition
- ingestion layer
- five business modules
- explanation-first documentation
- later-stage UI integration

The delivery is phased, but the implementation scope covers all five modules.

---

## Immediate next deliverables

- `docs/use-cases.md`
- `docs/build-plan.md`
- `docs/common-schema.md`
- ingestion layer
- normalization logic
- Module 3: Bill vs Demand Gap
- Module 4: Parts Stock Health
- Module 5: Accidental Job Productivity
- Module 2: TAT and Service Mix Gap
- Module 1: CSI / NPS Projection

---

## How to use this repository

Initial usage direction:

1. Prepare sample dealership data files in supported formats
2. Ingest and normalize the files
3. Run the relevant module on normalized data
4. Review the module outputs
5. Read the explanation document for business and technical interpretation

Detailed run instructions can be added module by module as implementation progresses.

---

## Notes

This repository is intended to evolve gradually.

Thresholds, business logic, dealer benchmarks, movement standards, TAT assumptions, and customer scoring logic should remain configurable so the platform can adapt to different networks, brands, and operating models.
