# Online Examination Scientific Calculator: Stage 5: Source Code

Implement the scientific calculator using a modular structure with separate implementations for standalone desktop, browser-based, and integrated examination environments.

**Technology:**

- **Standalone:** Python 3, PySide6 (desktop UI), custom tokenizer, recursive-descent parser, Python `unittest`, and PyInstaller.
- **Browser-Based:** HTML, CSS, JavaScript, custom tokenizer, recursive-descent parser, and JavaScript testing framework.
- **Integrated:** HTML, CSS, JavaScript, and an embeddable calculator component using an approved examination-platform integration mechanism.
- **Version Control:** Git and GitHub.

**Implementation approach:**

1. **Tokenizer:** Convert the input expression into tokens such as numbers, operators, constants, brackets, and scientific functions.
2. **Parser:** Implement operator precedence, unary minus, right-associative powers, brackets, and implicit multiplication.
3. **Evaluator:** Evaluate arithmetic and scientific functions, including trigonometry, logarithms, powers, factorial, and square roots.
4. **Angle Mode:** Support Degree and Radian modes with correct angle conversions.
5. **Formatter:** Display results with up to 12 significant digits and handle floating-point precision.
6. **User Interface:**
   - Standalone: Build the desktop calculator using PySide6.
   - Browser-Based: Build a responsive calculator interface using HTML, CSS, and JavaScript.
   - Integrated: Build an embeddable calculator component that can appear alongside examination questions.
   - Include scientific buttons, expression display, result display, AC, backspace, Ans, and keyboard support where supported.
7. **Error Handling:** Display clear messages for invalid expressions, division by zero, and mathematical domain errors.
8. **Consistency:** Maintain the same mathematical rules, operator precedence, angle conversions, and error-handling behavior across all three versions.
9. **Testing:** Write unit tests for the calculation engine and verify that identical expressions produce consistent results across deployment versions.

**Suggested source code structure:**

```text
Online-Examination-Scientific-Calculator/
├── Standalone/
│   └── Source-Code/
│       ├── main.py
│       ├── calculator_engine.py
│       ├── tokenizer.py
│       ├── parser.py
│       ├── evaluator.py
│       ├── formatter.py
│       ├── requirements.txt
│       ├── tests/
│       │   ├── test_tokenizer.py
│       │   ├── test_parser.py
│       │   └── test_calculator.py
│       └── README.md
│
├── Browser-Based/
│   └── Source-Code/
│       ├── index.html
│       ├── css/
│       │   └── style.css
│       ├── js/
│       │   ├── main.js
│       │   ├── calculator_engine.js
│       │   ├── tokenizer.js
│       │   ├── parser.js
│       │   ├── evaluator.js
│       │   └── formatter.js
│       ├── tests/
│       │   └── calculator.test.js
│       └── README.md
│
├── Integrated/
│   └── Source-Code/
│       ├── calculator-component/
│       │   ├── index.html
│       │   ├── calculator.js
│       │   └── calculator.css
│       ├── integration.js
│       └── README.md
│
└── README.md
```
