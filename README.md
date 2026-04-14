# DeepTask — APD Empirical Validation Experiment

**Can a coordination protocol make AI agents build better software?**

DeepTask is a controlled experiment comparing multi-agent software development under three coordination models: no coordination, cooperative frameworks, and APD-governed coordination.

## The Question

The AI coding world is asking “which model is better?” Nobody is asking **“does the coordination protocol matter?”**

We hypothesise that a well-governed team of average agents outperforms an ungoverned team of excellent agents — the same lesson construction learned decades ago: the best workers with bad project management produce worse outcomes than average workers with good project management.

## The Experiment

A task management application built three times by the same AI agents, under different coordination rules:

|Run                    |Coordination     |Agents                         |Rules                                                             |
|-----------------------|-----------------|-------------------------------|------------------------------------------------------------------|
|**Run 1: Baseline**    |None             |All agents equal, self-organise|No roles, no authority, no review gates                           |
|**Run 2: Cooperative** |CrewAI / MetaGPT |Roles assigned, shared goal    |No entity boundaries, no contract enforcement                     |
|**Run 3: APD-Governed**|Full APD protocol|Roles + authority + contracts  |Entity boundaries, verification hold points, PS(t), independent QA|

Same LLM. Same specification. Same hardware. Different coordination. Measure the difference.

## Why This Matters

Cursor’s FastRender browser experiment (January 2026) showed that multi-agent coding at scale produces volume but not quality — 3 million lines of code scoring 1.3/5 on maintainability (bottom 5% of all software). They discovered through trial and error that flat agent hierarchies fail and reinvented primitive authority structures. APD formalises what they learned by accident.

## The Product: DeepTask

A web-based task management application. Simple enough to build in days. Complex enough to need coordination.

**Tech stack:** React + TypeScript (frontend), Python + FastAPI (backend), PostgreSQL (database), Docker (infrastructure)

**Features:** User auth, projects, tasks with status workflow, comments, audit trail, notifications, dependencies, reporting, CSV export.

**Full specification:** [`docs/specification.md`](docs/specification.md) — 26 functional requirements, 18 non-functional requirements, complete data model, 22 API endpoints, acceptance criteria for every feature.

## The Organisation (APD Configuration)

We simulate a real software startup, not abstract agents:

```
Product Owner (OWN)          ← approves features, accepts deliverables
│
├── Technical Consultant (CON) ← reviews architecture, advises Owner
│
└── Technical Lead / CTO       ← architecture, code standards, coordinates dev
    ├── Frontend Developer (FE) ← UI implementation
    ├── Backend Developer (BE)  ← API, business logic
    ├── Database Engineer (DB)  ← data model, schema, queries
    └── DevOps Engineer (OPS)   ← CI/CD, deployment
    
Quality Assurance (QA)         ← INDEPENDENT — reports to Owner, NOT CTO
```

**Critical APD rules:**

- QA reports to Owner, not CTO — developers cannot pressure QA to pass bad code
- CTO cannot approve their own code — no self-certification
- Frontend cannot modify database schema — entity boundary enforced
- No deployment without QA passing — verification hold point
- Every decision recorded in PS(t) with attribution

## Governing Instruments

|Code |Between           |Purpose                                                |
|-----|------------------|-------------------------------------------------------|
|GI-01|Owner ↔ CTO       |Master Software Development Agreement                  |
|GI-02|CTO ↔ Dev Team    |Development Standards (coding standards, review policy)|
|GI-03|Owner ↔ Consultant|Advisory Services Agreement                            |
|GI-04|Owner ↔ QA        |Independent QA Agreement (independence clause)         |

## What We Measure

|Metric                |Method                                      |
|----------------------|--------------------------------------------|
|Bug count             |Automated test failures                     |
|Code maintainability  |Static analysis (SIG methodology, 1-5 stars)|
|Architecture coherence|Coupling and modularity metrics             |
|Rework rate           |Reverted/rewritten code in git history      |
|Spec compliance       |Features delivered vs requirements          |
|Time to completion    |Wall clock                                  |
|Merge conflicts       |Git conflict count                          |
|Test coverage         |Line coverage percentage                    |
|Regression rate       |Existing tests broken by new code           |
|Review quality        |Issues caught in review vs found later      |

## Expected Outcomes

**Hypothesis:** APD-governed coordination (Run 3) produces higher quality software with fewer bugs, less rework, and better architecture — despite coordination overhead.

**Null hypothesis:** The coordination protocol makes no measurable difference.

## Repository Structure

```
deeptask/
├── README.md                ← you are here
├── docs/
│   ├── specification.md     ← full product specification (GI-01)
│   ├── dev-standards.md     ← development standards (GI-02)
│   ├── apd-config.md        ← APD configuration (AM, entity boundaries, workflows)
│   └── experiment-design.md ← methodology, controls, measurement framework
├── run1-baseline/           ← code from uncoordinated run
├── run2-cooperative/        ← code from cooperative framework run
├── run3-apd/                ← code from APD-governed run
├── results/                 ← measurements, analysis, comparison
└── paper/                   ← research paper draft
```

## Current Status

|Item                  |Status                                      |
|----------------------|--------------------------------------------|
|Product specification |✅ Complete (v1.0)                           |
|Governing instruments |🔧 GI-01 complete, GI-02 to GI-04 in progress|
|APD configuration     |🔧 In progress                               |
|Experiment methodology|✅ Designed                                  |
|Agent framework setup |⏳ Not started                               |
|APD protocol layer    |⏳ Not started — **contributors welcome**    |
|Run 1 (baseline)      |⏳ Not started                               |
|Run 2 (cooperative)   |⏳ Not started                               |
|Run 3 (APD-governed)  |⏳ Not started                               |
|Results analysis      |⏳ Not started                               |
|Paper                 |🔧 Outline complete                          |

## How to Contribute

This is an open experiment. We need:

- **Python/TypeScript developers** — build the minimal APD protocol layer on CrewAI or LangGraph
- **AI/ML engineers** — configure and run multi-agent coding experiments
- **Software quality analysts** — help design and execute measurements
- **Technical writers** — document the experiment and results

If you want to help prove (or disprove) that coordination protocol matters for multi-agent software development, open an issue or reach out.

## Background

This experiment is part of the APD (Autonomous Project Delivery) research programme.

- **APD Specification Paper:** [SSRN 6487399](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6487399)
- **APD Protocol Repository:** [`apd-spec`](https://github.com/apd-protocol/apd-spec)
- **Target publication:** AAMAS 2027

## Citation

```bibtex
@misc{deeptask2026,
  title={DeepTask: Comparative Multi-Agent Software Development 
         Under Cooperative vs Protocol-Governed Coordination},
  author={Ipekci, Emrah},
  year={2026},
  note={Experiment in progress. Repository: github.com/apd-protocol/deeptask}
}
```

## License

- **Specification and documentation:** CC-BY 4.0
- **Experiment code:** MIT License
- **Results and analysis:** CC-BY 4.0

-----

*“Protocol matters more than model.” — That’s the hypothesis. Help us test it.*
