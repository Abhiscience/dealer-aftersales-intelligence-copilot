# AGENTS.md

## Project
Build a portfolio-grade project called **Dealer Aftersales Intelligence Copilot**.

This project must showcase real automotive aftersales domain logic using AI-assisted engineering.  
The goal is to create a practical system that detects revenue leakage, service inefficiency, customer dissatisfaction risk, and parts inventory issues from dealer operational data.

The project should be understandable by a non-engineer owner.  
All code must therefore be explainable, modular, and paired with documentation.

---

## Core Objective
Build a unified system that can ingest messy dealer data from multiple formats and run five analysis modules:

1. CSI / NPS projection from VOC or feedback call text
2. TAT and service mix gap analysis
3. Bill vs Demand gap analysis
4. Parts stock health and dead/slow/fast moving stock analysis
5. Accidental job productivity and bay utilization analysis

This is not a toy AI demo.  
It must reflect real dealer operations and business leakage analysis.

---

## Build Principles
- Prefer **simple, readable, production-practical code**
- Prefer **rules-first logic**, then add AI where it clearly improves value
- Keep business logic explicit and easy to defend in interviews
- Assume user input files are messy, inconsistent, and may have different column names
- Normalize input into a common schema before module-level analysis
- Add comments and docstrings where they improve understanding
- Avoid overengineering, unnecessary abstractions, or complex frameworks unless clearly needed

---

## Mandatory Outputs
For every meaningful implementation, create **two outputs**:

1. The actual working code
2. A separate explanation document for learning

Every code module must have a matching explanation file inside:

`docs/understanding/`

Example:
- `src/modules/bill_demand_gap.py`
- `docs/understanding/bill_demand_gap.md`

---

## Explanation Document Rules
Every explanation document must include:

- What business problem this module solves
- Why it matters in dealer aftersales
- Input schema
- Output schema
- Step-by-step logic
- Function-by-function explanation
- Assumptions made
- Edge cases handled
- Sample example
- How to run or test it
- What to say in an interview about it
- What concepts the project owner must understand

Write these explanations in plain English for a business-domain person learning technical implementation.

---

## Recommended Repo Structure
Create and maintain this structure:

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

## Build Order
Follow this implementation order unless explicitly told otherwise:

1. Create project folder structure
2. Create README.md
3. Create docs/use-cases.md
4. Create docs/common-schema.md
5. Build common schema and normalization logic
6. Build Excel/CSV ingestion
7. Build PDF/image extraction support if needed
8. Build Module 3 first: Bill vs Demand gap
9. Build Module 4: Parts stock health
10. Build Module 5: Accidental job productivity
11. Build Module 2: TAT/service mix gap
12. Build Module 1: CSI/NPS projection from VOC
13. Build simple UI/dashboard last

Do not jump randomly between modules without finishing the current one cleanly.

---

## Module Expectations

### Module 1: CSI / NPS Projection
Input may include feedback call text, VOC comments, complaint notes, customer remarks, or internal psf feedback
The module should predict likely customer score/rating and identify likely dissatisfaction drivers.

### Module 2: TAT / Service Mix Gap
Input may include daily workshop reporting, job card movement, service category, and TAT data.  
The module should identify recurring misses, delay points, and service types driving poor retention.

### Module 3: Bill vs Demand Gap
Input may include demand capture, job card requested repairs, recommendations, and final billing data.  
The module should compare demanded repair items vs billed items and identify revenue leakage.

### Module 4: Parts Stock Health
Input may include parts orders, stock, consumption, and billing linkage.  
The module should classify stock into dead stock, slow-moving, fast-moving, and under-ordered demand-linked parts.

### Module 5: Accidental Job Productivity
Input may include accident repair jobs, job card opening date, billing date, bay count, and throughput data.  
The module should estimate TAT, bay productivity, and revenue/productivity loss.

---

## Coding Rules
- Use clear filenames
- Keep functions small and purposeful
- Prefer pandas for tabular data work
- Use config/constants where repeated thresholds are needed
- Separate ingestion, normalization, business logic, and presentation
- Include sample input files when possible
- Add basic validation and error handling
- Do not hardcode assumptions without documenting them

---

## Documentation Rules
When creating or updating functionality:
- Update README.md if user-facing behavior changes
- Update docs/common-schema.md if schema changes
- Create/update matching file in docs/understanding/
- Keep documentation consistent with code

---

## Interview Readiness Rule
The project owner must be able to explain every module confidently.  
So when building:
- favor explainability over cleverness
- expose business logic clearly
- avoid black-box implementation where a transparent rule engine is sufficient

---

## Definition of Done
A task is not complete unless:
- code runs
- logic is documented
- explanation file is created
- sample usage is included
- outputs are interpretable by a business user

---

## First Task
If starting fresh, do this first:

1. Create the full repo folder structure
2. Create README.md
3. Create docs/use-cases.md
4. Create docs/common-schema.md
5. Build Excel/CSV ingestion
6. Build Module 3: Bill vs Demand gap
7. Create matching explanation docs for each file

