<!-- # Digital Clock: Stage 3: Planning

* **Technology stack:** HTML (`<time>` element), CSS (viewport-based font size, `font-variant-numeric: tabular-nums`), JavaScript (`Date`, self-correcting `setTimeout`), `localStorage` (format preference), Node.js for unit tests, GitHub Pages.
* **Resources:** 1 developer; any browser.
* **Timeline (3 working days):**

| Day | Stage | Milestone |
|---|---|---|
| 1 (am) | Ideation + Requirements | M1: PRD approved |
| 1 (pm) | Planning + UI/UX | M2: Wireframe approved |
| 2 | Development | M3: All Must features working |
| 3 (am) | Testing | M4: Tests pass |
| 3 (pm) | Deployment + docs | M5: Live |

* **Risks:** timer drift (`setInterval` drifts) → recompute delay to next real second each tick; throttled background tabs → re-render on `visibilitychange`; `localStorage` blocked → wrap in try/catch and fall back to default; daylight-saving or time-zone changes → always read from `Date`, never count manually. -->

# Digital Clock – Stage 3: Planning

**Technology Stack:**
- Hardware: Arduino Nano, DS3231 RTC module, 16×2 LCD display, push buttons.
- Programming: Embedded C/C++.
- Software: Arduino IDE.
- Power: 5V USB adapter and CR2032 backup battery.
- Design: Circuit diagram and PCB layout.

**Resources:**
- 1 hardware developer.
- Electronic components and tools.
- Computer with Arduino IDE.
- Breadboard, jumper wires and soldering kit.
- Testing equipment (multimeter).

**Timeline (3 Working Days):**

| Day | Activity | Milestone |
|---|---|---|
| Day 1 | Component selection and circuit design | M1: Design approved |
| Day 2 | Circuit assembly and programming | M2: Working prototype |
| Day 3 | Testing, final assembly and documentation | M3: Product completed |

**Risks:**
- RTC time inaccuracies → Use DS3231 RTC module.
- Loose connections → Check wiring and soldering.
- Power interruptions → Provide backup battery.
- Display malfunction → Test LCD connections and replace faulty components.
- Incorrect time settings → Validate time and date adjustment functions.
