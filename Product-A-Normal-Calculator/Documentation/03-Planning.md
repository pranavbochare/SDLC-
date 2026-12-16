# Normal Calculator: Stage 3: Planning

* **Technology stack:** HTML (structure), CSS (layout using Grid, light/dark theme), JavaScript (a pure "reducer" engine + small UI script), Node.js for unit tests, Git/GitHub, GitHub Pages.
* **Resources:** 1 developer, a laptop, VS Code, Chrome DevTools, GitHub account.
* **Timeline (5 working days):**

| Day | Stage | Milestone |
|---|---|---|
| 1 | Ideation + Requirements | M1: PRD approved |
| 1-2 | Planning + UI/UX | M2: Wireframes approved |
| 2-3 | Development | M3: All Must features working |
| 4 | Testing | M4: All Must test cases pass |
| 5 | Deployment + docs | M5: Live URL, documentation complete |

* **Task breakdown:** (1) repo setup, (2) calculation engine, (3) HTML keypad, (4) CSS styling, (5) UI glue and keyboard, (6) tests, (7) deployment, (8) docs.
* **Risks:** floating-point errors → round to 12 digits; unusual key sequences → state-machine design plus tests; small screens → responsive grid.
