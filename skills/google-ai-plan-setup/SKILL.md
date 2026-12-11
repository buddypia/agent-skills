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

### Phase 1 — Initialize Master Checklist, Plan Tier & Google One Discovery

Start by establishing what the user already uses vs. has not touched yet, so effort focuses on high-value gaps.

1. **Initialize the Master Benefit Checklist** from `references/report-template.md` (localized to EN / JA / KO) using the four markers: `[x]` Active/Using, `[ ]` Unused/Dormant, `[!]` Action Needed, `[-]` Not Eligible/Skip.
   - In **Guided Mode** (no browser tool): briefly confirm with the user which perks they already use (`[x]`) and which they have never opened (`[ ]`), then prioritize `[ ]` and `[!]` items.
   - In **Browser Audit / Claim Mode**: update each checklist item live as you inspect each portal across Phases 1–4.
2. Open `https://one.google.com/manage-membership` (confirming the subscribing personal account) to verify the active plan tier (e.g., Google AI Ultra 20x / 30 TB, Ultra 5x / 20 TB, or Google AI Pro) and billing cycle.
3. Open `https://one.google.com/benefits` to inspect every entitlement currently offered in the user's region.
4. Classify each benefit into four buckets (see `references/benefit-catalog.md`):
   - **Auto-applied on web**: Gemini app, Gemini Notebook, Google Flow, Colab, Workspace Gemini, Google Meet extended calls, Google Calendar appointment schedules, YouTube Premium Family (where eligible).
   - **Requires web claim or billing setup**: Google Developer Program monthly Cloud/API credits, Google AI Studio billing activation & spend cap, Google Skills monthly credits.
   - **Requires mobile app or hardware**: Google Home Premium (activate inside the Google Home mobile app; 24/7 continuous history requires supported wired cameras), Google Health Premium (requires the Google Health mobile app paired with a supported Pixel Watch or Fitbit device).
   - **Region-restricted (never over-promise)**: Check regional exclusions such as AI Credit top-up / Antigravity overage availability, Google Store 10% credit eligibility, and local YouTube Premium Family rules.

### Phase 2 — Quota Independence & Separate-Pool Mapping

Clarify which tools share one bucket and which are completely independent:

- **Shared pool (same quota)**: Antigravity CLI (`agy`), Antigravity Desktop app, Antigravity IDE, and editor extensions draw from one shared rolling 5-hour + weekly pool.
- **Completely separate pools** (unaffected when Antigravity hits a limit):
  1. **Monthly Google Cloud / Gemini API credits** (Google AI Studio / Vertex AI / Firebase / Maps Platform)
  2. **Gemini app (Web / Mobile)** — independent rolling 5-hour + weekly pool, including Deep Think and Deep Research
  3. **Gemini Notebook** (formerly NotebookLM, `notebook.google.com`) — separate quota with 300–600 sources per notebook and cloud code execution
  4. **Google Colab** — separate monthly Compute Units (CCU) with premium GPUs/TPUs and up to 24-hour background execution
  5. **Google Flow** (`flow.google.com`) — separate monthly creative credits (video + image studio; legacy Whisk/ImageFX workflows consolidated here)
  6. **Workspace / Chrome / Search AI Mode / Android Studio** — surface-specific integrations
  7. **Google Skills** (`skills.google`) — monthly hands-on lab credits via Developer Program / GEAR community

Also flag **retired or sunsetting legacy tools** from `references/benefit-catalog.md` (individual Gemini CLI, standalone Whisk/ImageFX, Project Mariner, Jules, Firebase Studio) so the user does not waste time searching for defunct portals.

### Phase 3 — Claim & Unlock Monthly Developer Credits (Zero-Overage Runbook)

Read `references/billing-safeguards.md` before executing this phase.

Execute in strict order:

1. **Verify Developer Program grant & auto-apply** at `https://me.developers.google.com/benefits` (confirming the subscribing personal `@gmail.com` account):
   - Confirm the monthly GenAI / Cloud credit card is active, note the balance and 12-month rolling expiry date, and verify **"Always use this billing account"** (auto-apply) is checked.
   - If unclaimed, trigger the claim flow from Google AI Studio (`aistudio.google.com`) under the personal subscribing account (Google Workspace business accounts are ineligible).
2. **Audit ALL billing accounts** at `https://aistudio.google.com/billing`:
   - **Common trap**: AI Studio often defaults to an older `$0` free-trial billing account while the monthly credit sits in a second billing account. Inspect every account in the billing dropdown.
3. **Check linked projects in Google Cloud Console before importing**:
   - Open `https://console.cloud.google.com/billing/<ACCOUNT_ID>/manage` to see which project(s) are already linked to the credit-bearing billing account.
   - Return to `https://aistudio.google.com/projects` and import **only** the already-linked project (or create a dedicated new project). Never casually re-link unrelated workloads.
