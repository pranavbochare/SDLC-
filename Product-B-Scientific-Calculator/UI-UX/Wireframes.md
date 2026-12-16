# Scientific Calculator: Stage 4: UI/UX Design

**User flow:** Choose Deg/Rad → build expression with buttons or keyboard → see live preview → press = → result; errors appear beneath the expression and the expression stays editable.

**Wireframe (5-column grid):**
```
┌──────────────────────────────────────┐
│ DEG                      sin(30)+2 = │  ← mode badge + history line
│ 2×sin(30)+√(16)                      │  ← main expression
│                              = 5     │  ← live preview / error message
├──────────────────────────────────────┤
│ [2nd][DEG][ ( ][ ) ][ ⌫ ]            │
│ [sin][cos][tan][log][ ln]            │  2nd → asin acos atan 10^x e^x
│ [ √ ][ x²][ xʸ][ π ][ e ]            │
│ [ 7 ][ 8 ][ 9 ][ ÷ ][ AC]            │
│ [ 4 ][ 5 ][ 6 ][ × ][Ans]            │
│ [ 1 ][ 2 ][ 3 ][ − ][    ]            │
│ [   0   ][ . ][ + ][  =  ]           │  ( = spans two rows )
└──────────────────────────────────────┘
```
**Design decisions**
* Function keys in the top rows, number pad bottom-right (matches physical scientific calculators).
* Pressing a function inserts `sin(` so the user only needs to type the argument.
* Deg/Rad toggle shows the current mode on the key and as a badge on the display.
* The 2nd key swaps labels visibly, so state is never hidden.
* Errors: red text under the expression with a plain-English message (e.g. "Square root of a negative number"); the expression is NOT cleared.
* Dark/light theme from system; monospace-style tabular numerals.
