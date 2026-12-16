# Normal Calculator: Stage 8: Maintenance and Improvement (Challenges and Improvements)

* **Challenges faced:** floating-point errors (0.1 + 0.2); different meaning of % with + and ×; handling every key order without crashing; long numbers overflowing the display.
* **How solved:** rounding to 12 significant digits; operator-dependent % rule documented in FR-11; state-machine reducer with tests for odd sequences; dynamic font size and exponent form.
* **Known issues / limits:** no repeat-equals (5 + 3 = = ), no history or memory.
* **Feedback plan:** GitHub Issues template + short user form after release.
* **Future enhancements:** history panel, memory keys (M+, M−, MR), repeat-equals, copy result, haptic feedback on mobile, installable PWA.
