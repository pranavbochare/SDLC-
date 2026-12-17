# Digital Clock: Stage 6 – Test Cases

## Functional Test Cases

| ID    | Req   | Input / Steps                                                         | Expected Result                                                                                  | Status  |
| ----- | ----- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------- |
| C-F01 | FR-01 | Set RTC time to 09:05:03                                              | LCD displays 09:05:03                                                                            | Pending |
| C-F02 | FR-03 | Select 24-hour format                                                 | Displays 15:42:10                                                                                | Pending |
| C-F03 | FR-04 | Select 12-hour format                                                 | Displays 03:42:10 PM                                                                             | Pending |
| C-F04 | FR-02 | Set date to 16 December 2026                                          | Displays correct date, day, month and year                                                       | Pending |
| C-F05 | FR-05 | Press format selection button                                         | Display switches between 12-hour and 24-hour formats                                             | Pending |
| C-F06 | FR-06 | Observe clock for 60 seconds                                          | Seconds update continuously without skipped seconds                                              | Pending |
| C-F07 | FR-09 | Disconnect main power temporarily                                     | RTC retains correct time and date using backup battery                                           | Pending |
| C-F08 | FR-10 | Adjust hours, minutes and seconds using buttons                       | Updated time is displayed and stored in RTC                                                      | Pending |
| C-F09 | FR-11 | Adjust date using buttons                                             | Updated date is displayed and stored in RTC                                                      | Pending |
| C-F10 | FR-12 | Keep clock powered on                                                 | LCD continuously displays current time                                                           | Pending |
| C-F11 | FR-13 | Connect the main power supply                                         | Clock initializes and starts automatically                                                       | Pending |
| C-F12 | FR-14 | Press Start button                                                    | Stopwatch begins measuring elapsed time                                                          | Pending |
| C-F13 | FR-15 | Press Pause while stopwatch is running                                | Stopwatch stops and retains elapsed time                                                         | Pending |
| C-F14 | FR-16 | Press Resume after pausing                                            | Stopwatch continues from the previously paused duration                                          | Pending |
| C-F15 | FR-17 | Press Reset button                                                    | Stopwatch returns to 00:00:00 and clears elapsed time                                            | Pending |
| C-F16 | FR-18 | Run stopwatch for a measured duration                                 | Displays elapsed hours, minutes, seconds and supported fractional seconds                        | Pending |
| C-F17 | FR-19 | Press Lap while stopwatch is running                                  | Current elapsed time is recorded without stopping the stopwatch                                  | Pending |
| C-F18 | FR-20 | Record multiple laps                                                  | All recorded lap times remain accessible and are displayed correctly                             | Pending |
| C-F19 | FR-21 | Record multiple laps with different durations                         | Individual lap durations are calculated correctly                                                | Pending |
| C-F20 | FR-22 | Record laps while stopwatch continues running                         | Total elapsed time and individual lap durations are displayed separately                         | Pending |
| C-F21 | FR-23 | Press Clear Lap Records button                                        | All recorded lap entries are cleared                                                             | Pending |
| C-F22 | FR-24 | Press Pause before Start or Reset repeatedly                          | Invalid operations do not produce incorrect stopwatch values                                     | Pending |
| C-F23 | FR-25 | Run stopwatch beyond 59 minutes and 59 seconds                        | Stopwatch correctly displays 01:00:00 or the corresponding extended duration                     | Pending |
| C-F24 | FR-26 | Compare stopwatch measurement against a reference timer               | Measurement remains within the specified accuracy tolerance                                      | Pending |
| C-F25 | FR-27 | Change display format and restart the device                          | Previously selected display format is retained                                                   | Pending |
| C-F26 | FR-28 | Disconnect or disable RTC communication                               | Device detects the RTC error and avoids displaying invalid time information                      | Pending |
| C-F27 | FR-29 | Test with a depleted or disconnected RTC backup battery               | Device handles the backup battery condition and indicates invalid RTC time where supported       | Pending |
| C-F28 | FR-30 | Perform Start, Pause, Resume, Lap and Reset operations                | Display provides appropriate feedback for each operation                                         | Pending |
| C-F29 | FR-31 | Run the clock and stopwatch simultaneously                            | Clock updates correctly while stopwatch measures elapsed time                                    | Pending |
| C-F30 | FR-32 | Record multiple laps during normal operation                          | Lap records remain available until explicitly cleared or reset according to the defined behavior | Pending |
| C-F31 | FR-33 | Interrupt main power and restart the device                           | Clock recovers using RTC time; stopwatch follows the defined recovery behavior                   | Pending |
| C-F32 | FR-34 | Test date transitions for different month lengths and leap years      | Calendar date, month and year update correctly                                                   | Pending |
| C-F33 | FR-35 | Switch between 12-hour and 24-hour formats while stopwatch is running | Clock display format changes without affecting stopwatch elapsed time                            | Pending |

