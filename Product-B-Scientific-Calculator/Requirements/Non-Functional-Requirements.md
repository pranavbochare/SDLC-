# Scientific Calculator: Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Accuracy | 12 significant digits; known values (sin 30°, cos 60°, tan 45°) exact after rounding |
| NFR-02 | Performance | Evaluate expressions up to 200 characters in < 50 ms |
| NFR-03 | Reliability | Any input string yields either a number or an error message, never an exception or NaN on screen |
| NFR-04 | Security | Own parser, no `eval()`/`Function()` |
| NFR-05 | Usability | Mode (Deg/Rad) always visible; function buttons labelled; touch targets ≥ 44 px |
| NFR-06 | Accessibility | Keyboard operable, ARIA labels, errors announced (`role=alert`), contrast ≥ 4.5:1 |
| NFR-07 | Compatibility | Latest 2 versions of major browsers; width ≥ 320 px |
| NFR-08 | Maintainability | Parser (tokenizer → recursive-descent parser → evaluator) in its own module with unit tests |
| NFR-09 | Responsiveness | Layout adapts from 320 px phone to desktop |
