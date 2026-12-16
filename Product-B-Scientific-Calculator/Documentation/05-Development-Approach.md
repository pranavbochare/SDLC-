# Scientific Calculator: Stage 5: Development Approach and Technology Stack

* **Approach:** Build bottom-up and test each layer: (1) **tokenizer** (numbers, operators, brackets, names; normalises × ÷ − π √); (2) **parser** with one function per precedence level; (3) **evaluator** with function table and angle conversion; (4) **formatter** (12 significant digits, exponent form, −0 → 0); (5) **UI** (button insertion, backspace, preview, mode toggle, keyboard).
* **Grammar (simplified):**
  `expr = term {(+|−) term}`; `term = unary {(×|÷|implicit) unary}`; `unary = (−|+) unary | power`; `power = primary [^ unary]`; `primary = number | constant | function "(" expr ")" | "(" expr ")"`.
* **Angle handling:** Deg mode converts argument × π/180 for trig and result × 180/π for inverse trig.
* **Folder:** `Source-Code/` → `index.html`, `style.css`, `sci-engine.js`, `app.js`.
