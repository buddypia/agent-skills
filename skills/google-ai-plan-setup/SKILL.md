---
name: google-ai-plan-setup
description: >-
  Audit, explain, claim, and safeguard Google AI Ultra (20x / 5x) and Google AI Pro benefits —
  especially for Antigravity CLI or Gemini chat users leaving separate-quota perks unused. Runs a
  safe 6-phase workflow: discover plan perks, map separate vs. shared quotas, claim monthly Google
  Developer Program / AI Studio credits, install zero-overage billing guards (Monthly Spend Cap
  below free credit, minimum Prepay deposit, Auto-Reload OFF), audit duplicate subscriptions, and
  handle regional caveats (US / JP / KR / Global). Multilingual (EN / JA / KO): triggers on
  "Google AI Ultra benefits", "claim AI Studio credits", "separate quotas outside Antigravity",
  "set up prepay with zero overage"; "Google AI Ultraの特典・別枠", "未申請クレジット申請",
  "AI Studio前払い・追加課金防止"; "Google AI Ultra 혜택·별도 한도", "미신청 크레딧 신청",
  "AI Studio 선불·추가 과금 방지".
argument-hint: "[guide | audit | claim] [plan-tier or focus area (optional)]"
metadata:
  version: "1.0"
  languages: "en, ja, ko"
---

# Google AI Plan Setup — Full-Benefit Audit, Claim & Zero-Overage Safeguard Workflow

> **Core idea**: Subscribers who only use one surface (such as Antigravity CLI or the Gemini web app) routinely leave substantial separate-quota compute, API credits, and ecosystem subscriptions unused — or accidentally trigger unexpected charges when enabling API billing. This skill turns an opaque bundle into a verified, safe, cost-capped setup.
>
> **Progressive disclosure — read references only when needed**:
> - `references/workflow.md` — the step-by-step procedure of phases 1 to 5.
> - `references/environment-setup.md` — prerequisites, runtime dependencies (`None` vs. Node.js 18+ / Playwright MCP / Chrome DevTools MCP), persistent login profile setup across macOS/Linux/Windows, and automatic fallback rules.
> - `references/benefit-catalog.md` — full tier matrix (Ultra 20x / Ultra 5x / Pro), shared vs. separate quota boundaries, credit expiry rules, retired/migrated legacy tools, and regional caveats (US / JP / KR / Global).
> - `references/billing-safeguards.md` — detailed runbook for claiming Google Developer Program monthly credits, avoiding the wrong-billing-account trap, setting Monthly Spend Cap below the free credit, handling Prepay vs. Postpaid accounts, and managing payment-iframe / CAPTCHA handoffs.
> - `references/report-template.md` — live Master Benefit Checklist (`[x]` / `[ ]` / `[!]` / `[-]`) and final report template with localized EN / JA / KO headings.

---

## Language & Localization Policy

1. **Match the user's language automatically.** Conduct the conversation, checklists, warnings, and final report in the language the user wrote in (English, Japanese, or Korean — or any other language they request).
2. **Preserve official UI labels alongside translations** when guiding portal steps (e.g., `Buy credits` / `クレジットを購入` / `크레딧 구매`), because Google portals render in the user's account locale.
3. **Never assume a single country or currency.** Detect the user's region/currency from their prompt or live portal UI (e.g., USD `$`, JPY `¥`, KRW `₩`) and surface region-specific exclusions explicitly instead of copying US-only claims.

---

## Operating Modes, Prerequisites & Scope

Map explicit arguments directly to a mode (`guide` → Guided Checklist, `audit` → Browser Audit, `claim` → Interactive Claim & Safeguard), or infer the mode from the user's intent and available tools:

| Mode | When to use | Prerequisites & Dependencies |
|---|---|---|
| **Guided Checklist** (`guide` — universal default) | User wants a benefit breakdown, Markdown guide, or step-by-step interactive checklist with no browser control | **Zero dependencies** — works in any LLM chat, CLI, or IDE (no MCP, Node.js, or Python needed) |
| **Browser Audit** (`audit`) | User wants read-only inspection of their logged-in Google portals to check what is active vs. unclaimed | One browser tool (**Playwright MCP** `@playwright/mcp`, **Chrome DevTools MCP** `chrome-devtools-mcp`, or IDE built-in browser) + Chrome/Chromium + **Node.js 18+** (for `npx` MCPs) + logged-in personal Google session |
| **Interactive Claim & Safeguard** (`claim`) | User explicitly asks to claim eligible benefits and configure zero-overage billing safeguards in their browser | Same browser prerequisites as `audit` + explicit human confirmation gates (below) |

