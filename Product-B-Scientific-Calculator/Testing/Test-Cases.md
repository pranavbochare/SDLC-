# Online Examination Scientific Calculator: Stage 6: Test Cases

## Functional Test Cases

| ID    | Req   | Input (mode)                 | Expected                                            | Status  |
| ----- | ----- | ---------------------------- | --------------------------------------------------- | ------- |
| B-F01 | FR-01 | 2+3                          | 5                                                   | Pending |
| B-F02 | FR-02 | 2+3×4                        | 14                                                  | Pending |
| B-F03 | FR-02 | 2+3×4²                       | 50                                                  | Pending |
| B-F04 | FR-03 | sin(30) Deg                  | 0.5                                                 | Pending |
| B-F05 | FR-03 | cos(60) Deg                  | 0.5                                                 | Pending |
| B-F06 | FR-03 | tan(45) Deg                  | 1                                                   | Pending |
| B-F07 | FR-10 | sin(90) Deg                  | 1                                                   | Pending |
| B-F08 | FR-10 | sin(π/2) Rad                 | 1                                                   | Pending |
| B-F09 | FR-10 | sin(90) Rad                  | 0.8939966636                                        | Pending |
| B-F10 | FR-04 | asin(0.5) Deg                | 30                                                  | Pending |
| B-F11 | FR-04 | acos(0.5) Deg                | 60                                                  | Pending |
| B-F12 | FR-04 | atan(1) Deg                  | 45                                                  | Pending |
| B-F13 | FR-05 | log(1000)                    | 3                                                   | Pending |
| B-F14 | FR-05 | ln(e)                        | 1                                                   | Pending |
| B-F15 | FR-06 | exp(1)                       | 2.71828182846                                       | Pending |
| B-F16 | FR-07 | √(144)                       | 12                                                  | Pending |
| B-F17 | FR-08 | 2^3^2                        | 512                                                 | Pending |
| B-F18 | FR-08 | 5!                           | 120                                                 | Pending |
| B-F19 | FR-09 | (2+3)×4                      | 20                                                  | Pending |
| B-F20 | FR-11 | 2π                           | 6.28318530718                                       | Pending |
| B-F21 | FR-12 | −2²                          | −4                                                  | Pending |
| B-F22 | FR-12 | 2^(−2)                       | 0.25                                                | Pending |
| B-F23 | FR-13 | 2(3)                         | 6                                                   | Pending |
| B-F24 | FR-13 | 3sin(30) Deg                 | 1.5                                                 | Pending |
| B-F25 | FR-14 | Backspace after `sin(`       | Entire `sin(` token removed                         | Pending |
| B-F26 | FR-14 | Press AC                     | Expression and result cleared                       | Pending |
| B-F27 | FR-15 | Calculate 5+5, then Ans×2    | 20                                                  | Pending |
| B-F28 | FR-19 | Type sin(30) and press Enter | 0.5 in Deg mode                                     | Pending |
| B-F29 | FR-20 | Calculate 10, then press +   | Continue with previous result                       | Pending |
| B-F30 | FR-20 | Calculate 10, then press 5   | Start a new expression                              | Pending |
| B-F31 | FR-10 | Toggle DEG → RAD             | Mode indicator updates and calculations use radians | Pending |

## Edge-Case Test Cases

| ID    | Req    | Input                                | Expected                                                       | Status  |
| ----- | ------ | ------------------------------------ | -------------------------------------------------------------- | ------- |
| B-E01 | FR-17  | 5÷0                                  | Cannot divide by zero                                          | Pending |
| B-E02 | FR-17  | √(−4)                                | Invalid square root input error                                | Pending |
| B-E03 | FR-17  | log(0), log(−5), ln(0)               | Invalid logarithm input error                                  | Pending |
| B-E04 | FR-17  | tan(90) Deg                          | Undefined result error                                         | Pending |
| B-E05 | FR-17  | asin(2)                              | Invalid inverse trigonometric input error                      | Pending |
| B-E06 | FR-18  | sin(180) Deg                         | 0, not floating-point noise                                    | Pending |
| B-E07 | FR-18  | cos(90) Deg                          | 0, not floating-point noise                                    | Pending |
| B-E08 | FR-09  | (2+3                                 | 5 after automatic bracket closure                              | Pending |
| B-E09 | FR-17  | 2+3)                                 | Mismatched brackets error                                      | Pending |
| B-E10 | FR-17  | 5+                                   | Syntax error                                                   | Pending |
| B-E11 | FR-17  | 2 3                                  | Syntax error                                                   | Pending |
| B-E12 | FR-17  | 10^1000                              | Result too large error                                         | Pending |
| B-E13 | FR-17  | abc(3)                               | Unknown function error                                         | Pending |
| B-E14 | FR-08  | (−8)^(1/3)                           | −2                                                             | Pending |
| B-E15 | FR-17  | 0^(−1)                               | Cannot divide by zero                                          | Pending |
| B-E16 | NFR-03 | Empty expression, press =            | No calculation; application remains stable                     | Pending |
| B-E17 | NFR-01 | 0.1+0.2                              | 0.3 after formatting                                           | Pending |
| B-E18 | NFR-02 | 200-character valid expression       | Evaluates in less than 50 ms                                   | Pending |
| B-E19 | NFR-04 | alert(1)                             | Invalid expression or unknown function error; nothing executes | Pending |
| B-E20 | FR-17  | 1÷(2−2)                              | Cannot divide by zero                                          | Pending |
| B-E21 | FR-17  | Very large factorial                 | Result too large error or supported numeric result             | Pending |
| B-E22 | NFR-03 | Repeated calculations after an error | Application remains stable and accepts new input               | Pending |
| B-E23 | FR-17  | 2e3                                  | 2000, interpreted as scientific notation                       | Pending |
| B-E24 | FR-17  | 2e                                   | Incomplete scientific notation error                           | Pending |

