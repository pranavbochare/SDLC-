# Product Development Life Cycle (PDLC): Research Notes

Task 2, Fracaso Smart Tech Pvt. Ltd. onboarding.
This document answers the four fundamental questions (WHAT, WHY, HOW, WHEN) and ties each answer to the four products built in this repository.

> PDLC is the whole journey of a product: *"Is this worth building?"* → *"What exactly should it do?"* → *"Build it"* → *"Prove it works"* → *"Ship it"* → *"Keep it alive and better."*
> It is broader than the SDLC (Software Development Life Cycle), which mostly covers the build-and-test middle. PDLC also includes the opening questions (problem, users, value) and the closing ones (adoption, feedback, retirement).

---

## 1. WHAT: What is the PDLC and what are its stages?

The **Product Development Life Cycle** is a structured sequence of stages that takes a product from a raw idea to a released, supported product. Each stage produces specific **artifacts** (documents, designs, code, reports) that become the input of the next stage.

| # | Stage | Core question | Main output (artifact) |
|---|-------|---------------|------------------------|
| 1 | **Ideation** | What problem are we solving, for whom, and why us? | Problem statement, product concept, scope boundary |
| 2 | **Requirement Analysis** | What exactly must it do, and how well? | PRD, functional and non-functional requirements, acceptance criteria |
| 3 | **Planning** | How, with what, by when? | Tech stack decision, task breakdown, timeline, milestones, risks |
| 4 | **UI/UX Design** | What will the user see and do? | User flows, wireframes, visual design, design tokens |
| 5 | **Development** | Build it. | Working source code, version-controlled commits |
| 6 | **Testing & Validation** | Does it work, and is it the right thing? | Test cases, test results, defect list, sign-off |
| 7 | **Deployment** | How do users get it? | Live URL or release package, deployment guide, rollback plan |
| 8 | **Maintenance & Improvement** | What broke, what do users want next? | Bug fixes, feedback log, roadmap |

Two distinctions matter for the interviews and reviews:

