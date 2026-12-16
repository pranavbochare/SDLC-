# Scientific Calculator: Functional Requirements

| ID | Requirement | Priority | Acceptance criterion |
|---|---|---|---|
| FR-01 | Enter numbers, decimal point, + − × ÷ | M | 2+3×4 = 14 |
| FR-02 | Operator precedence: brackets → powers → × ÷ → + − | M | 2+3×4^2 = 50 |
| FR-03 | sin, cos, tan | M | sin(30) = 0.5 in Deg |
| FR-04 | Inverse trig asin, acos, atan (via 2nd key) | S | asin(0.5) = 30 in Deg |
| FR-05 | log (base 10) and ln (natural) | M | log(1000) = 3; ln(e) = 1 |
| FR-06 | Exponential: e^x via exp() and 10^x | M | exp(0) = 1; 10^3 = 1000 |
| FR-07 | Square root √ | M | √(16) = 4 |
| FR-08 | Powers: x², xʸ (right-associative) | M | 2^3^2 = 512 |
| FR-09 | Brackets, nested; unclosed brackets auto-closed on = | M | (2+3)×4 = 20; (2+3 = 5 |
| FR-10 | Degree / Radian mode switch, visible at all times | M | sin(90) = 1 in Deg; sin(π/2) = 1 in Rad |
| FR-11 | Constants π and e | M | 2π = 6.28318530718 |
| FR-12 | Unary minus: −2^2 = −4; 2^−2 = 0.25 | M | as stated |
| FR-13 | Implicit multiplication: 2(3), 2π, 3sin(30) | S | 2(3) = 6 |
| FR-14 | Clear all (AC) and backspace (⌫, removes a whole function name) | M | ⌫ on `sin(` removes all 4 characters |
| FR-15 | Answer recall (Ans) | S | Ans inserts last result |
| FR-16 | Live result preview while typing | C | Preview shown for valid expressions |
| FR-17 | Error handling with clear messages: divide by zero, sqrt of negative, log of ≤ 0, asin/acos outside [−1, 1], tan(90°), syntax error, mismatched brackets, overflow | M | Message shown, expression kept for editing |
| FR-18 | Trig results that should be zero are shown as 0 (sin 180° = 0, not 1.2e-16) | M | sin(180) = 0 |
| FR-19 | Keyboard input | S | Typing `sin(30)` then Enter works |
| FR-20 | Typing after a result: operator continues from result, digit starts new expression | S | 20 then + 5 = 25 |
