# Normal Calculator: Stage 6: Test Cases

## Functional Test Cases

| ID | Req | Steps | Expected Result | Actual / Status |
|---|---|---|---|---|
| A-F01 | FR-01 | Press 7, 0, 5 | Display shows 705 | Pending |
| A-F02 | FR-03 | 12 + 8 = | 20 | Pending |
| A-F03 | FR-04 | 5 − 9 = | −4 | Pending |
| A-F04 | FR-05 | 6 × 7 = | 42 | Pending |
| A-F05 | FR-06 | 9 ÷ 4 = | 2.25 | Pending |
| A-F06 | FR-07 | 5 + 3 × 2 = | After × shows 8; final result 16 | Pending |
| A-F07 | FR-09 | Enter 123 + 4, then press C | Display shows 0; expression is empty | Pending |
| A-F08 | FR-10 | Enter 123, press ⌫ | Display shows 12 | Pending |
| A-F09 | FR-11 | 50 % | 0.5 | Pending |
| A-F10 | FR-11 | 200 + 10 % = | 220 | Pending |
| A-F11 | FR-11 | 200 × 10 % = | 20 | Pending |
| A-F12 | FR-13 | Enter 5, press ± | −5 | Pending |
| A-F13 | FR-15 | Keyboard: 2 + 3, press Enter | 5 | Pending |
| A-F14 | FR-18 | Disconnect internet and launch application | Application works offline | Pending |

## Edge-Case Test Cases

| ID | Req | Scenario | Expected Result | Status |
|---|---|---|---|---|
| A-E01 | FR-12 | 5 ÷ 0 = | "Cannot divide by zero"; no crash | Pending |
| A-E02 | FR-12 | 0 ÷ 0 = | "Result is undefined" | Pending |
| A-E03 | FR-12 | After an error, press 7 | Fresh calculation starts at 7 | Pending |
| A-E04 | FR-16 | 0.1 + 0.2 = | 0.3 | Pending |
| A-E05 | FR-02 | Enter 1 . 2 . 3 | 1.23; second decimal point ignored | Pending |
| A-E06 | FR-01 | Enter 0 0 0 5 | 5 | Pending |
| A-E07 | NFR-09 | Type 20 digits | Input stops at 15 digits | Pending |
| A-E08 | FR-14 | Enter a very large multiplication | Scientific notation displayed; no NaN or Infinity | Pending |
| A-E09 | FR-10 | Press ⌫ on 0 and on a result | Zero remains 0; result is handled correctly | Pending |
| A-E10 | FR-08 | Enter 5 + and press = | 10 | Pending |
| A-E11 | FR-17 | Enter 5 + × 3 = | 15 | Pending |
| A-E12 | FR-08 | Press = without entering a calculation | Nothing happens | Pending |
| A-E13 | FR-13 | Press ± on 0 | Display remains 0 | Pending |

## Usability Test Cases

| ID | Task | Pass Criterion | Status |
|---|---|---|---|
| A-U01 | New user calculates 12 + 8 | Completed in under 15 seconds without help | Pending |
| A-U02 | Use the calculator with keyboard only | Supported keys work and focus is visible | Pending |
| A-U03 | Resize the application window | Buttons and display remain usable without clipping | Pending |
| A-U04 | Check display readability | Results and error messages are clearly readable | Pending |
| A-U05 | Check colour contrast | Text contrast is at least 4.5:1 | Pending |
| A-U06 | Switch between light and dark themes | Both themes display correctly | Pending |

## Compatibility Test Cases

| ID | Scenario | Expected Result | Status |
|---|---|---|---|
| A-C01 | Launch Windows executable | Application opens and works correctly | Pending |
| A-C02 | Launch macOS application package | Application opens and works correctly | Pending |
| A-C03 | Run without internet connection | All calculator features work | Pending |
| A-C04 | Close and reopen application | Application launches without errors | Pending |
