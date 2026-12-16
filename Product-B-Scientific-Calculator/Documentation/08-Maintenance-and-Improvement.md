# Scientific Calculator: Stage 8: Maintenance and Improvement (Challenges and Improvements)

* **Challenges faced:** precedence and associativity (power is right-associative; unary minus binds looser than power); floating-point trig noise; undefined values (tan 90°); ambiguous syntax (`2e3`, implicit multiplication); keeping function-name buttons and backspace consistent.
* **How solved:** recursive-descent grammar with one level per precedence; snap values < 1e-12 to 0 and round to 12 digits; explicit cos-threshold check for tan; documented parsing rules; backspace removes whole function tokens.
* **Known limits:** no factorial, percent or hyperbolic functions; no cursor positioning inside the expression; double precision only.
* **Feedback plan:** GitHub Issues with a "calculation wrong" template requiring input, mode and expected value.
* **Future enhancements:** cursor editing, history, factorial (n!), hyperbolic functions, nth root, variables and memory, fractions, copy/paste, installable PWA.
