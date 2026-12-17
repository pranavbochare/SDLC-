# Digital Clock: Stage 4 – UI/UX Design

## User Flow

1. Connect the regulated 5V USB power supply.
2. Arduino Nano starts automatically.
3. DS3231 RTC provides the current time and date.
4. LCD displays the current time, date and day.
5. User presses the MODE button to switch between clock and stopwatch screens.
6. User presses the SET button to enter time/date configuration.
7. User uses UP and DOWN buttons to adjust the selected values.
8. User selects 12-hour or 24-hour display format.
9. In stopwatch mode, the user can Start, Pause, Resume and Reset the stopwatch.
10. User presses the LAP button to record lap times.
11. The LCD displays elapsed time and lap information.

## Wireframes

### 1. Clock Display

```text
┌────────────────────────┐
│      DIGITAL CLOCK     │
│                        │
│      03:42:10 PM       │
│                        │
│      16 DEC 2026       │
│                        │
│   [SET] [MODE] [UP]    │
└────────────────────────┘
```

### 2. 24-Hour Format

```text
┌────────────────────────┐
│      DIGITAL CLOCK     │
│                        │
│        15:42:10        │
│                        │
│      16 DEC 2026       │
│                        │
│   [SET] [MODE] [UP]    │
└────────────────────────┘
```

### 3. Time and Date Setting

```text
┌────────────────────────┐
│      SET DATE/TIME     │
│                        │
│       03:42:10 PM      │
│                        │
│      16 DEC 2026       │
│                        │
│ [SET] [UP] [DOWN]      │
└────────────────────────┘
```

### 4. Stopwatch Display

```text
┌────────────────────────┐
│       STOPWATCH        │
│                        │
│       00:05:32         │
│                        │
│       LAP: 03          │
│                        │
│ [START] [LAP] [RESET]  │
└────────────────────────┘
```

### 5. Stopwatch Paused

```text
┌────────────────────────┐
│   STOPWATCH - PAUSED   │
│                        │
│       00:05:32         │
│                        │
│       LAP: 03          │
│                        │
│ [RESUME] [RESET]       │
└────────────────────────┘
```

## Design Decisions

- **Display:** LCD 16×2 provides the current time, date, stopwatch readings and user feedback.
- **Layout:** Time is the primary information, with date displayed on the second line. Stopwatch information is displayed in a separate screen.
- **Buttons:** Physical push buttons are used for setting time, adjusting date, switching modes and controlling stopwatch operations.
- **Visibility:** Clear, high-contrast characters and suitable LCD brightness improve readability.
- **Enclosure:** Compact plastic casing protects the Arduino, RTC module, LCD and wiring.
- **Power:** Regulated 5V USB supply powers the complete circuit. A CR2032 battery provides backup power to the DS3231 RTC only.
- **Usability:** Simple button controls and clear screen transitions make the device easy to operate.
- **Feedback:** The LCD displays setting information, stopwatch status and invalid-operation messages.
- **Consistency:** Clock and stopwatch screens use consistent formatting and predictable button behavior.
- **Responsiveness:** Button inputs should respond quickly without blocking clock or stopwatch updates.
- **Display Limitations:** Since the LCD 16×2 has limited space, lap history and detailed settings are displayed through screen switching.

## Button Functions

| Button      | Function                                   |
| ----------- | ------------------------------------------ |
| SET         | Enter or confirm time/date settings        |
| MODE        | Switch between clock and stopwatch screens |
| UP          | Increase selected setting value            |
| DOWN        | Decrease selected setting value            |
| START/PAUSE | Start or pause stopwatch                   |
| LAP         | Record current lap time                    |
| RESET       | Reset stopwatch and clear lap records      |

**Note:** The exact button arrangement and number of physical buttons can be finalized during circuit design. If fewer buttons are used, some functions can be assigned through short presses and long presses.
