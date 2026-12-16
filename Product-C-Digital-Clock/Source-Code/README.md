# Digital Clock: Stage 5 – Source Code

**Planned Files:**

```text
Source-Code/
├── digital_clock.ino
├── circuit_connections.md
└── libraries.md
```

**Technology:**
- Embedded C/C++.
- Arduino Nano microcontroller.
- Arduino IDE.
- DS3231 RTC module.
- 16×2 LCD display.
- Push buttons for user controls.

**Implementation:**
- Initialize the RTC module and LCD.
- Read current time and date from the RTC.
- Display hours, minutes, seconds and date.
- Implement 12-hour and 24-hour formats.
- Add buttons for time and date adjustment.
- Handle RTC backup battery functionality.

**Development Approach:**
- Implement one feature at a time.
- Test each hardware connection before integration.
- Upload and verify the program using Arduino IDE.
- Maintain small Git commits mentioning requirement IDs.

**Example Commit Messages:**
- `feat: initialize RTC module FR-06`
- `feat: display time on LCD FR-01`
- `feat: add 12/24-hour format FR-05`
- `feat: implement date display FR-02`
- `test: verify RTC backup FR-09`
