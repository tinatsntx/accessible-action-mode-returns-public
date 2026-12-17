# Accessible Action Mode — Returns & Exchanges

**Say what you need. Review one clear plan. Approve when ready.**

Accessible Action Mode is an authenticated returns-and-exchanges demo for the OpenAI WebMCP Challenge. It defaults to deterministic synthetic data and also supports a read-only Shopify development-store source. The agent can understand a conditional multi-item request, but the merchant page remains authoritative about policy, inventory, fees, versions, approval, and simulated execution.

[![CI](https://github.com/tinatsntx/accessible-action-mode-returns-public/actions/workflows/ci.yml/badge.svg)](https://github.com/tinatsntx/accessible-action-mode-returns-public/actions/workflows/ci.yml)

## Working proof

The deterministic order `AAM-2048` contains a blue field jacket, running shoes, and a coffee maker. The hero request resolves to:

- refund the jacket for `$74.00`;
- exchange the shoes for size 9 at `$0.00`, otherwise refund them;
- keep the coffee maker;
- use a free QR drop-off;
- stage only until the signed-in shopper approves the exact plan on the ordinary page.

The normal interface remains usable when WebMCP is unavailable.

## Live demo

Judge-accessible deployment: [Accessible Action Mode — Returns & Exchanges](https://accessible-action-mode-returns.tinatsntx.chatgpt.site/). Open it in the ChatGPT desktop app's built-in browser so ChatGPT can discover its Site Tools. The demo uses fictional order data and keeps all return, exchange, refund, label, and fulfillment effects simulated locally.

Public 2:48 explainer and working demo: [Safer WebMCP Returns & Exchanges — Human Approval Demo](https://www.youtube.com/watch?v=SdPH6nQEkvc).

## Shopify proof status — 2026-08-30

The connector is now authorized to **AAM Returns Test** (`aam-returns-test.myshopify.com`), a Basic Shopify development store with `shop.plan.partnerDevelopment = true`. The fictional `AAM-2048` order is `test:true`, paid, fulfilled, and contains exactly three fictional items. Read-only `returnableFulfillments` and `returnCalculate` evidence produced the jacket `$74.00` refund, the size-9 shoe exchange at `$0.00`, and the coffee-maker keep outcome. This reaches Shopify Levels 1–2.

Levels 3–4 were not attempted, and `returnProcess` was never used. No live return, refund, label, or fulfillment mutation occurred. The Shopify helper has read-only scopes only, and client-credential runtime authorization remains separate from connector authorization.

See the [fixture record](docs/SHOPIFY_TEST_FIXTURE.md) and [verification record](docs/VERIFICATION.md).

## Historical Shopify gate — 2026-08-28

Read-only Shopify MCP discovery found an empty Trial shop with `shop.plan.partnerDevelopment = false`. That failed the required development-store safety gate, so no Shopify write, test fixture, adapter, runtime credential, product-code change, or Site deployment was performed during that historical pass. The later Dev-store proof above supersedes that store state without changing the no-write boundary.

## WebMCP tools

The page registers exactly five tools after its authenticated workspace loads:

1. `get_order`
2. `get_return_exchange_options`
3. `stage_resolution_plan`
4. `get_resolution_plan`
5. `apply_approved_resolution`

There is deliberately no approval, rejection, reset, or stale-state tool. Approval and rejection are ordinary-page controls. Apply revalidates the approved plan and rejects duplicate, expired, stale-order, stale-plan, policy-change, and rejected-plan executions without a second business effect.

## Local development

Requirements: Node.js 22.19+ on the 22.x line or Node.js 24+ and npm.

```bash
npm ci
npm run dev
```

Open `http://localhost:3000`. Local development uses a synthetic identity stored for the browser session; non-local and production requests require the platform identity headers supplied by the hosting environment.

For the browser suite, install the local Chromium binary once:

```bash
npx playwright install chromium
```

## Verification

```bash
npm run typecheck
npm run lint
npm test
npm run test:e2e
npm run build
```

Vitest covers authentication, request validation, deterministic policy, the five tool contracts, the complete historical-to-current D1 migration chain, workspace isolation, approval, stale and expiry guards, atomic exactly-once apply, reset, audit ordering, and indexes. Playwright invokes the actual registered execute closures and also checks the ordinary keyboard/reflow/reduced-motion/axe path.

The short, reproducible walkthrough is documented in the [demo script](docs/DEMO_SCRIPT.md). It shows the verified Shopify development-store reads separately from the local simulated apply boundary; it does not perform a live return, refund, label, inventory, fulfillment, or merchant mutation.

To reproduce the synthetic five-tool screenshot and browser-video capture, start the app on port 3100 in one terminal, then run the capture command in another:

```bash
npm run dev -- --port 3100
npm run capture:submission
```

The capture uses a unique local synthetic identity, invokes the actual registered execute closures, and writes ignored artifacts under `output/submission`. `AAM_DEMO_URL` must be an `http://` or `https://` loopback URL whose host is exactly `localhost`, `127.0.0.1`, or `::1`; credentials, other protocols, and non-loopback hosts are rejected before Chromium launches. Set `AAM_CAPTURE_DIR` to choose another output folder. Do not point the script at a production store or real customer data.

The checked-in screenshot evidence is intentionally curated to `01-order-workspace`, `02-staged-not-submitted`, `03-approval-required`, `05-applied-once`, and `06-duplicate-blocked`. The capture script also generates `04-page-approved` and `07-action-history` locally; those additional frames are not part of the checked-in public evidence set.

Current synthetic, browser, and Shopify development-store evidence is recorded in [docs/VERIFICATION.md](docs/VERIFICATION.md).

## Architecture and boundaries

- Vinext/React, TypeScript, D1/Drizzle, Vitest, Playwright, and `document.modelContext.registerTool(...)`.
- One server-derived synthetic workspace per authenticated principal; resource IDs never select another principal's workspace.
- Integer-minor-unit money, captured order/item/policy/plan versions, expiring plans, ordinary-page approval attribution, atomic D1 apply, idempotency ledger, and ordered audit events.
- Synthetic storefront remains the default judge-safe mode. Read-only Shopify development-store evidence is recorded separately; no real shopper, payment, address, return, refund, fulfillment, label purchase, or production merchant mutation is part of this proof.
- WebMCP augments normal web accessibility; it does not replace it.
- The original Intake Rescue repository and local checkout remain untouched. Immutable migrations `0000`–`0003` remain for safe upgrade compatibility; a fresh database therefore contains empty legacy tables, but the returns runtime uses only the `0004`–`0007` returns domain and seeds no healthcare data.

## Project documents

- [Product requirements](docs/PRD.md)
- [Tool contracts](docs/TOOL_CONTRACTS.md)
- [Technical specification](docs/TECHNICAL_SPEC.md)
- [Accessibility and safety](docs/ACCESSIBILITY_AND_SAFETY.md)
- [Evaluation plan](docs/EVALUATION_PLAN.md)
- [Verification record](docs/VERIFICATION.md)
- [Decision log](docs/DECISION_LOG.md)
- [Shopify path](docs/SHOPIFY_PATH.md)
- [Shopify fixture status](docs/SHOPIFY_TEST_FIXTURE.md)
- [Shopify productization roadmap](docs/SHOPIFY_PRODUCTIZATION_PLAN.md)
- [Usability study plan](docs/USABILITY_STUDY_PLAN.md)
- [Usability results template](docs/USABILITY_RESULTS_TEMPLATE.md)

## License and provenance

Licensed under the [Apache License 2.0](LICENSE).

This project was developed during the WebMCP Challenge. It reuses entrant-owned WebMCP, shared-state, safety, and accessibility infrastructure from the separate Intake Rescue project, while the returns-and-exchanges data model, tool contracts, merchant rules, fixtures, evaluations, and demonstration were newly implemented here. See the [provenance record](docs/PROVENANCE.md) for the complete boundary.

Live Shopify credentials and provider effects are not included in this release; Devpost submission is separate from the repository.
