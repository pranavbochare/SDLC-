# Online Examination Scientific Calculator: Stage 5: Development Approach and Technology Stack

- **Approach:** Build bottom-up and test each layer independently. Maintain consistent mathematical behavior across all three deployment models.
  1. **Tokenizer:** Identify numbers, operators, brackets, and function names; normalize mathematical symbols such as ×, ÷, −, π, and √.
  2. **Parser:** Implement a recursive-descent parser with separate functions for each operator precedence level.
  3. **Evaluator:** Evaluate parsed expressions using a scientific function table, mathematical constants, and degree/radian conversion.
  4. **Formatter:** Display results with up to 12 significant digits, use scientific notation for very large or small values, and convert −0 to 0.
  5. **Calculation Engine Testing:** Test arithmetic operations, scientific functions, operator precedence, nested expressions, invalid inputs, and edge cases.
  6. **Standalone UI:** Implement calculator buttons, expression display, result preview, backspace, AC, Ans, degree/radian mode toggle, and keyboard input using PySide6.
  7. **Browser-Based UI:** Implement the calculator interface using HTML, CSS, and JavaScript. Support calculator buttons, keyboard input, expression display, result preview, and degree/radian mode.
  8. **Examination Platform Integration:** Embed the browser-based calculator into compatible examination platforms using an approved integration mechanism. Ensure that calculator usage does not interrupt examination question navigation or answer progress.
  9. **Cross-Platform Validation:** Verify that the same mathematical expressions produce consistent results across standalone, browser-based, and integrated versions.

- **Grammar (simplified):**

  ```text
  expr    = term {(+|−) term}
  term    = unary {(×|÷|implicit) unary}
  unary   = (−|+) unary | power
  power   = primary [^ unary]
  primary = number | constant | function "(" expr ")" | "(" expr ")"
  ```
