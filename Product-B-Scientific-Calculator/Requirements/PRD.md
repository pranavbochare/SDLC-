# Online Examination Scientific Calculator: Product Requirement Document (PRD)

| Item         | Detail                                                                                                                                                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Product      | Online Examination Scientific Calculator                                                                                                                                                                                   |
| Version      | 1.0                                                                                                                                                                                                                        |
| Goal         | Provide accurate, fast, and reliable scientific calculations through a simple, exam-friendly interface across standalone, browser-based, and integrated examination environments.                                          |
| Users        | School and college students, engineering students, and online examination candidates.                                                                                                                                      |
| Platforms    | Windows, macOS, supported web browsers, and compatible online examination platforms.                                                                                                                                       |
| Assumptions  | Users understand basic mathematical notation and scientific calculator functions. The examination environment permits the use of a scientific calculator.                                                                  |
| Constraints  | No `eval()` or unsafe dynamic execution; no external math libraries; precision limited to IEEE-754 double precision and displayed up to 12 significant digits.                                                             |
| Dependencies | Python, PySide6, Python unit testing framework, and PyInstaller for standalone desktop packaging. Browser-based and integrated versions require suitable web technologies and examination-platform integration support.    |
| Connectivity | Standalone version must work offline. Browser-based and integrated versions require initial access to the website or examination platform but should perform mathematical calculations locally after loading.              |
| Key Features | Basic arithmetic, trigonometric functions, inverse trigonometric functions, logarithms, exponentials, powers, factorial, square roots, constants, and degree/radian modes.                                                 |
| Security     | Mathematical expressions must be evaluated using a custom and safe expression parser. User inputs must be validated, and unsafe code execution must be prevented.                                                          |
| Deployment   | Package as a standalone Windows `.exe` and macOS `.app` application. Deploy the browser-based version through a website and provide the integrated version through an approved examination-platform integration mechanism. |

## Deployment Models

| Model         | Description                                                                         | Deployment                                              |
| ------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Standalone    | Students open the calculator separately while taking an examination.                | Windows `.exe` / macOS `.app`                           |
| Browser-based | Students access the calculator through a website or examination link.               | Web application                                         |
| Integrated    | Calculator appears alongside examination questions within the examination platform. | Embedded web component / supported platform integration |

## Technical Considerations

1. **Standalone Application:** Python and PySide6 are used to develop the desktop application. PyInstaller packages it into Windows `.exe` and macOS `.app` applications.
2. **Browser-Based Application:** A web-compatible frontend and calculation engine are required to provide access through supported web browsers.
3. **Integrated Application:** The calculator must support embedding within compatible examination platforms using an approved integration mechanism.
4. **Calculation Engine:** All three versions must follow the same mathematical rules, operator precedence, rounding behavior, and error-handling approach.
5. **Offline Capability:** The standalone version must work completely offline. Browser-based and integrated versions should execute mathematical calculations locally after loading.
6. **Security:** All mathematical expressions must be evaluated using a custom expression parser without using `eval()` or unsafe dynamic code execution.
