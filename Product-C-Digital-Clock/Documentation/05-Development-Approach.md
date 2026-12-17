# Digital Clock: Stage 5: Development Approach and Technology Stack

**Approach:** Develop a hardware-based electronic digital clock with integrated stopwatch and time-tracking functionality using Arduino Nano, DS3231 RTC module and LCD display.

- Read real-time hours, minutes, seconds, day, month and year from the DS3231 RTC module.
- Process clock and stopwatch operations using Embedded C/C++.
- Display current time and date on a 16×2 or 20×4 LCD display.
- Implement 12-hour and 24-hour time formats with AM/PM indication.
- Use push buttons for manual time and date adjustment.
- Implement stopwatch functionality using Arduino hardware timers or `millis()` for accurate elapsed-time measurement.
- Implement Start, Pause, Resume and Reset operations.
- Implement lap recording without interrupting the overall stopwatch.
- Calculate individual lap durations and maintain total elapsed time.
- Use a CR2032 backup battery to retain RTC time during main power interruptions.
- Implement button debouncing to prevent unintended multiple inputs.
- Validate time, date and stopwatch operations under different operating conditions.

**Development Process:**

1. Select and verify all required hardware components.
2. Prepare the circuit diagram and identify Arduino pin connections.
3. Connect the DS3231 RTC module to Arduino Nano using I2C communication.
4. Connect the LCD display and configure its communication interface.
5. Connect physical buttons for clock settings and stopwatch operations.
6. Write the firmware using Arduino IDE and Embedded C/C++.
7. Implement RTC initialization and real-time clock reading functions.
8. Implement time, date and 12/24-hour format display functions.
9. Implement manual time and date adjustment functionality.
10. Develop stopwatch Start, Pause, Resume and Reset operations.
11. Implement lap recording, lap duration calculation and lap history display.
12. Integrate clock and stopwatch functionality without interfering with each other.
13. Upload the firmware to Arduino Nano.
14. Test all buttons, display operations, RTC communication and stopwatch accuracy.
15. Assemble the final circuit and install it inside the protective enclosure.

**Development Modules:**

| Module                   | Implementation                    | Description                                                |
| ------------------------ | --------------------------------- | ---------------------------------------------------------- |
| RTC Module               | DS3231 library                    | Reads current time and date from the RTC.                  |
| Clock Module             | Embedded C/C++                    | Processes and formats time and date information.           |
| Display Module           | LiquidCrystal / LiquidCrystal_I2C | Displays clock, date and stopwatch information.            |
| Format Module            | Time conversion logic             | Converts between 12-hour and 24-hour formats.              |
| Time Adjustment Module   | Push buttons                      | Allows manual modification of time and date.               |
| Stopwatch Module         | Arduino timer / `millis()`        | Measures elapsed time independently of RTC updates.        |
| Stopwatch Control Module | Button handling                   | Implements Start, Pause, Resume and Reset operations.      |
| Lap Tracking Module      | Elapsed-time calculations         | Records individual lap times and total elapsed time.       |
| Input Handling Module    | Digital input and debouncing      | Detects button presses and prevents false inputs.          |
| Power Management Module  | USB supply and RTC backup battery | Provides operating power and RTC time retention.           |
| Error Handling Module    | Validation and recovery logic     | Handles RTC communication failures and invalid operations. |

**Development Approach for Stopwatch:**

- **Start:** Capture the current elapsed-time reference and begin measuring.
- **Pause:** Calculate and store the elapsed duration without resetting it.
- **Resume:** Continue measurement from the previously stored duration.
- **Reset:** Clear elapsed time and recorded lap information.
- **Lap:** Record the current total elapsed time and calculate the duration since the previous lap.
- **Lap History:** Store multiple lap records in memory and display them individually.
- **Accuracy:** Use non-blocking timer calculations rather than `delay()` for stopwatch measurement.
- **Overflow Handling:** Use appropriate unsigned time calculations to handle timer counter rollover safely.

**Folder Structure:**

```text
Digital-Clock/
├── Source-Code/
│   ├── Digital-Clock.ino
│   ├── rtc_module.h
│   ├── rtc_module.cpp
│   ├── display.h
│   ├── display.cpp
│   ├── stopwatch.h
│   ├── stopwatch.cpp
│   ├── lap_tracking.h
│   ├── lap_tracking.cpp
│   ├── button_control.h
│   └── button_control.cpp
│
├── Circuit-Diagram/
│   ├── circuit.png
│   └── pin-connections.md
│
├── Hardware-Design/
│   ├── component-list.md
│   └── assembly.png
│
├── Testing/
│   ├── test-cases.md
│   └── test-results.md
│
├── Documentation/
│   ├── PRD.md
│   ├── Functional-Requirements.md
│   ├── Non-Functional-Requirements.md
│   └── User-Manual.md
│
└── README.md
```

**Expected Development Outcome:**

A fully functional electronic digital clock with real-time clock and integrated stopwatch capabilities. The device should accurately display current time and date, support manual adjustments, measure elapsed time, record lap durations and operate reliably using the selected hardware components.
