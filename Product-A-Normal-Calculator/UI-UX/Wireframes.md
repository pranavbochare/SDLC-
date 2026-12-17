# Normal Calculator: Stage 4: UI/UX Design

**User Flow:** Open Application → See 0 → Enter Number → Choose Operator → Enter Second Number → Press = → View Result → Clear or Continue.

**Wireframe (Desktop Application – Single Column):**

```text
┌──────────────────────────────┐
│                  12 + 8 =    │  ← Expression line (small, grey)
│                        20    │  ← Main display (large, right-aligned)
├──────────────────────────────┤
│  [ C ] [ ⌫ ] [ % ] [ ÷ ]     │
│  [ 7 ] [ 8 ] [ 9 ] [ × ]     │
│  [ 4 ] [ 5 ] [ 6 ] [ − ]     │
│  [ 1 ] [ 2 ] [ 3 ] [ + ]     │
│  [ ± ] [ 0 ] [ . ] [ = ]     │
└──────────────────────────────┘

Keyboard: 0–9, . , +, -, *, /, %, Enter, Backspace, Esc
```

**Design Decisions:**

- **Layout:** Standard 4-column calculator keypad with a separate expression and result display.
- **Colour Roles:**
  - Digits = Light grey.
  - Functions (C, ⌫, %, ±) = Medium grey.
  - Operators = Blue.
  - Equals = Green.
- **Error Handling:** Display error messages in red text using clear words instead of technical error codes.
- **Display:** Right-aligned numbers with dynamic font sizing for long values and thousands separators for readability.
- **Theme:** Provide light and dark themes.
- **Cross-Platform Design:** Use PySide6 widgets and layouts to maintain a consistent interface on Windows and macOS.
- **Design Tokens:**
  - Button corner radius: 14 px.
  - Button spacing: 10 px.
  - Key height: 58 px.
  - Font: System default font.
  - Display alignment: Right.

**Implementation:** Build the interface using PySide6 widgets, layouts, buttons, and keyboard event handling.
