# Build Plan

This document defines the phased implementation plan for the Dealer Aftersales Intelligence Copilot.

The project is a unified 5-module aftersales intelligence platform built on top of a common ingestion and normalization layer.

The implementation should be staged in a way that keeps the platform explainable, testable, and easy to defend in interviews or business discussions.

---

## Build objective

The objective is to implement a practical dealer analytics platform that can:

- accept messy operational files from users
- normalize them into a shared internal schema
- run business logic across five aftersales intelligence modules
- generate interpretable outputs
- document every meaningful module in plain English for learning and explanation

This is a business-first analytics system, not just a technical demonstration.

---

## Guiding principles

The build must follow these principles:

- rules-first, AI-second
- simple and readable implementation over overengineering
- modular structure
- common ingestion before module-specific logic
- documentation paired with code
- interview-defensible business logic
- configurable thresholds and assumptions
- traceability back to source data

---

## Success criteria

The project should be considered successfully implemented only when:

- all 5 modules exist in one repository
- a shared ingestion and normalization layer is working
- each module can consume normalized data
- each module produces interpretable output
- each module has a matching explanation document
- sample data and example runs exist
- logic can be explained by the project owner confidently

---

## Full implementation scope

The final platform includes the following modules:

1. CSI / NPS Projection from VOC
2. TAT and Service Mix Gap Analysis
3. Bill vs Demand Gap Analysis
4. Parts Stock Health Analysis
5. Accidental Job Productivity Analysis

These modules should not be treated as isolated scripts.

They should share common design conventions, a common schema, and a unified repository structure.

---

## Phase 0: Repo and documentation foundation

### Objective
Create the base project structure and documentation backbone before implementation begins.

### Deliverables
- `AGENTS.md`
- `README.md`
- `docs/use-cases.md`
- `docs/common-schema.md`
- `docs/build-plan.md`
- initial folder structure

### Tasks
- create repo root structure
- create docs folder structure
- define module list
- define scope and design rules
- define common schema expectations
- define explanation-document rule for every code module

### Done criteria
- repo structure exists
- planning docs are saved
- coding agent instructions are present
- project scope is fixed around all 5 modules

---

## Phase 1: Shared ingestion and normalization layer

### Objective
Create the common technical foundation that all modules depend on.

### Why this phase comes first
The platform accepts messy dealer data in multiple formats.  
Without a shared parser and normalization approach, each module would become a one-off implementation.

### Deliverables
- `src/ingestion/`
- raw file readers
- column alias mapping logic
- schema normalization logic
- validation logic
- normalized output examples
- explanation docs for ingestion components

### Tasks
- build Excel reader
- build CSV reader
- define initial file-type detection
- define column alias mapping rules
- normalize dates, numbers, and text fields
- add validation checks for required fields
- preserve source traceability fields
- save normalized outputs in a consistent structure

### Input formats for early support
- `.xlsx`
- `.xls`
- `.csv`

### Input formats for later support
- `.pdf`
- image / screenshot input
- OCR-based extraction

### Done criteria
- sample Excel and CSV files can be ingested
- normalized output matches common schema
- field mapping is traceable
- validation warnings are produced where needed

---

## Phase 2: Module 3 - Bill vs Demand Gap

### Objective
Implement the first business module using explainable, revenue-linked logic.

### Why this module comes first
This is one of the simplest, strongest, and most defensible leakage use cases.  
It is close to business reality and easy to explain in interviews.

### Deliverables
- `src/modules/bill_demand_gap.py`
- sample input data
- matching explanation doc
- module output examples

### Tasks
- define demanded repair input structure
- define billed repair input structure
- create matching logic between demand and billed items
- identify unbilled demanded repairs
- calculate conversion gap and leakage summary
- allow category-wise and advisor-wise breakdown where possible

### Done criteria
- demanded vs billed comparison works
- leakage can be quantified
- results are interpretable by dealer business users
- explanation file exists

---

## Phase 3: Module 4 - Parts Stock Health

### Objective
Implement parts inventory intelligence with movement and stock-health logic.

### Why this comes next
It is highly practical, strongly rule-based, and reuses the same structured-data approach established in earlier phases.

### Deliverables
- `src/modules/parts_stock_health.py`
- stock classification logic
- matching explanation doc
- sample outputs

### Tasks
- define parts inventory structure
- calculate stock age and movement trends
- classify dead stock
- classify slow-moving stock
- classify fast-moving stock
- identify demand-linked under-ordering
- generate stock health summaries

### Done criteria
- stock categories are correctly classified
- logic thresholds are configurable
- inventory health is explainable
- explanation file exists

---

## Phase 4: Module 5 - Accidental Job Productivity

### Objective
Implement accidental repair productivity and bay utilization analysis.

### Why this comes before TAT and VOC
It remains highly measurable and operational, while adding a slightly richer calculation layer.

### Deliverables
- `src/modules/accidental_productivity.py`
- productivity metrics
- bottleneck identification logic
- matching explanation doc

### Tasks
- calculate job TAT from opening to billing
- group jobs by billing band if useful
- calculate vehicles per bay
- estimate productivity loss
- identify bottleneck jobs or stages
- summarize outlet-level throughput

