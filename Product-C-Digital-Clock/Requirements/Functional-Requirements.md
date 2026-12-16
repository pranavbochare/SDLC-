# Digital Clock: Functional Requirements

| ID | Requirement | Priority | Acceptance Criterion |
|---|---|---|---|
| FR-01 | Display time in HH:MM:SS format | M | Displays 09:05:03 |
| FR-02 | Display current date, day and month | M | Displays 16 December 2026 |
| FR-03 | Support 24-hour format | M | Displays 15:42:10 |
| FR-04 | Support 12-hour format with AM/PM | M | Displays 03:42:10 PM |
| FR-05 | Switch between 12-hour and 24-hour formats using buttons | M | Display changes immediately |
| FR-06 | Update time automatically using RTC | M | Seconds update correctly |
| FR-07 | Handle midnight and noon correctly | M | 12:00 AM and 12:00 PM display correctly |
| FR-08 | Update date automatically at midnight | M | Date changes to the next day |
| FR-09 | Retain time during power interruptions | M | RTC backup battery maintains time |
| FR-10 | Allow manual time and date adjustment | M | Buttons change time and date correctly |
| FR-11 | Display time continuously on LCD | M | Display remains readable during operation |
| FR-12 | Start automatically when power is connected | S | Clock starts without manual programming |

**Priority:** M – Must Have, S – Should Have, C – Could Have.
