# Digital Clock: Non-Functional Requirements

| ID     | Category                       | Requirement                                                                                                                               |
| ------ | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| NFR-01 | Accuracy                       | RTC module should maintain accurate real-time clock information with minimal deviation under normal operating conditions.                 |
| NFR-02 | Stopwatch Accuracy             | Stopwatch should measure elapsed time with millisecond-level resolution and maintain accuracy within the specified measurement tolerance. |
| NFR-03 | Performance                    | Clock display should update every second without noticeable delay or skipped updates.                                                     |
| NFR-04 | Stopwatch Performance          | Stopwatch should respond to start, pause, resume, lap and reset operations within 100 milliseconds under normal operating conditions.     |
| NFR-05 | Usability                      | Time, date and stopwatch readings should be clearly readable from a distance of 2–3 metres.                                               |
| NFR-06 | Visibility                     | Display should provide sufficient brightness and contrast for indoor usage under normal lighting conditions.                              |
| NFR-07 | Power Efficiency               | Device should consume low power during continuous operation and minimize unnecessary energy consumption.                                  |
| NFR-08 | Reliability                    | Clock and stopwatch should operate continuously for at least 24 hours without malfunction or unexpected reset.                            |
| NFR-09 | Durability                     | Enclosure should protect electronic components from dust, accidental contact and minor physical damage.                                   |
| NFR-10 | Backup                         | RTC should retain accurate time and date during main power interruptions using a backup battery.                                          |
| NFR-11 | Maintainability                | Electronic components should be easy to inspect, repair, replace and troubleshoot.                                                        |
| NFR-12 | Safety                         | Power supply, battery and electrical connections should operate safely under normal usage conditions.                                     |
| NFR-13 | Compatibility                  | All electronic components, including Arduino Nano, RTC module, display and control buttons, should work together correctly.               |
| NFR-14 | Cost Efficiency                | Total manufacturing cost should remain affordable for the intended users and target market.                                               |
| NFR-15 | Responsiveness                 | Physical button operations should be detected reliably without requiring excessive force or repeated pressing.                            |
| NFR-16 | Data Integrity                 | Recorded lap times and stopwatch readings should remain consistent during normal operation without unintended modification or loss.       |
| NFR-17 | Environmental Conditions       | Device should operate reliably under normal indoor temperature and humidity conditions.                                                   |
| NFR-18 | Display Consistency            | Time, date and stopwatch information should be displayed in a consistent format without overlapping or corrupted characters.              |
| NFR-19 | Recovery                       | Device should recover safely after unexpected power interruptions or microcontroller resets without affecting RTC timekeeping.            |
| NFR-20 | Scalability                    | Hardware and software design should allow future addition of features such as alarms, countdown timers and additional tracking modes.     |
| NFR-21 | Accuracy Across Long Durations | Stopwatch should maintain its specified measurement accuracy during extended operation, including durations exceeding one hour.           |
| NFR-22 | Noise Immunity                 | Button inputs should be protected against switch bouncing and unintended multiple registrations.                                          |
| NFR-23 | Portability                    | Device should have a compact and lightweight design suitable for placement on desks, tables and other indoor surfaces.                    |
| NFR-24 | Serviceability                 | RTC backup battery and other replaceable components should be accessible for routine maintenance.                                         |