## Edge-Case Test Cases

| ID    | Req   | Scenario                                            | Expected Result                                                                        | Status  |
| ----- | ----- | --------------------------------------------------- | -------------------------------------------------------------------------------------- | ------- |
| C-E01 | FR-07 | Set time to 00:00:00                                | Displays 12:00:00 AM in 12-hour format and 00:00:00 in 24-hour format                  | Pending |
| C-E02 | FR-07 | Set time to 12:00:00                                | Displays 12:00:00 PM in 12-hour format and 12:00:00 in 24-hour format                  | Pending |
| C-E03 | FR-08 | Observe clock during midnight transition            | Date, day and month advance correctly                                                  | Pending |
| C-E04 | FR-09 | Remove or disconnect RTC backup battery             | Invalid RTC time condition is detected and handled                                     | Pending |
| C-E05 | FR-10 | Press multiple time-adjustment buttons rapidly      | No unintended or incorrect time adjustment occurs                                      | Pending |
| C-E06 | FR-06 | Disconnect and reconnect main power                 | Clock resumes using the correct RTC time                                               | Pending |
| C-E07 | FR-01 | Run clock continuously for 24 hours                 | No unexpected display failure or timekeeping interruption occurs                       | Pending |
| C-E08 | FR-34 | Set date to 28 February during a non-leap year      | Date changes to 1 March correctly                                                      | Pending |
| C-E09 | FR-34 | Set date to 28 February during a leap year          | Date changes to 29 February correctly                                                  | Pending |
| C-E10 | FR-34 | Set date to 30 April                                | Date changes to 1 May correctly                                                        | Pending |
| C-E11 | FR-34 | Set date to 31 December                             | Date changes to 1 January of the following year                                        | Pending |
| C-E12 | FR-15 | Press Pause repeatedly while paused                 | Stopwatch remains paused without changing elapsed time                                 | Pending |
| C-E13 | FR-16 | Press Resume repeatedly while running               | Stopwatch does not restart or incorrectly increase elapsed time                        | Pending |
| C-E14 | FR-17 | Press Reset while stopwatch is running              | Stopwatch resets according to the defined reset behavior                               | Pending |
| C-E15 | FR-19 | Press Lap repeatedly in quick succession            | Lap records are handled correctly without corrupting previous records                  | Pending |
| C-E16 | FR-19 | Press Lap immediately after Start                   | First lap is recorded correctly, including a very short duration if supported          | Pending |
| C-E17 | FR-19 | Press Lap immediately before Reset                  | Lap recording and reset operations follow the defined button-priority behavior         | Pending |
| C-E18 | FR-25 | Run stopwatch for more than 24 hours                | Stopwatch handles extended elapsed time without incorrect rollover                     | Pending |
| C-E19 | FR-26 | Run stopwatch continuously for several hours        | No unacceptable timing drift occurs                                                    | Pending |
| C-E20 | FR-28 | Disconnect RTC communication wires during operation | RTC communication error is detected and handled safely                                 | Pending |
| C-E21 | FR-30 | Press two different control buttons simultaneously  | Device handles simultaneous inputs without entering an invalid state                   | Pending |
| C-E22 | FR-33 | Interrupt main power while stopwatch is running     | Clock recovers from RTC; stopwatch follows its documented power-loss recovery behavior | Pending |
| C-E23 | FR-32 | Fill the configured lap-record capacity             | Device handles additional lap attempts without memory corruption                       | Pending |
| C-E24 | FR-24 | Press buttons while the LCD is updating             | No missed or unintended button operations occur                                        | Pending |
| C-E25 | FR-35 | Switch clock format while stopwatch is paused       | Clock format changes without modifying the stored stopwatch duration                   | Pending |

## Hardware and Usability Test Cases

