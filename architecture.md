# Architecture

This document explains the high-level technical architecture of the Dealer Aftersales Intelligence Copilot.

It is intended to help contributors, coding agents, and reviewers understand how the system is organized and how data moves through it.

This file should remain high-level and relatively stable even as implementation details evolve.

---

## System purpose

The system is designed to convert messy dealership aftersales inputs into explainable operational intelligence.

It does this by combining:
- shared ingestion and normalization
- module-specific business logic
- selective AI support where useful
- explanation-first documentation

The platform is meant to behave as one connected intelligence system, not as five disconnected scripts.

---

## Core architectural idea

The architecture follows a layered design.

At a high level:

1. raw dealer inputs are received
2. ingestion logic reads the source format
3. normalization logic maps fields into a common schema
4. validation checks data quality and required fields
5. a selected business module runs on normalized data
6. outputs are produced in a business-readable format
7. explanation documents help the project owner understand how the logic works

This architecture exists to keep the system modular, traceable, and explainable.

---

## Architectural layers

### 1. Input layer
This layer handles incoming source files.

Expected inputs may include:
- Excel files
- CSV files
- PDF reports
- screenshots or image-based files
- mixed-format dealer exports

This layer should not contain business interpretation logic.

Its job is only to receive and route files into the ingestion process.

---

## 2. Ingestion layer

The ingestion layer reads raw source files and extracts usable records.

Responsibilities:
- detect file type
- load file contents
- read sheets or tables
- preserve source metadata
- pass raw structures forward for mapping

Typical location:
```text
src/ingestion/
```

The ingestion layer should remain format-focused, not module-focused.

---

## 3. Mapping and normalization layer

This is one of the most important layers in the system.

Responsibilities:
- map messy source column names to canonical field names
- standardize data types
- normalize dates, numbers, and categorical labels
- create derived fields where appropriate
- preserve source traceability

Typical location:
```text
src/ingestion/
src/utils/
```

This layer converts inconsistent raw inputs into a common internal language defined in `docs/common-schema.md`.

All downstream modules should consume normalized data instead of raw files.

---

## 4. Validation layer

This layer checks whether normalized records are usable.

Responsibilities:
- identify missing required fields
- detect invalid dates or numeric issues
- flag suspicious or incomplete records
- support module-specific readiness checks

Validation should generate warnings and quality signals instead of silently hiding data problems.

This layer protects the modules from unreliable assumptions.

---

## 5. Business module layer

This layer contains the five aftersales intelligence modules.

Typical location:
```text
src/modules/
```

The modules are:

### Module 1: CSI / NPS Projection from VOC
Consumes customer feedback or complaint text and predicts dissatisfaction direction or intervention priority.

### Module 2: TAT and Service Mix Gap
Analyzes service process timing and workshop flow to detect delay patterns and category-level performance issues.

### Module 3: Bill vs Demand Gap
Compares demanded or recommended work with final billing to estimate revenue leakage.

### Module 4: Parts Stock Health
Evaluates stock movement, aging, and order adequacy to classify inventory health.

### Module 5: Accidental Job Productivity
Measures bodyshop productivity using turnaround time, throughput, bay use, and billing-linked indicators.

Each module should depend on the normalized schema rather than custom raw-file logic.

---

## 6. AI support layer

AI is a supporting layer, not the default engine of the system.

Typical location:
```text
src/llm/
```

Potential responsibilities:
- classify VOC text
- interpret semi-structured comments
- support OCR extraction post-processing
- assist in flexible schema interpretation where deterministic mapping is weak

Architectural rule:
- if a problem can be solved clearly with rules, prefer rules
- use AI where ambiguity, text interpretation, or unstructured extraction creates real value

This keeps the system explainable and easier to defend.

---

## 7. Application / UI layer

This layer provides a simple demonstration interface.

Typical location:
```text
app/
```

Likely responsibilities:
- file upload
- module selection
- run trigger
- output visualization
- summary review
- normalized data preview

The initial UI should remain lightweight and functional.

The UI is not the core of the product.  
The analytics logic is the core.

---

## 8. Documentation and learning layer

This project includes documentation as an architectural component, not just as a side artifact.

Typical location:
```text
docs/
docs/understanding/
```

Responsibilities:
- define business use cases
- define the common schema
- define the build plan
- explain each module and subsystem
- support interview preparation and project learning

Each important code unit should have a corresponding explanation document.

This is a key design choice of the repository.

---

## End-to-end flow

The intended system flow is:

```text
Raw Dealer File
   ↓
Input / File Routing
   ↓
Ingestion
   ↓
Column Mapping
   ↓
Normalization
   ↓
Validation
   ↓
Selected Module Logic
   ↓
Business Output
   ↓
Explanation / Interpretation Layer
```

This flow ensures that module outputs are built on a reusable and traceable foundation.

---

## Repository map

```text
dealer-aftersales-copilot/
├── AGENTS.md
├── README.md
├── config/
│   └── rules.yaml
├── docs/
│   ├── use-cases.md
│   ├── common-schema.md
│   ├── build-plan.md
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

This structure separates planning, implementation, input samples, and explanation assets cleanly.

---

## Architectural boundaries

The following boundaries should remain clear:

### Raw inputs vs normalized schema
Modules should not directly depend on source-specific columns when normalized data is available.

### Rules logic vs AI logic
Deterministic logic should stay separate from LLM-assisted interpretation.

### Business modules vs UI
Business logic should remain reusable without depending on Streamlit or presentation code.

### Explanation docs vs code
Explanations support understanding, but execution logic must remain inside the codebase.

These boundaries reduce coupling and make the platform easier to extend.

---

## Cross-cutting concerns

The following concerns affect the whole architecture:

### Traceability
Every normalized record should be traceable back to source file and row wherever possible.

### Explainability
Outputs must be understandable by a business user, not just technically correct.

### Configurability
Thresholds, categories, and benchmarks should be configurable rather than deeply hardcoded.

### Incremental extensibility
The system should support adding modules, fields, or new file types without redesigning the whole platform.

### Documentation discipline
Whenever structure changes meaningfully, architecture and schema docs should be updated.

---

## Planned build sequence

The implementation order should be:

1. documentation and repo setup
2. ingestion and normalization
3. Bill vs Demand Gap
4. Parts Stock Health
5. Accidental Job Productivity
6. TAT and Service Mix Gap
7. CSI / NPS Projection from VOC
8. lightweight UI

This order prioritizes stable foundations and rule-based modules before text-heavy AI features.

---

## Future extension points

The architecture should be able to grow into:
- repeat repair analysis
- retention risk scoring
- advisor productivity tracking
- technician productivity measurement
- outlet benchmarking
- warranty / AMC analysis
- campaign recommendation workflows

These should be added by extending the shared schema and module layer, not by bypassing them.

---

## Architecture maintenance rule

This file should remain concise and high-level.

Update it when:
- a major architectural layer changes
- a new subsystem is introduced
- the repository structure changes materially
- responsibilities shift between layers

Do not turn this file into low-level implementation notes.

Detailed logic belongs in code comments, module docs, or `docs/understanding/`.
