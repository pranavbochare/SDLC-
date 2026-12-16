# Digital Clock: Stage 6 – Test Cases

## Functional Test Cases

| ID | Req | Input / Steps | Expected Result | Status |
|---|---|---|---|---|
| C-F01 | FR-01 | Set time to 09:05:03 | LCD displays 09:05:03 | Pending |
| C-F02 | FR-03 | Select 24-hour format | Displays 15:42:10 | Pending |
| C-F03 | FR-04 | Select 12-hour format | Displays 03:42:10 PM | Pending |
| C-F04 | FR-02 | Set date to 16 Dec 2026 | Displays correct date | Pending |
| C-F05 | FR-05 | Press format button | Display switches format | Pending |
| C-F06 | FR-06 | Observe clock for 60 seconds | Seconds update correctly | Pending |
| C-F07 | FR-09 | Disconnect main power temporarily | RTC retains correct time | Pending |
| C-F08 | FR-10 | Adjust time using buttons | Updated time is displayed | Pending |
| C-F09 | FR-11 | Keep clock powered on | LCD continuously displays time | Pending |
| C-F10 | FR-12 | Connect power supply | Clock starts automatically | Pending |

## Edge-Case Test Cases

| ID | Req | Scenario | Expected Result | Status |
|---|---|---|---|---|
| C-E01 | FR-07 | Set time to midnight | Displays 12:00 AM | Pending |
| C-E02 | FR-07 | Set time to noon | Displays 12:00 PM | Pending |
| C-E03 | FR-08 | Change date at midnight | Date advances correctly | Pending |
| C-E04 | FR-09 | Remove RTC backup battery | Low-battery or invalid-time condition is handled | Pending |
| C-E05 | FR-10 | Press multiple buttons | No incorrect time adjustment | Pending |
| C-E06 | FR-06 | Disconnect and reconnect main power | Clock resumes with correct time | Pending |
| C-E07 | FR-01 | Run clock continuously for 24 hours | No unexpected display failure | Pending |

## Hardware and Usability Test Cases

| ID | Task | Pass Criterion | Status |
|---|---|---|---|
| C-U01 | Read time from 2 metres | Time is clearly readable | Pending |
| C-U02 | Press format button | Format changes correctly | Pending |
| C-U03 | Check LCD connections | No flickering or missing characters | Pending |
| C-U04 | Check power supply | Clock operates without unexpected resets | Pending |
| C-U05 | Check backup battery | RTC retains time without main power | Pending |
| C-U06 | Check product casing | Components are properly protected | Pending |
| C-U07 | Check button response | Buttons respond correctly | Pending |

**Testing Equipment:** Multimeter, Arduino IDE, USB power supply and reference clock.
