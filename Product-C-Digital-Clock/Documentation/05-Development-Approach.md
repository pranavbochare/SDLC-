<!-- # Digital Clock: Stage 5: Development Approach and Technology Stack

* **Approach:** Pure functions for formatting, thin DOM layer for display.
  * `formatTime(date, hour12)` → `{hh, mm, ss, meridiem}`
  * `formatDate(date)` → day name, month name, day number, year (arrays of names, so output doesn't depend on browser language settings)
  * `msUntilNextSecond(date)` → `1000 - date.getMilliseconds()`
* **Update loop:** `tick()` renders, then schedules itself with `setTimeout(tick, msUntilNextSecond())`; this avoids drift. On `visibilitychange` call `tick()` immediately.
* **12-hour rule:** `h12 = hours % 12 || 12`; `AM` if hours < 12 else `PM`.
* **Folder:** `Source-Code/` → `index.html`, `style.css`, `clock-core.js`, `app.js`. -->

# Digital Clock – Stage 5: Development Approach and Technology Stack

**Approach:** Develop a hardware-based digital clock using Arduino Nano and DS3231 RTC module.

- Read real-time hours, minutes, seconds and date from the RTC module.
- Process time information using Embedded C/C++.
- Display time and date on a 16×2 LCD.
- Use push buttons to adjust time and switch between 12-hour and 24-hour formats.
- Use a backup battery to retain time during power interruptions.

**Development Process:**
1. Connect the RTC module and LCD to Arduino Nano.
2. Write the clock program using Arduino IDE.
3. Implement time and date display functions.
4. Add buttons for time adjustment and format selection.
5. Upload the program and test the complete circuit.

**Folder Structure:**

```text
Digital-Clock/
├── Source-Code/
│   └── digital_clock.ino
├── Circuit-Diagram/
│   └── circuit.png
├── Documentation/
│   └── README.md
└── README.md
```
