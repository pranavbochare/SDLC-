# Normal Calculator: Stage 5: Source Code

Add the implementation here using Python and PySide6. Organize the code into separate files for calculation logic and the desktop user interface.

**Technology:** Python, PySide6 (Qt), Python `unittest`, and PyInstaller.

**Source Code Structure:**

```text
Source-Code/
├── main.py
├── calculator-engine.py
├── requirements.txt
└── README.md
```

**Implementation Guidelines:**

- Keep calculation logic separate from UI code.
- Implement all Must-have functional requirements.
- Handle invalid inputs and division-by-zero errors.
- Support keyboard input.
- Ensure the application works offline on Windows and macOS.
- Write unit tests for calculation logic.

**Git Commit Examples:**

```bash
feat: digit input FR-01
feat: decimal handling FR-02
feat: addition operation FR-03
feat: percentage calculation FR-11
fix: floating-point precision FR-16
test: calculator error handling FR-12
```