4. **Upgrade Free-Trial billing account to Paid Tier (Tier 1) if required**:
   - Upgrading keeps any remaining GCP welcome credit usable on eligible non-Gemini GCP services until expiry while unlocking Paid Services privacy terms (API data is not used to train Google models) and higher rate limits.
5. **Install Guard A — Monthly Spend Cap BEFORE funding Prepay** (if UI disables it pre-funding, first verify the project has zero live API keys and set it immediately after Step 6):
   - Open `https://aistudio.google.com/spend` for the linked project and set **Monthly spend cap** to **~85–90% of the monthly USD grant** — or **~80–85% of the observed local-currency credit** on non-USD accounts (e.g., `¥14,000` against `~¥15,800`, adding extra buffer for FX drift and ~10-minute reporting latency).
   - **Mandatory post-save verification**: Re-read the Spend card (`0 / <cap>`) after saving; numeric inputs can silently submit `0`, blocking all API requests.
   - **Scope warning**: AI Studio's Spend Cap covers **only Gemini API calls on that single project** — it does **not** cap Vertex AI, Firebase, Maps Platform, or other projects on the same billing account. If other GCP products or multiple projects share that account, also configure a **GCP Billing Budget Alert** (`console.cloud.google.com/billing/<ID>/budgets`).
6. **Install Guard B — Prepay Minimum Deposit + Auto-Reload OFF (or Postpaid Branch)**:
   - **If Prepay account**: Google consumes monthly promotional credits first, **but** API calls halt with HTTP 402 if the paid Prepay balance is `$0`. Open **Buy credits**, switch away from the pre-selected mid-tier option (e.g., `$20` / `¥3,200`) to the **minimum amount** (e.g., `$5` / `¥800`), confirm **Auto-Reload is OFF**, and get explicit user approval before clicking `Pay now`. If the cross-origin payment iframe renders blank in a background tab, bring the tab to the foreground or hand off directly to the user.
   - **If Automatic Postpaid account** (no Prepay widget): Do not look for `Buy credits`; warn the user that there is no Prepay hard balance stop and rely on Monthly Spend Cap + GCP Billing Budget Alerts.
7. **Verify active Paid Tier**:
   - Reload `https://aistudio.google.com/projects` and confirm the "no credits" / "prepay required" warning is cleared and the project shows **Tier 1** (or active Paid Tier).

### Phase 4 — Ecosystem & Duplicate-Billing Audit

Check each bundled service so the user neither misses perks nor keeps paying twice:

1. **YouTube Premium Family** (`https://www.youtube.com/paid_memberships`):
   - Confirm only one membership appears (`Provided by Google One`). Remind the user to also check **Apple App Store, Google Play, or mobile carrier billing** for legacy standalone subscriptions that do not appear as web-managed plans.
   - Note that sharing requires the subscriber to be the **Google Family Group Manager** (and warn about Google's **12-month Family Group switching cooldown** before reorganizing an existing family group).
2. **Google Colab** (`https://colab.research.google.com/signup`):
   - Confirm current plan shows **Google AI plan** with no redundant standalone Colab Pro / Pro+ subscription.
   - Share conservation rules: CCUs roll over for **90 days** (oldest consumed first); end GPU notebooks with `from google.colab import runtime; runtime.unassign()`.
3. **Gemini Notebook** (`https://notebook.google.com/`): Confirm **ULTRA** / **PRO** badge is visible.
4. **Google Flow** (`https://flow.google.com/`): Confirm login and active creative credits (no rollover — resets monthly).
5. **Developer Communities & Google Skills**:
   - Check `https://me.developers.google.com/communities` (e.g., GEAR / NVIDIA) and `https://www.skills.google/my_account/credits` (e.g., 35 monthly credits). Hand off `https://www.skills.google/users/sign_in` if gated by reCAPTCHA.
6. **Mobile-Only Perks**:
   - Flag **Google Home Premium** (activate in Google Home mobile app; check duplicate legacy Nest Aware) and **Google Health Premium** (activate in Google Health mobile app with paired Pixel Watch / Fitbit; check duplicate legacy Fitbit Premium across web/app stores).

### Phase 5 — Build the Personalized Separate-Quota Playbook

Map the user's daily tasks across independent quotas so they stop bottlenecking on one bucket:

- **Repo-wide coding, tests, git**: Antigravity CLI / IDE
- **Deep architectural reasoning & multi-step research**: Gemini app (Deep Think / Deep Research) or Search Deep Search
- **Large spec / PDF / CSV grounded analysis**: Gemini Notebook (300–600 sources + cloud code execution)
- **GPU batch jobs, ML evaluation, media/audio transcription**: Google Colab (monthly CCUs + mounted Google Drive + 24h background run)
- **CI/CD PR review, batch data transforms, personal app backend, Antigravity fallback**: Monthly Developer API / Cloud credits (Batch API 50% discount + Context Caching ~90% input-read discount)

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