## Usability Test Cases

| ID    | Task                                 | Pass Criterion                                                           | Status  |
| ----- | ------------------------------------ | ------------------------------------------------------------------------ | ------- |
| B-U01 | Calculate sin(30°)                   | Complete without help in less than 30 seconds; mode is visible           | Pending |
| B-U02 | Switch to Rad and calculate sin(π/2) | Mode change is clear and calculation is correct                          | Pending |
| B-U03 | Recover from an error                | Correct the expression using backspace without retyping everything       | Pending |
| B-U04 | Resize desktop application window    | Buttons and display remain accessible                                    | Pending |
| B-U05 | Keyboard-only operation              | Number keys, operators, Enter, Backspace, and AC shortcut work correctly | Pending |
| B-U06 | Read an error message                | Error is clearly displayed and understandable                            | Pending |
| B-U07 | Use the calculator offline           | All calculation features work without internet access in standalone mode | Pending |
| B-U08 | Perform repeated calculations        | New calculations can be performed without restarting the application     | Pending |
| B-U09 | Identify current angle mode          | DEG/RAD indicator is clearly visible                                     | Pending |
| B-U10 | Use scientific function buttons      | Function buttons are readable and easy to access                         | Pending |

## Deployment and Integration Test Cases

| ID    | Req   | Test Scenario                                           | Expected Result                                                                       | Status  |
| ----- | ----- | ------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------- |
| B-D01 | FR-22 | Launch standalone Windows application                   | Calculator starts without requiring Python installation                               | Pending |
| B-D02 | FR-22 | Launch standalone macOS application                     | Calculator starts and performs calculations correctly                                 | Pending |
| B-D03 | FR-22 | Run standalone application without internet             | All calculation features work offline                                                 | Pending |
| B-D04 | FR-24 | Open browser calculator through its URL                 | Calculator loads and performs calculations correctly                                  | Pending |
| B-D05 | FR-25 | Open browser calculator on different screen sizes       | Layout adjusts without hiding calculator controls                                     | Pending |
| B-D06 | FR-26 | Open calculator inside a supported examination platform | Calculator appears alongside examination questions                                    | Pending |
| B-D07 | FR-27 | Calculate while navigating examination questions        | Calculator operation does not interrupt question navigation                           | Pending |
| B-D08 | FR-29 | Open, minimize, and close calculator during examination | Examination session and answer progress remain unaffected                             | Pending |
| B-D09 | FR-30 | Disconnect internet after browser calculator loads      | Calculations continue locally, provided the required application resources are loaded | Pending |
| B-D10 | FR-28 | Enter identical expressions in all three versions       | All versions produce consistent results                                               | Pending |
| B-D11 | FR-31 | Use calculator in a restricted examination environment  | Calculator works within the supported platform restrictions                           | Pending |
| B-D12 | FR-26 | Reload or reopen the integrated calculator              | Calculator loads without disrupting the examination session                           | Pending |

## Testing Environment

- **Operating Systems:** Windows and macOS.
- **Desktop Application:** Python 3 + PySide6.
- **Browser-Based Application:** HTML, CSS, and JavaScript.
- **Integrated Application:** Embedded calculator component on a supported examination platform.
- **Browsers:** Supported versions of Chrome, Edge, Firefox, and Safari.
- **Unit Testing:** Python `unittest` and an appropriate JavaScript testing framework.
- **Testing Types:** Functional, edge-case, usability, performance, compatibility, integration, and reliability testing.
- **Status:** All test cases remain Pending until implementation and execution are completed.
