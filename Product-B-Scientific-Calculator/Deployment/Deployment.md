# Online Examination Scientific Calculator: Stage 7: Deployment Documentation

- **Build:**
  - Standalone: Package the Python + PySide6 application using PyInstaller.
  - Browser-Based: Prepare the HTML, CSS, and JavaScript files for web hosting.
  - Integrated: Package the calculator component and integration files according to the supported examination platform's requirements.

- **Version control:**
  - Push source code, configuration files, documentation, and release information to GitHub.
  - Maintain separate source-code folders for Standalone, Browser-Based, and Integrated versions.
  - Use Git tags to identify stable releases.

- **Deployment:**
  - Standalone: Generate a Windows `.exe` and macOS `.app` so users can run the calculator without installing Python separately.
  - Browser-Based: Deploy the application using GitHub Pages or another web-hosting service and provide users with a URL or examination link.
  - Integrated: Deploy the calculator component through an approved examination-platform integration mechanism so it appears alongside examination questions.

- **Smoke testing:**
  - `sin(30)` = `0.5` in Deg mode.
  - `√(-4)` displays a clear error message.
  - Switching to Rad mode works correctly.
  - Basic arithmetic and scientific functions produce correct results.
  - Keyboard input and Backspace work correctly.
  - The standalone application runs without an internet connection.
  - The browser-based calculator loads through its URL and performs calculations correctly.
  - The integrated calculator works alongside examination questions without interrupting question navigation or answer progress.
  - Verify that all three versions produce consistent results for the same expressions.

- **Rollback:**
  - Restore the previous stable version using `git revert`.
  - Rebuild the standalone application using PyInstaller.
  - Redeploy the previous stable browser-based version.
  - Restore the previous integrated component and verify its compatibility with the examination platform.
  - Publish the corrected release after smoke testing.

- **Release notes:**

  **v1.0 – Initial Release**
  - Basic arithmetic and scientific functions.
  - Trigonometric and inverse trigonometric functions.
  - Logarithmic and exponential calculations.
  - Deg/Rad modes.
  - Keyboard support and expression editing.
  - Error handling and input validation.
  - Standalone desktop, browser-based, and integrated examination deployment support.
