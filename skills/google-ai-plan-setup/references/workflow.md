# The Workflow in Detail — Phases 1 to 5

`SKILL.md` lists the phases, the safety guardrails and Phase 6. Read the section of a phase here when you start it.

## Phase 1 — Initialize Master Checklist, Plan Tier & Google One Discovery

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

## Phase 2 — Quota Independence & Separate-Pool Mapping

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

## Phase 3 — Claim & Unlock Monthly Developer Credits (Zero-Overage Runbook)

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

## Phase 4 — Ecosystem & Duplicate-Billing Audit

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

## Phase 5 — Build the Personalized Separate-Quota Playbook

Map the user's daily tasks across independent quotas so they stop bottlenecking on one bucket:

- **Repo-wide coding, tests, git**: Antigravity CLI / IDE
- **Deep architectural reasoning & multi-step research**: Gemini app (Deep Think / Deep Research) or Search Deep Search
- **Large spec / PDF / CSV grounded analysis**: Gemini Notebook (300–600 sources + cloud code execution)
- **GPU batch jobs, ML evaluation, media/audio transcription**: Google Colab (monthly CCUs + mounted Google Drive + 24h background run)
- **CI/CD PR review, batch data transforms, personal app backend, Antigravity fallback**: Monthly Developer API / Cloud credits (Batch API 50% discount + Context Caching ~90% input-read discount)
