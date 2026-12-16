# Scientific Calculator: Stage 6: Test Cases

## Functional test cases
| ID | Req | Input (mode) | Expected | Status |
|---|---|---|---|---|
| B-F01 | FR-02 | 2+3×4 | 14 | Pending |
| B-F02 | FR-02 | 2+3×4^2 | 50 | Pending |
| B-F03 | FR-03 | sin(30) Deg | 0.5 | Pending |
| B-F04 | FR-03 | cos(60) Deg | 0.5 | Pending |
| B-F05 | FR-03 | tan(45) Deg | 1 | Pending |
| B-F06 | FR-10 | sin(π/2) Rad | 1 | Pending |
| B-F07 | FR-04 | asin(0.5) Deg | 30 | Pending |
| B-F08 | FR-05 | log(1000) | 3 | Pending |
| B-F09 | FR-05 | ln(e) | 1 | Pending |
| B-F10 | FR-06 | exp(1) | 2.71828182846 | Pending |
| B-F11 | FR-07 | √(144) | 12 | Pending |
| B-F12 | FR-08 | 2^3^2 | 512 | Pending |
| B-F13 | FR-09 | (2+3)×4 | 20 | Pending |
| B-F14 | FR-11 | 2π | 6.28318530718 | Pending |
| B-F15 | FR-12 | −2^2 | −4 | Pending |
| B-F16 | FR-13 | 2(3) | 6 | Pending |
| B-F17 | FR-14 | ⌫ after `sin(` | Whole `sin(` removed | Pending |
| B-F18 | FR-10 | Toggle DEG→RAD | Badge and key show RAD; sin(90) changes | Pending |

## Edge-case test cases
| ID | Req | Input | Expected | Status |
|---|---|---|---|---|
| B-E01 | FR-17 | 5÷0 | "Cannot divide by zero" | Pending |
| B-E02 | FR-17 | √(−4) | "Invalid input: square root of negative" | Pending |
| B-E03 | FR-17 | log(0), log(−5), ln(0) | Invalid input message | Pending |
| B-E04 | FR-17 | tan(90) Deg | "Undefined" | Pending |
| B-E05 | FR-17 | asin(2) | Invalid input message | Pending |
| B-E06 | FR-18 | sin(180) Deg | 0 (not 1.2e-16) | Pending |
| B-E07 | FR-09 | (2+3 | 5 (auto-closed) | Pending |
| B-E08 | FR-17 | 2+3) | "Mismatched brackets" | Pending |
| B-E09 | FR-17 | 5+ | Syntax error | Pending |
| B-E10 | FR-17 | 2 3 | Syntax error | Pending |
| B-E11 | FR-17 | 10^1000 | "Result too large" | Pending |
| B-E12 | FR-17 | abc(3) | "Unknown function: abc" | Pending |
| B-E13 | FR-12 | 2^−2 | 0.25 | Pending |
| B-E14 | FR-08 | (−8)^(1/3) | Invalid input message (not NaN) | Pending |
| B-E15 | FR-08 | 0^−1 | "Cannot divide by zero" | Pending |
| B-E16 | NFR-03 | Empty expression, press = | Nothing happens | Pending |
| B-E17 | NFR-01 | 0.1+0.2 | 0.3 | Pending |
| B-E18 | NFR-02 | 200-character nested expression | Evaluates in < 50 ms | Pending |
| B-E19 | NFR-04 | Input `alert(1)` | Unknown function error; nothing executed | Pending |

## Usability test cases
| ID | Task | Pass criterion | Status |
|---|---|---|---|
| B-U01 | Student computes sin(30°) | Without help in < 30 s; mode visible | Pending |
| B-U02 | Switch to Rad and compute sin(π/2) | Mode change obvious | Pending |
| B-U03 | Recover from an error | Fix with ⌫ without retyping everything | Pending |
| B-U04 | 320 px phone | All 35 keys visible and tappable | Pending |
| B-U05 | Keyboard-only use, screen reader | Errors announced; all keys reachable | Pending |
