# Normal Calculator: Functional Requirements

| ID    | Requirement                                                                                    | Priority | Acceptance criterion                                                           |
| ----- | ---------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------ |
| FR-01 | Enter digits 0-9                                                                               | M        | Pressing 7 shows 7; leading zeros are not accumulated (0,0,5 → 5)              |
| FR-02 | Decimal point, only one per number                                                             | M        | "1.2." stays 1.2                                                               |
| FR-03 | Addition                                                                                       | M        | 12 + 8 = 20                                                                    |
| FR-04 | Subtraction                                                                                    | M        | 5 − 9 = −4                                                                     |
| FR-05 | Multiplication                                                                                 | M        | 6 × 7 = 42                                                                     |
| FR-06 | Division                                                                                       | M        | 9 ÷ 4 = 2.25                                                                   |
| FR-07 | Chained operations evaluated left to right                                                     | M        | 5 + 3 × 2 = 16 (shows 8 after pressing ×)                                      |
| FR-08 | Equals shows the result and expression line                                                    | M        | Expression line shows "12 + 8 ="                                               |
| FR-09 | Clear (C) resets everything                                                                    | M        | After C: display 0, no pending operator                                        |
| FR-10 | Delete (⌫) removes the last digit                                                              | M        | 123 → 12; 5 → 0                                                                |
| FR-11 | Percentage: standalone n% = n/100; with +/−, % of the first number; with ×/÷, n/100            | M        | 50 % → 0.5; 200 + 10 % = 220; 200 × 10 % = 20                                  |
| FR-12 | Divide by zero shows "Cannot divide by zero"; 0 ÷ 0 shows "Result is undefined"                | M        | No crash; next digit starts a fresh calculation                                |
| FR-13 | Sign toggle (±)                                                                                | S        | 5 → −5 → 5                                                                     |
| FR-14 | Long numbers do not overflow the display (font shrinks, exponent form for huge or tiny values) | S        | 15-digit entry fits on screen                                                  |
| FR-15 | Keyboard input (digits, + − \* /, Enter, Backspace, Esc, %)                                    | S        | Typing 2 + 3 Enter shows 5                                                     |
| FR-16 | Floating-point noise hidden                                                                    | M        | 0.1 + 0.2 = 0.3                                                                |
| FR-17 | Operator can be replaced before the second number                                              | S        | 5 + then × → uses ×                                                            |
| FR-18 | Standalone offline execution                                                                   | M        | Application launches and performs calculations without an internet connection. |

Priority: M = Must Have, S = Should Have.
