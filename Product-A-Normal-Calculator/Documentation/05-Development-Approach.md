# Normal Calculator: Stage 5: Development Approach and Technology Stack

- **Approach:** Separate calculation logic from the user interface. `calculator-engine.py` handles calculations and application state, while `main.py` manages the PySide6 interface, buttons, and keyboard events. Use small Git commits for each feature.

- **State:** Current entry, previous operand, pending operator, expression text, and flags (overwrite, just evaluated, error).

- **Key Logic:**
  - Chained operations evaluate the pending operation first (left-to-right).
  - Percentage calculation depends on the pending operator.
  - Results are formatted to a maximum of 12 significant digits.
  - Division checks the divisor before performing the calculation.
  - Invalid calculations display appropriate error messages.
  - Keyboard events are handled through PySide6 event handling.

- **Folder Structure:**

```text
Source-Code/
├── main.py
├── calculator-engine.py
├── requirements.txt
└── README.md
```

- **Definition of Done per Feature:**
  - Code implemented.
  - Calculation logic and UI reviewed.
  - Related unit test cases pass.
  - Corresponding functional requirement ID documented in the Git commit message.
