# Project agent instructions

Read `README.md`, `CHANGELOG.md`, and `docs/DEVELOPMENT.md` before changing code.

This is a static HTML and CSS site with no build step. Keep the English and German pages consistent when shared content changes.

After every task:

1. Add a dated row to `docs/DEVELOPMENT.md` under **Build log**.
2. Add every error to **Errors and fixes** with the exact message, cause, fix, and proof.
3. Add the change to `CHANGELOG.md` under **Unreleased**.
4. If the UI changed, capture a new screenshot in `docs/screenshots/` and update the **Screenshots** section.
5. Update the README screenshot when the main view changed.
6. Check both language pages and the mobile layout.
7. Run the hub audit script `Test-ProjectStandards.ps1` before committing.
8. Commit and push completed changes to `origin`. Report the branch and commit hash.

Never fake a screenshot, a test result, or a build log entry. Never commit secrets, tokens, or personal data in screenshots.
