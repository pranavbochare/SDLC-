# Normal Calculator: Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Performance | Display updates within 100 ms of a key press |
| NFR-02 | Accuracy | Results rounded to 12 significant digits |
| NFR-03 | Usability | Buttons ≥ 44×44 px touch target; clear colour distinction between digits, operators and functions |
| NFR-04 | Accessibility | Keyboard operable; visible focus; ARIA labels; display announced to screen readers; contrast ≥ 4.5:1 (WCAG AA) |
| NFR-05 | Compatibility | Latest 2 versions of Chrome, Edge, Firefox, Safari; screen widths 320 px and above |
| NFR-06 | Reliability | No sequence of key presses crashes the app or shows NaN/Infinity |
| NFR-07 | Maintainability | Calculation logic separate from UI code; each function documented |
| NFR-08 | Security | No eval(); no network calls; no data stored |
| NFR-09 | Input limit | Max 15 digits per number |
