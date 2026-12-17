# Online Examination Scientific Calculator: Non-Functional Requirements

| ID     | Category            | Requirement                                                                                                                                                                                                 |
| ------ | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFR-01 | Accuracy            | Perform calculations accurately with up to 12 significant digits. Standard mathematical operations and scientific functions must return correct results after rounding.                                     |
| NFR-02 | Performance         | Evaluate expressions of up to 200 characters in less than 50 ms under normal operating conditions.                                                                                                          |
| NFR-03 | Reliability         | Every input must produce a valid numerical result or a clear error message. The application must not crash or display NaN or Infinity.                                                                      |
| NFR-04 | Security            | Use a custom expression parser. Do not use `eval()` or unsafe dynamic code execution. Validate and sanitize all user inputs.                                                                                |
| NFR-05 | Usability           | Provide a simple, exam-friendly interface with clearly labelled scientific function buttons, readable results, and easy-to-use controls.                                                                    |
| NFR-06 | Accessibility       | Support keyboard operation, visible focus indicators, readable labels, clear error messages, and a minimum text contrast ratio of 4.5:1.                                                                    |
| NFR-07 | Compatibility       | Support standalone execution on Windows and macOS, browser-based execution on supported browsers, and integration with compatible examination platforms.                                                    |
| NFR-08 | Maintainability     | Keep the calculation logic separate from the user interface, with well-structured modules and unit tests.                                                                                                   |
| NFR-09 | Responsiveness      | Adapt the calculator layout to different desktop, laptop, and tablet screen sizes while keeping all buttons and the result display usable.                                                                  |
| NFR-10 | Exam Suitability    | Provide quick and reliable calculations with minimal distractions. Avoid unnecessary features such as advertisements, social features, and internet-dependent functionality.                                |
| NFR-11 | Offline Capability  | The standalone version must work without an internet connection. Browser-based and integrated versions should perform calculations locally after the calculator has loaded.                                 |
| NFR-12 | Browser Performance | The browser-based calculator must load quickly and execute mathematical expressions without noticeable delays on supported browsers.                                                                        |
| NFR-13 | Integration         | The integrated calculator must operate alongside examination questions without interfering with question navigation, answer entry, or examination session state.                                            |
| NFR-14 | Data Privacy        | Do not collect, transmit, or store unnecessary personal information or examination responses. Calculator expressions and results should remain local unless explicitly required by an approved integration. |
| NFR-15 | Availability        | The calculator must remain functional throughout its intended examination session without unexpected crashes, freezes, or interruptions.                                                                    |
| NFR-16 | Consistency         | All three deployment versions must use consistent mathematical rules, operator precedence, rounding behavior, and error handling.                                                                           |

## Important Considerations

- **NFR-07:** Compatibility must be tested separately for desktop applications, web browsers, and examination platforms.
- **NFR-11:** Offline functionality is mandatory for standalone mode, whereas browser and integrated modes require initial access to their respective websites or examination platforms.
- **NFR-13:** Examination-platform integration depends on the platform supporting an approved embedding or integration mechanism.
- **NFR-14:** Calculator functionality should not require access to student examination answers or personal data.
