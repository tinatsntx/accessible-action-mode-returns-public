# Verification record

## Release boundary

Accessible Action Mode exposes exactly five WebMCP tools for a fictional returns-and-exchanges workflow. Shopify development-store access is read-only. Staging, ordinary-page approval, audit history, and apply are isolated application behavior, and apply is labeled `simulated_only`. This release cannot issue a real refund, reserve real inventory, create a shipping label, change fulfillment, or contact a merchant.

## Automated verification

The release suite contains Vitest cases across unit and integration files plus Playwright browser tests. Run it with:

```bash
npm ci
npm run typecheck
npm run lint
npm test
npx playwright install chromium
npm run test:e2e
npm run build
```

The suite covers authentication, validation, deterministic integer-money policy, the five exported tool contracts, migration compatibility, workspace isolation, page-only approval, stale and expiry guards, content-tamper rejection, atomic exactly-once apply, duplicate blocking, audit ordering, indexes, Shopify read adapters, WebMCP descriptor discovery, keyboard operation, reflow, reduced motion, and an axe accessibility scan. Additional coverage verifies aggregate provider timeouts and response-byte limits, shared-source single-flight, bounded audit/demo/control ledgers, and terminal-only plan reclamation.

The public repository's GitHub Actions workflow runs the same typecheck, lint, test, browser-test, and production-build sequence on every push; the published job is the source of truth for the latest test counts.

## Browser journey

The verified `AAM-2048` journey discovers exactly these five tools:

1. `get_order`
2. `get_return_exchange_options`
3. `stage_resolution_plan`
4. `get_resolution_plan`
5. `apply_approved_resolution`

The application reads order and option data, stages a `$74.00` jacket refund, a size-9 shoe exchange at `$0.00`, and a coffee-maker keep decision. Apply before ordinary-page approval fails. After page approval, the simulated plan applies once. A duplicate apply is rejected without a second effect.

## Data and privacy

The repository contains no runtime credentials, access tokens, real customer records, addresses, phone numbers, payment-card data, or production merchant effects. Test credentials and identities use explicit fictional placeholders. Private hosting metadata and local environment files are intentionally excluded.

## 2026-12-17 security patch verification

Local synthetic tests ran in an isolated Linux checkout with Node.js 24.24.0 and npm 11.21.3. The clean install, type check, lint, production build and all 111 unit and integration tests passed. Both the full and production-only npm audits reported zero known vulnerabilities. Both Geist font files and their license were present in the local build.

Both Playwright journeys passed with Chromium 158. The runner used a loopback-only network interface description because adapter enumeration was unavailable. The WebMCP test used the repository's registration shim and checked the displayed deadline, $74 refund, approval requirement and duplicate rejection. The fallback journey covered keyboard use, narrow-screen reflow, reduced motion and axe. Additional integration tests covered expiry, explicit reset, legacy orders and inconsistent item deadlines.

This run did not cover a live merchant, a deployed site, the ChatGPT in-app browser, manual screen-reader testing, manual 200% zoom or GitHub-hosted CI.
