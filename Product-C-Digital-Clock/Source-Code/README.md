# Digital Clock: Stage 5 – Source Code

**Planned Files:**

```text
Source-Code/
├── Digital-Clock.ino
├── rtc_module.h
├── rtc_module.cpp
├── display.h
├── display.cpp
├── stopwatch.h
├── stopwatch.cpp
├── lap_tracking.h
├── lap_tracking.cpp
├── button_control.h
├── button_control.cpp
├── circuit_connections.md
└── libraries.md
```

**Technology:**

- Embedded C/C++.
- Arduino Nano microcontroller.
- Arduino IDE.
- DS3231 RTC module for real-time clock functionality.
- 16×2 / 20×4 LCD display.
- Push buttons for clock and stopwatch controls.
- Arduino hardware timer or `millis()` for stopwatch measurement.
- I2C communication for RTC and LCD modules.
- EEPROM or external memory for persistent lap storage, if required.

**Implementation:**

- Initialize the DS3231 RTC module and LCD display.
- Read current hours, minutes, seconds and date information from the RTC.
- Display time, day, month and year.
- Implement 12-hour and 24-hour time formats with AM/PM indication.
- Add buttons for manual time and date adjustment.
- Implement automatic date updates using RTC information.
- Handle RTC backup battery functionality.
- Implement stopwatch Start, Pause, Resume and Reset operations.
- Measure elapsed time using Arduino timer functionality.
- Implement lap recording without interrupting the stopwatch.
- Calculate and display individual lap durations.
- Maintain total elapsed time independently of lap records.
- Implement button debouncing to prevent multiple registrations.
- Handle invalid button operations and RTC communication errors.
- Implement appropriate screen switching to display clock information and lap records.
- Verify clock and stopwatch operation simultaneously.
- Handle microcontroller restart and power interruption scenarios.

**Development Approach:**

- Implement one feature at a time.
- Test each hardware connection before integrating components.
- Initialize and test the RTC module independently.
- Verify LCD display functionality and communication.
- Implement and test clock features before developing stopwatch functionality.
- Implement stopwatch operations and validate elapsed-time calculations.
- Test lap recording and individual lap duration calculations.
- Integrate clock, stopwatch, display and button-control modules.
- Upload and verify the program using Arduino IDE.
- Perform functional, boundary-value and continuous-operation testing.
- Verify RTC backup functionality by disconnecting the main power supply.
- Maintain small Git commits mentioning requirement IDs.
- Maintain firmware versions and document hardware or software changes.

**Requirement-to-Source Mapping:**

| Requirement IDs | Source Files                                          | Implementation                                          |
| --------------- | ----------------------------------------------------- | ------------------------------------------------------- |
| FR-01 to FR-09  | `rtc_module.cpp`, `display.cpp`                       | Timekeeping, date display and time formats              |
| FR-10 to FR-12  | `rtc_module.cpp`, `button_control.cpp`, `display.cpp` | Manual time/date adjustment and clock display           |
| FR-14 to FR-18  | `stopwatch.cpp`, `button_control.cpp`, `display.cpp`  | Stopwatch controls and elapsed-time measurement         |
| FR-19 to FR-23  | `lap_tracking.cpp`, `stopwatch.cpp`, `display.cpp`    | Lap recording, calculation and display                  |
| FR-24 to FR-26  | `stopwatch.cpp`, `button_control.cpp`                 | Input validation and stopwatch accuracy                 |
| FR-27 to FR-29  | `rtc_module.cpp`, `Digital-Clock.ino`                 | Settings retention and RTC error handling               |
| FR-30 to FR-35  | `button_control.cpp`, `display.cpp`, `stopwatch.cpp`  | User feedback, simultaneous operation and date handling |

**Expected Development Outcome:**

A complete and modular Arduino-based digital clock with integrated stopwatch functionality. The firmware should support accurate real-time clock display, manual time adjustment, stopwatch operations, lap recording and reliable hardware interaction.
