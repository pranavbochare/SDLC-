# Normal Calculator: Stage 5: Development Approach and Technology Stack

* **Approach:** Separate **logic** from **UI**. `calc-engine.js` is a pure function `reduce(state, action)`; `app.js` only connects buttons and keys to it; `style.css` handles looks. Small commits per feature.
* **State:** current entry, previous operand, operator, expression text, flags (overwrite, justEvaluated, error).
* **Key logic:** chaining evaluates the pending operation first; percent depends on the operator; results go through `toPrecision(12)`; division checks the divisor before computing.
* **Folder:** `Source-Code/` → `index.html`, `style.css`, `calc-engine.js`, `app.js`.
* **Definition of done per feature:** code written, reviewed, its test cases pass, requirement ID noted in the commit message.
