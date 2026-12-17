# Normal Calculator: Stage 8: Maintenance and Improvement (Challenges and Improvements)

- **Challenges Faced:**
  - Floating-point precision errors (0.1 + 0.2).
  - Different percentage calculations with addition, subtraction, multiplication, and division.
  - Handling different sequences of button presses without crashing.
  - Long numbers overflowing the display.
  - Maintaining compatibility across Windows and macOS.

- **How Solved:**
  - Format results to a maximum of 12 significant digits.
  - Implement operator-dependent percentage calculations as defined in FR-11.
  - Use a state-based calculation engine with unit tests for unusual input sequences.
  - Use dynamic font sizing and scientific notation for very large or small values.
  - Build and test application packages on both Windows and macOS.

- **Known Issues / Limits:**
  - No repeat-equals functionality (e.g., `5 + 3 = =`).
  - No calculation history.
  - No memory functions.
  - No scientific calculations.

- **Feedback Plan:** Collect user feedback through GitHub Issues and a short feedback form after release.

- **Future Enhancements:**
  - Calculation history panel.
  - Memory keys (M+, M−, MR).
  - Repeat-equals functionality.
  - Copy result to clipboard.
  - Keyboard shortcut customization.
  - Additional themes and UI customization.
