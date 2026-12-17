# Online Examination Scientific Calculator: Stage 3: Planning

- **Technology stack:**
  - **Standalone Desktop:** Python for calculation logic, PySide6 for desktop UI, custom tokenizer and recursive-descent parser (grammar: expression → term → unary → power → primary), Python `unittest` for unit testing, and PyInstaller for packaging.
  - **Browser-Based:** HTML, CSS, and JavaScript for the web interface and calculation engine. Use the same mathematical rules and custom expression parsing approach as the desktop version.
  - **Integrated Examination Calculator:** HTML, CSS, and JavaScript for embedding the calculator into compatible examination platforms using an approved integration mechanism.
  - **Version Control:** Git and GitHub for source code management and collaboration.

- **Resources:** 1 developer; reference: mathematical tables and standard scientific calculation values for expected results; VS Code, Python, PySide6, JavaScript, supported web browsers, Git/GitHub, and Windows/macOS testing environments.

- **Timeline (10 working days):**

| Day | Stage                            | Milestone                                                                                                                   |
| --- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 1   | Ideation + Requirements          | M1: Product requirements and functional specifications approved                                                             |
| 2   | Planning + UI/UX                 | M2: Wireframes for standalone, browser-based, and integrated calculator approved                                            |
| 3–4 | Calculation Engine Development   | M3: Custom tokenizer, parser, and scientific functions implemented and unit tested                                          |
| 5–6 | Standalone Development           | M4: Python and PySide6 desktop calculator completed                                                                         |
| 7   | Browser-Based Development        | M5: Browser-based calculator completed and tested                                                                           |
| 8   | Examination Platform Integration | M6: Calculator integrated into a compatible examination environment                                                         |
| 9   | Testing and Fixes                | M7: All Must-priority functional and non-functional tests pass                                                              |
| 10  | Deployment + Documentation       | M8: Windows `.exe`, macOS `.app`, and browser-based version packaged and ready for use; integration documentation completed |
