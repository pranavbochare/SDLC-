# Digital Clock – Stage 1: Ideation

**Problem:** Users need a reliable, accurate and easily readable electronic digital clock that displays the current time and date. Additionally, users need to measure elapsed time, track activity durations and record lap times for activities such as studying, working, exercising, sports and experiments.

**Purpose:** To design and develop an electronic digital clock with real-time clock functionality and an integrated stopwatch for measuring elapsed time, tracking activities and recording lap durations.

**Users:** Students, teachers, office employees, professionals, athletes, sports participants, households, laboratories and businesses.

**Concept:** A compact electronic digital clock with an LCD/LED display, RTC module and control buttons. It will display the current time and date and provide stopwatch functionality for tracking elapsed time and recording lap times.

**In Scope:**

- Current time display in HH:MM:SS format.
- Date, day, month and year display.
- 12-hour and 24-hour time formats.
- AM/PM indication in 12-hour format.
- Automatic timekeeping using an RTC module.
- Manual time and date adjustment.
- Stopwatch start, pause, resume and reset.
- Lap time recording and display.
- Measurement of elapsed time in hours, minutes, seconds and milliseconds (as supported by the implementation).
- Display of individual lap times and total elapsed time.
- Battery backup for maintaining time during power interruptions.
- USB power supply.
- User-friendly physical control buttons.
- Clear and readable display.
- Low-power operation.

**Out of Scope:**

- Alarm and snooze functionality.
- Countdown timer.
- Wi-Fi and Bluetooth connectivity.
- Weather updates.
- Mobile application integration.
- Cloud-based time tracking.
- GPS-based time synchronization.
- Automatic activity recognition.
- Online data synchronization.

**Success Criteria:**

- Display accurate current time using the RTC module.
- Maintain timekeeping during power interruptions using battery backup.
- Correctly display date, day and month.
- Support both 12-hour and 24-hour formats.
- Correctly handle midnight, noon, month changes and leap years.
- Allow users to start, pause, resume and reset the stopwatch.
- Record lap times without resetting the overall elapsed time.
- Display accurate elapsed time and lap durations within the specified measurement precision.
- Maintain stopwatch accuracy during continuous operation.
- Prevent accidental loss of stopwatch readings during normal operations.
- Provide responsive physical button controls.
- Ensure clear visibility of displayed information.
- Maintain low power consumption and reliable operation.

**Proposed Hardware:**

- Arduino Nano – Main microcontroller for controlling clock and stopwatch operations.
- DS3231 RTC Module – Maintains accurate real-time clock information.
- LCD 16x2 / LCD 20x4 / OLED Display – Displays current time, date and stopwatch information.
- Push Buttons – Used for time adjustment, format selection and stopwatch operations.
- CR2032 Battery – Provides RTC backup power.
- 5V USB Power Supply – Supplies power to the circuit.
- Connecting Wires – Establish electrical connections.
- Resistors – Used where required for button circuits and display connections.
- Protective Casing – Provides physical protection and a finished appearance.

**Expected Outcome:** A functional electronic digital clock that combines accurate real-time clock functionality with stopwatch-based time tracking, providing users with a convenient device for checking time, measuring durations and recording lap times.
