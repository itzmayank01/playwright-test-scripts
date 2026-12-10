# Playwright test scripts

An end-to-end test that drives [Excalidraw](https://excalidraw.com) in Chromium with [Playwright](https://playwright.dev), the way a user would: drawing shapes on the canvas step by step.

## Run it

```bash
npm install
npx playwright install chromium
npx playwright test
```

The test is in `tests/excalidraw.spec.ts`. It runs against the live site, so it needs an internet connection.

Screenshots and videos are recorded for every run. Open the HTML report with:

```bash
npx playwright show-report
```
