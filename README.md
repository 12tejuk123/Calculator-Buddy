Beautiful Calculator — Frontend scaffold

What's included
- `index.html` — single-page responsive calculator UI
- `css/styles.css` — modern theme, variables, responsive grid, subtle shadows
- `js/script.js` — click + keyboard handling, safe evaluation, theme toggle
 - `js/script.js` — click + keyboard handling, safe evaluation, theme toggle, memory and history features

How to run
1. Open `index.html` in a browser (double-click, or File → Open in browser).
2. Use mouse or keyboard to calculate. Keyboard keys supported: digits, + - * / ( ) . Enter (=), Backspace, Escape, %

Notes & next steps
- Expression evaluation is validated with a conservative regex before using Function to evaluate. For advanced uses replace the evaluator with a proper expression parser.
- Consider adding unit tests, ARIA improvements, and more themes.

New features added in this update
- Memory: M+, M-, MR, MC (stored in a simple memory register; 'M' indicator appears when memory ≠ 0).
- History: open the history panel with the ≡ button, click a history item to recall the result.
- Button press animations and keyboard key highlighting.

Persistence & tests
- History is persisted to localStorage (key: `calc-history-v1`).
- You can export history from the History panel using the Export button.

Running tests (requires Node.js)
1. Install dev dependencies:

```powershell
npm install
```

2. Run unit tests (Jest):

```powershell
npm test
```

3. Run E2E (Playwright):

```powershell
npx playwright test
```

Note: Playwright will download browser binaries on first run.

Deployment
----------

GitHub Pages (automatic): A GitHub Actions workflow is included to publish the static site on each push to `main`.

- Workflow: `.github/workflows/deploy.yml` will create/update the `gh-pages` branch and publish the repository root.
- Example site URL (when the repo is public and Pages is enabled): https://12tejuk123.github.io/Calculator-Buddy/

Steps after you push to `main`:
1. Open the repository on GitHub and go to the Actions tab to watch the deploy workflow run.
2. When the job finishes it will create/update the `gh-pages` branch; GitHub Pages will serve the branch content.

Alternatives:
- Netlify: Connect the repo and set the publish directory to `/` (or a `dist/` folder if you add a build step).
- Vercel: Import the repository in Vercel and deploy the static site from the project root.

Vercel (one-click)
------------------

You can use Vercel for a one-click deployment. I added a minimal `vercel.json` so Vercel will treat the repo as a static site.

- File: `vercel.json` (static builder config)
- One-click import link (replace or click to import your repo):

[Import to Vercel](https://vercel.com/new/clone?repository-url=https://github.com/12tejuk123/Calculator-Buddy)

Badge (optional):

[![Deploy on Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/12tejuk123/Calculator-Buddy)

When you import the project into Vercel, set the Root Directory to `/` and accept defaults — Vercel will deploy the static files.

Optional improvements I can add:
- Run `npm test` in CI before deploying and cancel deployment on failing tests.
- Build step (e.g., produce a `dist/` folder) and publish only that directory.

License
-------
Use freely for learning and modification.