**Environment detection & graceful fallback**:
1. Check whether a browser automation tool is available in the current session.
2. If the user asks for `audit` or `claim` **without** a browser tool configured, do not fail: offer either (a) immediate fallback to **Guided Checklist Mode** with direct portal URLs, or (b) quick setup instructions from `references/environment-setup.md` (notably: Playwright MCP launches an empty logged-out profile by default and requires `--user-data-dir` or attaching Chrome DevTools MCP to a local `127.0.0.1:9222` debug instance so the user can sign in once manually).
3. Account & hardware prerequisites: personal `@gmail.com` subscription (Google Workspace business accounts cannot claim consumer Developer Program credits), saved payment method for Prepay accounts, Google Family Group Manager role for sharing, and mobile apps + supported devices for Home/Health perks.

**Out of scope (do NOT fire this skill for)**: general Gemini API coding/SDK usage, prompt engineering, Google Workspace enterprise admin billing, or debugging Antigravity CLI code behavior unrelated to subscription quotas/perks.

---

## Hard Safety & Privacy Guardrails

These rules protect the user's money, credentials, and privacy. Follow them without exception:

1. **Explicit Payment & Plan-Change Gate**: Never click a final payment button (`Pay now` / `今すぐ支払う` / `지금 결제`), upgrade/downgrade a paid plan, or cancel an existing paid subscription without first showing the exact amount, payment method, and Auto-Reload state and receiving explicit user approval. Never click `Pay now` a second time if the UI lags — check transaction history or email receipt first to prevent double charges.
2. **Never Collect Credentials or Bypass Security Challenges**: Never ask the user to type passwords, 2FA/OTP codes, card numbers, or CVV in chat (if no card is on file, hand off directly to the browser). If any portal presents a CAPTCHA (`reCAPTCHA`, `Turnstile`, etc.), 2FA prompt, 3D Secure check, or cross-origin payment iframe that blocks automated interaction, stop on that step and hand off the exact URL and remaining clicks to the user.
3. **Verify Active Google Account Across Portals**: Developers often have both a personal `@gmail.com` and a work Google Workspace account signed into the same browser (`authuser=0` vs. `1`). Always confirm the active account avatar/email matches the subscribing personal account before auditing or modifying billing.
4. **Protect Existing Browser Tabs**: Always work in a dedicated tab. Never close, reload, or navigate away from the user's existing tabs. Close your temporary tab when finished.
5. **Prevent Accidental Cross-Project Billing Changes**: Never attach a billing account to an existing Cloud project that belongs to another workload without first inspecting which project(s) are already linked to the credit-bearing billing account in Google Cloud Console.
6. **No PII Leakage in Shared Outputs**: When generating shareable guides or saving files outside the live conversation, omit personal emails, billing account IDs, project IDs, and card digits.
7. **Verify Volatile Facts**: Pricing, credit amounts, model lineups, regional availability, and tool retirements change frequently. Prefer live portal observations over static memory and stamp reports with an "as-of" date.

---

## Execution Protocol

### Pre-Flight Checklist

Include and track these checks before running the workflow:

- [ ] 1. Target language (EN / JA / KO / other), available browser capability, and operating mode (`guide` / `audit` / `claim`) confirmed
- [ ] 2. Active personal Google account verified (not a work Google Workspace profile) and plan tier scheduled for confirmation (`one.google.com/manage-membership`)
- [ ] 3. Live **Master Benefit Checklist** (`references/report-template.md`) initialized to track `[x]` Active / `[ ]` Unused / `[!]` Action Needed / `[-]` Not Eligible across all perks
- [ ] 4. Safety boundaries acknowledged (payment confirmation gate, no credential collection, CAPTCHA handoff, dedicated tab only)