### Done criteria
- TAT and throughput metrics are working
- productivity loss can be estimated
- outputs are business-readable
- explanation file exists

---

## Phase 5: Module 2 - TAT and Service Mix Gap

### Objective
Implement service process delay analysis for general workshop operations.

### Why this comes here
It depends more on event timing quality and may require more interpretation than the earlier modules.

### Deliverables
- `src/modules/tat_service_gap.py`
- delay analysis logic
- recurring-miss categorization
- matching explanation doc

### Tasks
- calculate total TAT
- compare actual vs promised delivery where available
- identify service types with recurring high TAT
- identify likely process misses
- summarize service mix and delay trends
- prioritize operational problem areas

### Done criteria
- workshop delay patterns are visible
- service-type underperformance can be flagged
- output supports retention and ops improvement discussions
- explanation file exists

---

## Phase 6: Module 1 - CSI / NPS Projection from VOC

### Objective
Implement customer dissatisfaction prediction from text feedback and VOC data.

### Why this is later
This is the most AI-heavy module and should be built after the platform’s structured-data foundation is stable.

### Deliverables
- `src/modules/csi_nps_projection.py`
- text preprocessing or LLM-assisted classification
- complaint-driver logic
- matching explanation doc

### Tasks
- define accepted VOC / feedback text structure
- clean and standardize text fields
- infer sentiment direction
- identify dissatisfaction drivers
- predict score bucket or risk band
- create intervention-priority output

### AI usage options
- rules-based keyword logic for early version
- LLM-assisted classification for richer interpretation
- optional hybrid mode combining rules and AI

### Done criteria
- text-based dissatisfaction risk is produced
- likely driver is surfaced
- output is understandable and actionable
- explanation file exists

---

## Phase 7: UI / dashboard layer

### Objective
Create a lightweight interface to demonstrate the platform end-to-end.

### Deliverables
- `app/` implementation
- upload flow
- module selection flow
- result display screens
- exportable outputs where useful

### Tasks
- build simple upload interface
- trigger ingestion and normalization
- run selected module
- display tables, summaries, and exception outputs
- support basic review of normalized data
- keep UI simple and functional

### Recommended approach
- use Streamlit for initial demonstration
- focus on clarity rather than visual complexity
- expose module-level outputs cleanly

### Done criteria
- a user can upload sample files
- the platform can run selected module flows
- outputs can be reviewed easily
- the UI does not hide business logic

---

## Documentation workstream

Documentation is not a side task.  
It is part of the implementation itself.

For every meaningful code component:
- create or update a matching explanation doc
- update `README.md` if scope or usage changes
- update `docs/common-schema.md` if fields change
- update `docs/use-cases.md` if business logic changes

Example:
- `src/modules/bill_demand_gap.py`
- `docs/understanding/bill_demand_gap.md`

### Explanation doc minimum content
- business problem
- why it matters
- inputs
- outputs
- logic flow
- function explanation
- assumptions
- edge cases
- sample use
- how to test
- interview explanation
- concepts to understand

---

## Testing strategy

### Early testing
- use small synthetic sample files
- test one module at a time
- validate schema mapping carefully
- confirm date parsing and amount parsing

### Module testing
Each module should have:
- happy path test
- missing-field test
- bad-format test
- edge-case examples
- explainable sample output

### Integration testing
After multiple modules are complete:
- test ingestion to normalization to module output flow
- test repeatability across different input formats
- test output consistency across dealer file variations

---

## Milestone view

### Milestone 1
Repo, docs, and schema foundation complete

### Milestone 2
Ingestion and normalization working for Excel/CSV

### Milestone 3
Bill vs Demand and Parts Stock modules working

### Milestone 4
Accidental Productivity and TAT modules working

### Milestone 5
VOC to CSI / NPS module working

### Milestone 6
UI / dashboard demo working

### Milestone 7
End-to-end explanation-ready portfolio project complete

---

## Suggested execution order for Hermes

When asking Hermes to build, request work in this order:

1. Read `AGENTS.md`
2. Read `README.md`
3. Read `docs/use-cases.md`
4. Read `docs/common-schema.md`
5. Build ingestion layer
6. Build Module 3
7. Build Module 4
8. Build Module 5
9. Build Module 2
10. Build Module 1
11. Build UI layer
12. Maintain explanation docs at each step

This should reduce random implementation jumps and keep work aligned with project intent.

---

## Risks and controls

### Risk: Overengineering too early
Control:
- prefer simple, readable logic
- avoid advanced frameworks unless clearly necessary

### Risk: Modules built as disconnected utilities
Control:
- enforce shared schema and ingestion layer
- keep repo structure unified

### Risk: AI used where rules are enough
Control:
- default to rules-first implementation
- add AI only where it creates clear value

### Risk: Owner cannot explain implementation
Control:
- create explanation docs for every module
- prefer explicit business logic

### Risk: File-format dependency becomes too rigid
Control:
- build alias-based mapping
- preserve traceability
- expand sample inputs gradually

---

## Final implementation goal

The finished project should demonstrate that an aftersales leader can turn domain logic into a modular, AI-assisted operational intelligence platform.

It should show:
- real automotive aftersales understanding
- practical business problem framing
- explainable analytics
- thoughtful AI use
- structured implementation discipline
- strong portfolio and interview value
