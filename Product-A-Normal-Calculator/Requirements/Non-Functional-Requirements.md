# Normal Calculator: Non-Functional Requirements

| ID     | Category          | Requirement                                                                                                                    |
| ------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| NFR-01 | Performance       | Display updates within 100 ms of a key press.                                                                                  |
| NFR-02 | Accuracy          | Results are displayed with up to 12 significant digits, without unnecessary floating-point noise.                              |
| NFR-03 | Usability         | Buttons have a minimum size of 44×44 px, with clear colour distinction between digits, operators, and functions.               |
| NFR-04 | Accessibility     | Application supports keyboard operation, visible focus indicators, readable text, and sufficient colour contrast.              |
| NFR-05 | Compatibility     | Application runs on supported Windows desktop systems with the required Python runtime or as a packaged standalone executable. |
| NFR-06 | Reliability       | No valid or invalid sequence of key presses should crash the application or display NaN/Infinity.                              |
| NFR-07 | Maintainability   | Calculation logic must be separate from UI code, and important functions must be documented.                                   |
| NFR-08 | Security          | No use of `eval()` for calculations, no unnecessary network calls, and no storage of user calculation data.                    |
| NFR-09 | Input Limit       | Maximum 15 digits per number, excluding the decimal point and sign.                                                            |
| NFR-10 | Portability       | Packaged application should run independently without requiring a separate Python installation.                                |
| NFR-11 | Offline Operation | All calculator features must work without an internet connection.                                                              |
