# Normal Calculator: Stage 7: Deployment Documentation

1. Push `Source-Code/` to GitHub repo `main`.
2. GitHub → Settings → Pages → Source: *Deploy from branch*, branch `main`, folder `/ (root)` (or `/docs`).
3. Wait about 1 minute; open `https://<username>.github.io/<repo>/Product-A-Normal-Calculator/Source-Code/`.
4. **Smoke test on the live URL:** 12 + 8 = 20; 5 ÷ 0 shows the error; keyboard works.
5. **Rollback:** `git revert <commit>` and push; Pages republishes the previous version.
* **Requirements to run:** any modern browser, internet only for the first load.
* **Release notes:** v1.0, first release.
