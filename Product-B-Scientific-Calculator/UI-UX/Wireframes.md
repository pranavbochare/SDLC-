# Online Examination Scientific Calculator: Stage 4: UI/UX Design

## User Flow

Choose Deg/Rad → Build expression using scientific buttons or keyboard → View live preview → Press `=` → Display final result.

- Errors appear beneath the expression with clear messages.
- The expression remains editable after an error.
- The user can continue calculations using the previous result through Ans.
- The calculator remains accessible without interrupting the examination interface.

## Wireframe (5-Column Grid)

```text
┌──────────────────────────────────────┐
│ DEG                      sin(30)+2 = │  ← Mode badge + history line
│ 2×sin(30)+√(16)                      │  ← Main expression
│                              = 5     │  ← Live preview / error message
├──────────────────────────────────────┤
│ [2nd][DEG][ ( ][ ) ][ ⌫ ]            │
│ [sin][cos][tan][log][ ln]            │  2nd → asin acos atan 10^x e^x
│ [ √ ][ x²][ xʸ][ π ][ e ]            │
│ [ 7 ][ 8 ][ 9 ][ ÷ ][ AC]            │
│ [ 4 ][ 5 ][ 6 ][ × ][Ans]            │
│ [ 1 ][ 2 ][ 3 ][ − ][    ]            │
│ [   0   ][ . ][ + ][  =  ]           │  (= spans two rows)
└──────────────────────────────────────┘
```
