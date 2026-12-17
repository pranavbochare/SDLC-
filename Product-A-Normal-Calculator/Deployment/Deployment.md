# Normal Calculator: Stage 7: Deployment Documentation

1. Push the `Source-Code/` folder to the GitHub repository `main` branch.
2. Build the standalone application using PyInstaller.
   - **Windows:** Generate a `.exe` executable.
   - **macOS:** Generate a `.app` application package.
3. Test the generated application on the respective operating systems.
4. Distribute the application through GitHub Releases by uploading the Windows and macOS packages.
5. **Smoke Test:**
   - `12 + 8 = 20`
   - `5 ÷ 0` displays the appropriate error message.
   - Keyboard input works correctly.
   - Application launches without an internet connection.
6. **Rollback:** If a release has issues, restore the previous stable version using Git (`git revert <commit>`), rebuild the application, and publish the corrected release.

- **Requirements to Run:** Supported Windows or macOS system. No browser, internet connection, or separate Python installation required when using the packaged application.
- **Release Notes:** v1.0 – First release of the standalone Normal Calculator for Windows and macOS.