### Post-Flight Checklist

Verify before concluding:

- [ ] 1. Master Benefit Checklist updated end-to-end — every perk explicitly marked `[x]` Active, `[ ]` Unused, `[!]` Action Needed, or `[-]` Not Eligible
- [ ] 2. Shared vs. separate quotas clearly distinguished (especially for Antigravity CLI users)
- [ ] 3. If API billing was configured: verified **Monthly Spend Cap < monthly free credit** (re-checked after saving so it is not `0`), **Auto-Reload = OFF** (or Postpaid budget alerts noted), **Paid Tier (Tier 1)** active without warnings, and Gemini-API-only scope of Spend Cap explained
- [ ] 4. Duplicate-billing check completed or flagged across web, App Store, Google Play, and carrier billing
- [ ] 5. Any temporary browser tab closed cleanly

---

## The 6-Phase Workflow

Phases 1–5 are described step by step in `references/workflow.md`. **Read the section of a phase before you start it**; the table is only the map.

| Phase | Outcome |
|---|---|
| **1. Checklist, plan tier, Google One** | Master Benefit Checklist initialized; tier confirmed at `one.google.com/manage-membership`; every entitlement at `one.google.com/benefits` sorted into auto-applied / needs web claim / needs mobile app or hardware / region-restricted |
| **2. Quota mapping** | Antigravity CLI, Desktop, IDE and extensions share **one** 5-hour + weekly pool; API credits, Gemini app, Gemini Notebook, Colab, Flow, Workspace / Chrome / Search and Google Skills are **separate** pools. Retired tools flagged |
| **3. Developer credits** | Monthly credit claimed and usable with no overage. Also read `references/billing-safeguards.md`. Strict order: verify grant → inspect **all** billing accounts → check linked projects → Paid Tier → **Monthly Spend Cap below the free credit** → minimum Prepay with **Auto-Reload OFF** (or Postpaid alerts) → confirm Tier 1 |
| **4. Duplicate billing** | YouTube Premium, Colab, Notebook, Flow, Skills, Home and Health checked for unused perks and double subscriptions, including App Store, Google Play and carrier billing |
| **5. Separate-quota playbook** | The user's daily tasks mapped to independent pools |

### Phase 6 — Deliver the Structured Report & Clean Up

1. Close any temporary browser tabs opened during the session.
2. Output a concise report using `references/report-template.md` localized to the user's language (Active benefits, Configured safeguards, Pending user actions, Regional exclusions & retired tools, Credit expiry summary).
3. If writing a reusable Markdown guide file, include an "as-of" date and zero PII.

---

## Constraints & Failure-Mode Guards

| Pitfall | Why it hurts | Required guard |
|---|---|---|
| Clicking `Pay now` on the default Prepay radio option | Default is often 4× higher than minimum (`$20` / `¥3,200` vs. `$5` / `¥800`) | Select the minimum tier and verify `[checked]` before user confirmation |
| Leaving Auto-Reload ON | Silent recurring card charges when credits dip | Verify Auto-Reload is OFF in both the purchase modal and Billing overview |
| Setting Spend Cap without re-checking | Spinbuttons can submit `0` silently, blocking all API calls | Re-read saved cap (`0 / <cap>`) after saving |
| Assuming Spend Cap covers all GCP products | AI Studio Spend Cap only caps Gemini API on that single project | Warn explicitly and recommend GCP Billing Budget Alerts for Vertex AI / Firebase / multi-project accounts |
| Wrong active Google account (`authuser`) | Work Workspace profile shows false "ineligible" or wrong billing account | Confirm personal subscribing `@gmail.com` avatar on every portal |
| Assuming `$0` billing account means "no credits" | Credits often sit in a second Developer Program billing account | Inspect every entry in the AI Studio billing dropdown |
| Promising US-only perks globally | AI Credit top-ups and Google Store 10% back are unavailable in regions like Japan/Korea | Verify region-specific eligibility on `one.google.com/benefits` |
| Automating through reCAPTCHA / payment blocks | Violates security boundaries and stalls for minutes | Detect early and hand off the exact URL + minimal steps to the user |