| ID    | Task                                           | Pass Criterion                                                         | Status  |
| ----- | ---------------------------------------------- | ---------------------------------------------------------------------- | ------- |
| C-U01 | Read time from a distance of 2 metres          | Time is clearly readable                                               | Pending |
| C-U02 | Press format selection button                  | Display format changes correctly                                       | Pending |
| C-U03 | Check LCD connections                          | No flickering, missing characters or display corruption                | Pending |
| C-U04 | Check power supply                             | Device operates without unexpected resets                              | Pending |
| C-U05 | Check RTC backup battery                       | RTC retains time and date without main power                           | Pending |
| C-U06 | Check product casing                           | Electronic components are properly protected                           | Pending |
| C-U07 | Check button response                          | All buttons respond correctly to normal presses                        | Pending |
| C-U08 | Check stopwatch Start and Pause controls       | Stopwatch starts and pauses reliably                                   | Pending |
| C-U09 | Check Resume and Reset controls                | Stopwatch resumes and resets correctly                                 | Pending |
| C-U10 | Check Lap button                               | Lap times are recorded and displayed correctly                         | Pending |
| C-U11 | Check display visibility under indoor lighting | Time and stopwatch readings remain clearly visible                     | Pending |
| C-U12 | Check physical button durability               | Buttons continue functioning after repeated operations                 | Pending |
| C-U13 | Check USB power connection                     | Power supply remains stable during continuous operation                | Pending |
| C-U14 | Check internal wiring and soldering            | No loose connections or exposed unsafe wiring                          | Pending |
| C-U15 | Check component accessibility                  | RTC battery and replaceable components can be accessed for maintenance | Pending |
| C-U16 | Check continuous device operation              | Clock and stopwatch operate for at least 24 hours without failure      | Pending |
| C-U17 | Check simultaneous clock and stopwatch usage   | Both functions operate correctly without interference                  | Pending |
| C-U18 | Check LCD screen switching                     | Clock and lap information can be accessed without display errors       | Pending |

## Performance and Reliability Test Cases

| ID    | Category                | Test Scenario                                                 | Expected Result                                                         | Status  |
| ----- | ----------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------- | ------- |
| C-P01 | Clock Accuracy          | Compare RTC time against a trusted reference clock            | Time deviation remains within the specified RTC accuracy tolerance      | Pending |
| C-P02 | Stopwatch Accuracy      | Measure a known duration using a reference timer              | Stopwatch result remains within the specified measurement tolerance     | Pending |
| C-P03 | Response Time           | Press stopwatch control buttons                               | Operation is registered within 100 milliseconds under normal conditions | Pending |
| C-P04 | Display Performance     | Observe LCD updates continuously                              | Display updates without noticeable delay or flickering                  | Pending |
| C-P05 | Power Consumption       | Measure current consumption during normal operation           | Power consumption remains within the defined design limit               | Pending |
| C-P06 | Recovery                | Restart the device after a power interruption                 | Device initializes correctly and reads valid RTC information            | Pending |
| C-P07 | Long-Duration Operation | Run clock and stopwatch continuously for 24 hours             | No unexpected reset, malfunction or unacceptable timing drift occurs    | Pending |
| C-P08 | Memory Usage            | Record lap times until configured storage capacity is reached | Device handles memory limits without corruption or unexpected reset     | Pending |
| C-P09 | Button Reliability      | Perform repeated button operations                            | No unintended multiple registrations occur                              | Pending |
| C-P10 | Hardware Stability      | Operate the device using the specified power supply           | No unexpected heating, resets or unstable operation occurs              | Pending |

## Testing Equipment

- Arduino Nano microcontroller.
- DS3231 RTC module.
- 16×2 / 20×4 LCD display.
- Digital multimeter.
- Arduino IDE and Serial Monitor.
- Regulated 5V USB power supply.
- CR2032 RTC backup battery.
- Reference digital clock.
- Reference stopwatch or timer.
- Breadboard and jumper wires.
- Soldering iron and soldering accessories.
- Computer for firmware debugging and test result documentation.

## Test Result Status

| Status  | Description                                                        |
| ------- | ------------------------------------------------------------------ |
| Pending | Test case has not yet been executed.                               |
| Pass    | Actual result matches the expected result.                         |
| Fail    | Actual result does not match the expected result.                  |
| Not Run | Test execution was skipped or not applicable.                      |
| Blocked | Test cannot be performed due to a hardware or software dependency. |

**Testing Completion Criteria:**

- All Must Have functional requirements pass their corresponding test cases.
- All critical hardware and safety tests pass.
- Clock and stopwatch accuracy meet the specified tolerances.
- No critical or high-severity defects remain unresolved.
- Edge cases and boundary conditions are verified.
- Continuous-operation testing is completed successfully.
- Final test results are documented before product release.
