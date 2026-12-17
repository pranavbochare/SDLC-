# Online Examination Scientific Calculator: Stage 1: Ideation

- **Problem:** Students appearing for online examinations need a reliable scientific calculator to solve mathematical problems involving trigonometry, logarithms, powers, square roots, and complex expressions. Basic calculators do not support these advanced operations, making scientific calculations difficult. Examination environments may provide calculators separately, through browser links, or directly within the examination platform.

- **Purpose:** Develop an examination-friendly scientific calculator that evaluates mathematical expressions accurately and quickly, supports degree and radian modes, and provides a simple interface suitable for online examinations. The calculator should support standalone, browser-based, and integrated examination-platform usage.

- **Users:** School and college students, engineering students, competitive examination candidates, and candidates appearing for online examinations.

- **Concept:** An examination-friendly scientific calculator where users can enter mathematical expressions using on-screen buttons or a keyboard, view the expression, and press `=` to get the result instantly. The calculator can operate as a standalone application, through a browser-based website or examination link, or as an integrated component within an examination platform.

- **In Scope:**
  - Basic arithmetic: addition, subtraction, multiplication, and division.
  - Trigonometric functions: sin, cos, tan.
  - Inverse trigonometric functions: sin⁻¹, cos⁻¹, tan⁻¹.
  - Logarithmic functions: log and ln.
  - Exponential functions: exp.
  - Square root and square operations.
  - Power calculations.
  - Factorial (n!).
  - Parentheses and mathematical expression evaluation.
  - Constants: π and e.
  - Degree and radian modes.
  - Correct mathematical operator precedence.
  - Clear and delete operations.
  - Keyboard input support wherever supported by the deployment environment.
  - Previous result (Ans) support.
  - Clear error messages for invalid calculations.
  - Fast and reliable calculations during examinations.
  - Simple, distraction-free examination interface.
  - Standalone application operation without internet connectivity.
  - Browser-based calculator access through a website or examination link.
  - Integration with examination platforms.
  - Responsive interface for supported screen sizes.
  - Consistent calculation accuracy across all supported deployment types.
  - Compatibility with supported browsers and operating systems.

- **Out of Scope:**
  - Graph plotting.
  - Complex number calculations.
  - Matrix operations.
  - Equation solving.
  - Unit and currency conversion.
  - Exam monitoring or proctoring features.
  - Student authentication and examination management.
  - Unnecessary advertisements and social features.
  - Internet-dependent calculation functionality.
  - Automatic submission of calculator results to examination platforms.
  - Advanced statistical and symbolic mathematics.

- **Success Criteria:**
  - `2 + 3 × 4 = 14`.
  - `sin(30°) = 0.5`.
  - `−2² = −4`.
  - `√16 = 4`.
  - `log(100) = 2`.
  - `2^3 = 8`.
  - `5! = 120`.
  - Degree and radian modes produce correct results.
  - Previous calculation results can be reused using `Ans`.
  - Invalid mathematical expressions display clear error messages.
  - Division by zero and invalid function inputs are handled without crashing.
  - Calculations are completed quickly and accurately.
  - Standalone version works independently without an internet connection.
  - Browser-based version works through supported browsers and examination links.
  - Integrated version works alongside examination questions without disrupting the examination interface.
  - Core mathematical operations produce consistent results across all three deployment scenarios.
  - The interface remains simple, responsive, and easy to use during examinations.

**Deployment scenarios:** (1) standalone application, (2) browser-based calculator accessed through a website or examination link, and (3) calculator integrated into an examination platform.

**Note:** Internet connectivity may be required to initially access a browser-based calculator or examination platform, but mathematical calculations should execute locally wherever technically possible. Standalone offline operation applies specifically to the standalone version.
