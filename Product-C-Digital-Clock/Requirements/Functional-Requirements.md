# Digital Clock: Functional Requirements

| ID    | Requirement                                                                  | Priority | Acceptance Criterion                                                                       |
| ----- | ---------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------ |
| FR-01 | Display current time in HH:MM:SS format                                      | M        | Displays time correctly, e.g., 09:05:03                                                    |
| FR-02 | Display current date, day, month and year                                    | M        | Displays 16 December 2026, Wednesday                                                       |
| FR-03 | Support 24-hour time format                                                  | M        | Displays 15:42:10                                                                          |
| FR-04 | Support 12-hour time format with AM/PM indication                            | M        | Displays 03:42:10 PM                                                                       |
| FR-05 | Switch between 12-hour and 24-hour formats using control buttons             | M        | Display format changes immediately                                                         |
| FR-06 | Update current time automatically using the RTC module                       | M        | Seconds update continuously and correctly                                                  |
| FR-07 | Handle midnight and noon correctly                                           | M        | Displays 12:00:00 AM at midnight and 12:00:00 PM at noon                                   |
| FR-08 | Update the date automatically at midnight                                    | M        | Date, day and month change correctly                                                       |
| FR-09 | Retain time and date during power interruptions                              | M        | RTC backup battery maintains timekeeping without the main power supply                     |
| FR-10 | Allow manual time adjustment                                                 | M        | User can change hours, minutes and seconds using control buttons                           |
| FR-11 | Allow manual date adjustment                                                 | M        | User can change day, month and year using control buttons                                  |
| FR-12 | Display current time continuously on the LCD/LED display                     | M        | Display remains readable during normal operation                                           |
| FR-13 | Start automatically when the power supply is connected                       | S        | Clock initializes and displays time without requiring manual restart                       |
| FR-14 | Provide stopwatch start functionality                                        | M        | Stopwatch starts counting elapsed time when the Start button is pressed                    |
| FR-15 | Provide stopwatch pause functionality                                        | M        | Stopwatch stops counting when the Pause button is pressed                                  |
| FR-16 | Resume stopwatch from the previously paused duration                         | M        | Stopwatch continues from the paused value without resetting                                |
| FR-17 | Reset stopwatch to zero                                                      | M        | Stopwatch displays 00:00:00 after reset                                                    |
| FR-18 | Display stopwatch elapsed time                                               | M        | Displays elapsed hours, minutes, seconds and supported fractional seconds                  |
| FR-19 | Record lap times while the stopwatch is running                              | M        | Pressing the Lap button records the current lap without stopping the stopwatch             |
| FR-20 | Display multiple lap records                                                 | M        | Previously recorded lap times remain visible or accessible                                 |
| FR-21 | Calculate individual lap durations                                           | M        | Each lap displays the time elapsed since the previous lap                                  |
| FR-22 | Display total elapsed time separately from lap duration                      | M        | Overall stopwatch time continues increasing after every lap                                |
| FR-23 | Clear lap records                                                            | S        | User can clear recorded laps using the appropriate control                                 |
| FR-24 | Prevent invalid stopwatch operations                                         | M        | Repeated or inappropriate button presses do not produce incorrect time values              |
| FR-25 | Handle stopwatch operation across multiple hours                             | M        | Stopwatch continues counting correctly beyond 59 minutes and 59 seconds                    |
| FR-26 | Maintain stopwatch accuracy during continuous operation                      | M        | Elapsed time remains within the specified measurement tolerance                            |
| FR-27 | Preserve clock settings after restart                                        | S        | Previously selected display format is retained after power cycling                         |
| FR-28 | Handle RTC communication failure                                             | M        | Device indicates an error instead of displaying invalid clock information                  |
| FR-29 | Handle low RTC backup battery conditions                                     | S        | Device provides an indication when backup battery replacement is required, where supported |
| FR-30 | Provide clear feedback for button operations                                 | S        | Display reflects actions such as start, pause, resume, lap and reset                       |
| FR-31 | Support simultaneous clock display and stopwatch operation                   | M        | Stopwatch operations do not interrupt real-time clock updates                              |
| FR-32 | Prevent accidental loss of lap records during normal stopwatch operation     | S        | Lap records remain available until explicitly cleared or the device is reset               |
| FR-33 | Recover safely after unexpected power interruption                           | M        | Clock resumes using RTC time; stopwatch recovery follows the defined power-loss behavior   |
| FR-34 | Support leap years and different month lengths                               | M        | Date transitions correctly for 28, 29, 30 and 31-day months                                |
| FR-35 | Support 12-hour and 24-hour formats without affecting stopwatch calculations | M        | Stopwatch elapsed time remains unchanged when clock display format is switched             |

**Priority:** M – Must Have, S – Should Have, C – Could Have.