* **Verification** = "Did we build the product *right*?" (code matches the requirements; done mostly in stage 6).
* **Validation** = "Did we build the *right* product?" (it solves the user's problem; checked at stages 1, 2 and 6).

### The stages are not a strict waterfall
The numbered list is the *logical* order. In practice a team iterates: findings in testing go back to development, usability findings go back to design, and feedback in maintenance becomes the next cycle's ideation. This repository follows a **lightweight iterative flow**: each product passes through every stage in order, with feedback loops recorded in its `Challenges-and-Improvements.md`.

---

## 2. WHY: Why is the PDLC important?

Without a life cycle, teams jump straight to coding. The usual consequences, and which stage prevents each:

| Problem when there is no PDLC | How a PDLC stage solves it |
|-------------------------------|----------------------------|
| Building something nobody needs | **Ideation** forces a problem statement and target user before any code |
| "That's not what I asked for": mismatched expectations | **Requirements** and acceptance criteria create a written, shared definition of "done" |
| Scope creep and missed deadlines | **Planning** sets scope, milestones and an explicit *out of scope* list |
| Rework because the interface is confusing | **UI/UX** wireframes expose usability problems when they are cheap to fix (a sketch, not code) |
| Bugs found by customers | **Testing** with test cases and edge cases finds them first |
| "Works on my machine" | **Deployment** documentation makes release repeatable |
| Product rots, users leave | **Maintenance** turns feedback into planned improvements |
| Knowledge lives in one person's head | Every stage leaves an **artifact**, so a new team member can take over |

**The cost-of-change argument.** A mistake costs roughly an order of magnitude more to fix at each later stage. A wrong requirement fixed in the PRD costs a sentence. The same mistake found after release costs code changes, retesting, redeployment and user trust. This is the main business reason for spending time on early stages.

---

## 3. HOW: How does an idea become a finished, usable product?

Each stage has concrete activities, and each hands a specific artifact to the next. The worked example is **Product A (Normal Calculator)**.

1. **Ideation.** Write a one-paragraph problem statement, identify users, list what is *in* and *out* of scope. *Example:* "People need a quick, trustworthy way to do everyday arithmetic in a browser without installing anything. Out of scope: scientific functions, history, memory."
2. **Requirement Analysis.** Turn the concept into numbered, testable statements. *Functional* (what it does): "FR-04: Dividing by zero shows 'Cannot divide by zero' and does not crash." *Non-functional* (how well): "NFR-01: Each button press updates the display within 100 ms." Add acceptance criteria so testers know what "pass" means.
3. **Planning.** Choose technology (HTML/CSS/JavaScript, no build tools, so it runs anywhere), break the work into tasks, set milestones with dates, list risks (floating-point rounding) and a mitigation.
4. **UI/UX Design.** Draw wireframes and decide layout, colours, spacing, keyboard behaviour and error presentation *before* coding. Output: wireframes and a small design-token list.
5. **Development.** Separate **logic** (pure, testable functions) from **presentation** (DOM and CSS). Commit in small steps; each requirement ID maps to code.
6. **Testing & Validation.** Write test cases from the requirements: *functional* (normal use), *edge-case* (boundaries, invalid input), *usability* (can a person use it, keyboard, accessibility). Run them, log the results, fix defects, re-run (regression).
7. **Deployment.** Make it reachable: static hosting (GitHub Pages) with a documented, repeatable procedure and a rollback step.
8. **Maintenance & Improvement.** Log known issues, gather feedback, rank improvements, and feed them into the next cycle.

**Traceability** ties it together: *Requirement → Design element → Code → Test case → Result.* Each product's `Testing/Test-Cases.md` includes a column linking each test back to a requirement ID.

---

## 4. WHEN: When is each stage started, reviewed, validated and completed?

The rule of thumb is a **quality gate** between stages: a stage *starts* when its inputs exist, is *reviewed* by someone other than the author, is *validated* against the previous stage's output, and is *complete* only when its exit criteria are met.

| Stage | Initiate when… (entry) | Review (who / what) | Validate against… | Complete when… (exit) |
|-------|------------------------|---------------------|-------------------|-----------------------|
| **1. Ideation** | A need, opportunity or request is raised | Mentor/lead reviews problem statement | Is the problem real and worth solving? | Problem, users, scope and success criteria are written and agreed |
| **2. Requirements** | Ideation approved | Peer reviews PRD for ambiguity and gaps | Each requirement traces to the problem statement; each is testable | Requirements are numbered, prioritised (Must/Should/Could), have acceptance criteria, and are signed off |
| **3. Planning** | Requirements frozen (baseline) | Lead checks feasibility and estimates | Tasks cover every Must requirement | Tech stack chosen, tasks and milestones scheduled, risks listed |
| **4. UI/UX** | Requirements and plan available (can overlap with late planning) | Peer/lead design review; quick "walk-through" with a real user | Wireframes show every functional requirement; error states are designed | Every screen and state is drawn; design approved |
| **5. Development** | Approved design and task list | Code review per change (pull request) | Code behaves per requirements and design | All Must features implemented, code merged, builds and runs with no known blockers |
| **6. Testing & Validation** | A testable build exists (can start early on logic, "shift left") | Peer reviews test cases; lead reviews results | Test cases map to requirements; a user can complete the key tasks | All Must test cases pass, no open critical/high defects, regression run clean, sign-off |
| **7. Deployment** | Testing sign-off | Lead approves release; dry run in staging | Live URL behaves like the tested build (smoke test) | Product is reachable, deployment doc is verified by following it, rollback tested |
| **8. Maintenance** | Product is live | Periodic triage of bugs and feedback | Fixes verified by regression tests | Ongoing; each release repeats stages 2-7 in miniature; the cycle ends at retirement |

### Review vs. validation (short version)
* **Review** = humans reading the artifact for quality (documents, designs, code).
* **Validation** = checking the artifact against its *source of truth* (requirements, user need) or by running it.

### Time proportions (rough guide used in the plans of this repository)
Ideation 5%, Requirements 10-15%, Planning 5%, UI/UX 10-15%, Development 30-35%, Testing 20-25%, Deployment 5%, Maintenance ongoing. The exact plan per product is in each product's `Documentation/03-Planning.md`.

---

## 5. How this repository applies the PDLC

* One folder per product, each with `Documentation`, `Requirements`, `UI-UX`, `Source-Code`, `Testing`, `Deployment`.
* The eight stages map to folders: Ideation & Planning → `Documentation`; Requirement Analysis → `Requirements`; UI/UX → `UI-UX`; Development → `Source-Code`; Testing → `Testing`; Deployment → `Deployment`; Maintenance → `Documentation/Challenges-and-Improvements.md`.
* The suggested Git workflow (one commit or pull request per stage) is in the root `README.md`.

## References (general industry practice)
* ISTQB Foundation Level syllabus: verification vs. validation, test levels and test design techniques.
* IEEE 830 / ISO/IEC/IEEE 29148: guidance on requirement statements.
* Nielsen Norman Group, "10 Usability Heuristics": basis of the usability reviews.
* WCAG 2.2 (W3C): basis of the accessibility non-functional requirements.
