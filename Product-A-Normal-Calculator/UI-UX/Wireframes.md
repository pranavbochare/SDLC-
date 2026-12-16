# Normal Calculator: Stage 4: UI/UX Design

**User flow:** Open → see 0 → type number → choose operator → type second number → press = → read result → C or continue.

**Wireframe (mobile / desktop, single column):**
```
┌──────────────────────────────┐
│                  12 + 8 =    │  ← expression line (small, grey)
│                        20    │  ← main display (large, right-aligned)
├──────────────────────────────┤
│  [ C ] [ ⌫ ] [ % ] [ ÷ ]     │
│  [ 7 ] [ 8 ] [ 9 ] [ × ]     │
│  [ 4 ] [ 5 ] [ 6 ] [ − ]     │
│  [ 1 ] [ 2 ] [ 3 ] [ + ]     │
│  [ ± ] [ 0 ] [ . ] [ = ]     │
└──────────────────────────────┘
   Keyboard: 0-9 . + - * / % Enter Backspace Esc
```
**Design decisions**
* Standard keypad layout, so users already know it (Jakob's law).
* Colour roles: digits = light grey, functions (C ⌫ % ±) = mid grey, operators = blue, equals = green.
* Error shown in red text in the main display, in words, never a code.
* Display font shrinks for long numbers; thousands separators for readability.
* Light and dark theme follow the system setting.
* Design tokens: radius 14 px, gap 10 px, key height 58 px, font system-ui.
