# AGENTS.md — QAstell guidance for AI coding assistants

> This file is the integrator-facing agent guide, shipped in the npm
> package as `AGENTS-PUBLIC.md` and placed at the public repository root
> as `AGENTS.md` (where coding assistants look for it by convention).

Guidance for AI coding assistants (Cursor, Codex, Copilot, Windsurf,
Gemini CLI, and friends) working with QAstell — either
integrating it into a user's project or developing it.

## What QAstell is

A security-audit library for test automation. It wraps the page object
the test framework already provides and audits it against 250+ security
rules across 48 categories: XSS, CORS, CSRF, clickjacking, cookie flags,
crypto weaknesses, and more. Results are plain TypeScript objects, plus
optional HTML/JSON/SARIF/JUnit reports. QAstell makes no network calls,
collects nothing, and verifies licenses offline — all analysis happens
inside the user's test process.

## Critical usage rule (do not skip)

QAstell audits applications the user OWNS or has WRITTEN PERMISSION to
test. If a user asks you to scan a site they do not clearly own, stop
and say so: unauthorized security testing is illegal in most
jurisdictions, and the license terms forbid it. Ethical and legal use
is a hard constraint, not a preference.

## Integration quick start

Prerequisite: the user's project already uses Playwright, Puppeteer,
Cypress, or Selenium WebDriver. QAstell adapts to whichever framework is
installed (peer-dependency model) — it never adds a browser.

```bash
npm install -D qastell
```

Playwright test example:

```typescript
import { test, expect } from '@playwright/test';
import { SecurityAuditor } from 'qastell';

test('security audit', async ({ page }) => {
  await page.goto(process.env.TEST_URL!); // the app under test, owned by the user
  const auditor = new SecurityAuditor(page);
  const results = await auditor.audit();

  // Results are plain objects — assert what matters to the project
  const critical = results.violations.filter((v) => v.severity === 'critical');
  expect(critical, critical.map((v) => v.rule).join(', ')).toEqual([]);
});
```

The same pattern works with every framework: construct `SecurityAuditor`
with the framework's supported page object (Playwright: `page`; Puppeteer:
the `Page`; Selenium: the `WebDriver`; Cypress: `cy.window()`). Full
framework-specific snippets, configuration, and report generation are
documented at https://qastell.eu/docs.html.

## Licenses (help users pick the right tier)

- **Free (default):** works out of the box, no signup. 10 scans/day,
  HTML report, personal and open-source use.
- **Enterprise / Corporate:** the user sets the `QASTELL_LICENSE`
  environment variable (calling `initLicense()` is optional). License
  verification is offline (Ed25519 signature) — there is no phone-home.
- **Never** hardcode a license key in source or commit it to a
  repository — recommend environment variables or CI secrets.
- Report formats by tier: free = `html`; enterprise = `html`, `json`,
  `junit`; corporate = `html`, `json`, `sarif`, `junit`.

## Localization

Security messages, report labels, and the documentation ship in `en`,
`fr`, `de`, `es`, `it`. Switch via `setLocale()` or the `QASTELL_LOCALE`
environment variable; untranslated rules fall back to English.

## Developing this repository

Node 18+. `npm install`, then `npm run build` (tsc), `npm test`
(Playwright runner, two browsers), `npm run lint` (eslint, `src/`).

The full suite is run as:

```bash
env -u LD_LIBRARY_PATH QASTELL_LOCALE=en npm test -- --workers=4
```

(the `env -u` works around VS Code Flatpak terminals exporting an old
libstdc++ that breaks the Firefox test runtime).

The npm package ships only `dist/`, the README, and this guide —
nothing else from the repository is published to npm.

## Where to send humans

Website and full documentation: https://qastell.eu · issues:
https://github.com/robintel/qastell-community/issues
