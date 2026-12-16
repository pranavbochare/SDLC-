# Normal Calculator: Stage 6: Test Cases

## Functional test cases
| ID | Req | Steps | Expected result | Actual / Status |
|---|---|---|---|---|
| A-F01 | FR-01 | Press 7, 0, 5 | Display 705 | Pending |
| A-F02 | FR-03 | 12 + 8 = | 20 | Pending |
| A-F03 | FR-04 | 5 − 9 = | −4 | Pending |
| A-F04 | FR-05 | 6 × 7 = | 42 | Pending |
| A-F05 | FR-06 | 9 ÷ 4 = | 2.25 | Pending |
| A-F06 | FR-07 | 5 + 3 × 2 = | After × shows 8; final 16 | Pending |
| A-F07 | FR-09 | 123 + 4, then C | 0, expression empty | Pending |
| A-F08 | FR-10 | 123, ⌫ | 12 | Pending |
| A-F09 | FR-11 | 50 % | 0.5 | Pending |
| A-F10 | FR-11 | 200 + 10 % = | 220 | Pending |
| A-F11 | FR-11 | 200 × 10 % = | 20 | Pending |
| A-F12 | FR-13 | 5, ± | −5 | Pending |
| A-F13 | FR-15 | Keyboard: 2 + 3 Enter | 5 | Pending |

## Edge-case test cases
| ID | Req | Scenario | Expected | Status |
|---|---|---|---|---|
| A-E01 | FR-12 | 5 ÷ 0 = | "Cannot divide by zero", no crash | Pending |
| A-E02 | FR-12 | 0 ÷ 0 = | "Result is undefined" | Pending |
| A-E03 | FR-12 | After an error press 7 | Fresh calculation starting at 7 | Pending |
| A-E04 | FR-16 | 0.1 + 0.2 = | 0.3 | Pending |
| A-E05 | FR-02 | 1 . 2 . 3 | 1.23 (second dot ignored) | Pending |
| A-E06 | FR-01 | 0 0 0 5 | 5 | Pending |
| A-E07 | NFR-09 | Type 20 digits | Stops at 15 digits | Pending |
| A-E08 | FR-14 | 999999999999999 × 999999999999999 = | Exponent form, no NaN | Pending |
| A-E09 | FR-10 | ⌫ on 0 / on a result | Stays 0 / result unchanged | Pending |
| A-E10 | FR-08 | 5 + = | 10 | Pending |
| A-E11 | FR-17 | 5 + × 3 = | 15 | Pending |
| A-E12 | FR-08 | = with nothing entered | Nothing happens | Pending |
| A-E13 | FR-10 | Press ± on 0 | Stays 0 | Pending |

## Usability test cases
| ID | Task | Pass criterion | Status |
|---|---|---|---|
| A-U01 | New user calculates 12 + 8 | Done in < 15 s, no help | Pending |
| A-U02 | Use with keyboard only (Tab, Enter) | Every key reachable, focus visible | Pending |
| A-U03 | Open on a 320 px phone screen | No horizontal scroll, buttons tappable | Pending |
| A-U04 | Screen reader reads result | Result announced after "=" | Pending |
| A-U05 | Contrast check of all text | ≥ 4.5:1 | Pending |

**Test result template:** Date, tester, browser, build/commit, pass count, fail count, defects raised (ID, severity, steps), retest status. *(Fill the "Actual / Status" columns with real results when you run each test.)*
