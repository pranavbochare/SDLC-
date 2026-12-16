# Product Development Life Cycle (PDLC)

## Contents
- [PDLC research: What / Why / How / When](Documentation/PDLC-Research.md)

| Product | Folder |
|---|---|
| A. Normal Calculator | [Product-A-Normal-Calculator](Product-A-Normal-Calculator/) |
| B. Scientific Calculator | [Product-B-Scientific-Calculator](Product-B-Scientific-Calculator/) |
| C. Digital Clock | [Product-C-Digital-Clock](Product-C-Digital-Clock/) |
| D. Analog Clock | [Product-D-Analog-Clock](Product-D-Analog-Clock/) |

## Structure (per product)
```
Product-X/
├── README.md
├── Documentation/   ideation, planning, development approach, challenges and improvements
├── Requirements/    PRD, functional, non-functional
├── UI-UX/           wireframes
├── Source-Code/
├── Testing/         test cases, test results
└── Deployment/
```

## Common technology
HTML5, CSS3, JavaScript (no framework), Git/GitHub, GitHub Pages.

## Suggested commit flow
One commit per stage per product, e.g. `docs(A): ideation`, `docs(A): PRD and requirements`, `design(A): wireframes`, `feat(A): ...`, `test(A): cases and results`, `docs(A): deployment`.
