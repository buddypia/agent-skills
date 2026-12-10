# Google AI Studio & Developer Credits — Zero-Overage Setup Runbook

This runbook explains **why** monthly Google AI Pro / Ultra API credits fail to work out of the box and **how** to unlock them while guaranteeing zero unexpected recurring charges.

---

## 1. Why Monthly Credits Stay Locked Until Configured

1. **Manual initial claim + auto-apply**: Joining Google AI Pro ($10/mo) or Ultra ($40/mo or $100/mo) does not retroactively wire your API calls. You must claim the grant via Google AI Studio (`aistudio.google.com`) or Google Developer Program (`me.developers.google.com/benefits`) under the **personal `@gmail.com` account** that owns the subscription (Google Workspace business accounts are ineligible).
2. **Prepay `$0` halt rule**: Even when a billing account already holds `$40` or `$100` in promotional Developer Program credits, Prepay billing accounts in Google AI Studio require a **paid Prepay balance strictly greater than `$0`** to activate Paid Tier (Tier 1) API calls. Promotional monthly credits are **always consumed first**, so your minimum cash deposit sits untouched as long as usage stays inside the monthly credit — but if cash balance is `$0`, API calls halt with **HTTP 402 (Payment Required)**.
3. **Why upgrading to Paid Tier is worth it even for light users**:
   - Unlocks the monthly `$10 / $40 / $100` free credit (up to `$1,200/year` on Ultra 20x, with **12-month rolling rollover**).
   - Switches Gemini API usage from **Unpaid Terms** (where prompts/outputs may be reviewed and used to improve Google models) to **Paid Services Terms** (prompts/outputs are not used to train Google models).
   - Unlocks higher RPM/TPM rate limits, **Batch API (50% discount)**, and **Context Caching (~90% input-read discount)**.
   - Applicable across **eligible Google Cloud products** on the same billing account: Gemini API, AI Studio, Vertex AI, Firebase (Blaze backend), Google Maps Platform APIs, and Gemini Enterprise Agent Platform *(excluding third-party Cloud Marketplace SKUs)*.

---

## 2. Step-by-Step Verification & Safeguard Procedure

Follow this exact sequence to avoid common traps:

### Step A — Verify Active Account, Developer Program Credit & Auto-Apply

1. Verify the active Google account avatar/email at the top-right of every portal matches the **personal `@gmail.com`** account that holds the Google AI plan (browsers with work Workspace accounts often default to `authuser=0`).
2. Open `https://me.developers.google.com/benefits`.
3. Confirm the account shows **Premium** (or active AI plan) and locate the monthly GenAI & Cloud credit card.
4. Verify two items:
   - **Balance & expiry** (12 months from each grant date).
   - **"Always use this billing account"** (`常にこの請求先アカウントを使用する` / `항상 이 결제 계정 사용`) is **checked**, so future monthly grants deposit automatically without manual re-claiming.
5. If no credit card is active yet, open `https://aistudio.google.com/` under the personal subscribing account, locate **Claim monthly credits** (`毎月のクレジットを受け取る` / `월간 크레딧 받기`) in the left navigation, and complete the guided linking flow.

### Step B — Inspect ALL Billing Accounts (The Hidden Second Account Trap)

1. Open `https://aistudio.google.com/billing`.
2. **Do not stop if the default view shows `$0` and an unsupported/trial warning.** Open the **Billing account** (`請求先アカウント` / `결제 계정`) dropdown at the top of the page.
3. Check every listed billing account. Developer Program commonly creates or attaches the monthly credit to a **second** billing account while AI Studio defaults to an older `$0` free-trial account.
4. Click the credit-amount badge (e.g., `$100 available GCP credits`) on the credit-bearing billing account to inspect both tabs:
   - **Eligible**: confirms the Developer Program monthly credit (usable on Gemini API).
   - **Other**: often shows a separate GCP Free Trial welcome credit (e.g., `$300`, usable on non-Gemini GCP products until its expiry).

### Step C — Confirm Linked Projects in Cloud Console Before Importing

1. Open `https://console.cloud.google.com/billing/<CREDIT_BILLING_ACCOUNT_ID>/manage`.
2. Under **Projects linked to this billing account**, note the exact project name and project ID already attached to the credit-bearing account.
3. Open `https://aistudio.google.com/projects` → click **Import project** (`プロジェクトをインポート` / `프로젝트 가져오기`) → select **only** that already-linked project (or create a dedicated new project linked to that billing account).
   - **Why check first**: Blindly importing and enabling billing on an unrelated existing Cloud project can accidentally change billing linkage for another app.

### Step D — Upgrade Free-Trial Billing Account to Paid (Tier 1)

If the project status reads **Free trial / Prepay required** (`無料トライアル / 前払いが必要` / `무료 체험 / 선불 결제 필요`):

1. Click **Enable billing** (`お支払い情報を有効にする` / `결제 사용 설정`) on the imported project.
2. Review the activation modal: upgrading a free-trial billing account to paid preserves any remaining `$300` GCP welcome credit for eligible non-Gemini GCP services until its original expiration date.
3. Click **Continue** (`続行` / `계속`) to move the project to **Paid Tier (Tier 1)**.

### Step E — Install Guard 1: Monthly Spend Cap BEFORE Funding Prepay

Always set the Monthly Spend Cap **before** funding Prepay so any existing API key cannot run uncapped. *(If the UI disables Spend Cap until after Prepay completes, first confirm the project has zero live API keys at `aistudio.google.com/api-keys`, then return to set the cap immediately after Step F.)*

1. Open `https://aistudio.google.com/spend?project=<PROJECT_ID>`.
2. Click **Set spend cap** (`費用の上限を設定` / `지출 한도 설정`).
3. Choose a cap **below your single-month free credit** — use **~85–90%** for USD accounts and **~80–85%** of the observed local-currency credit for non-USD accounts (absorbing both ~10-minute usage-reporting latency and USD-to-local FX drift):

| Plan Tier | Monthly Free Credit (Reference) | Recommended Safe Monthly Spend Cap |
|---|---|---|
| Google AI Pro | $10 USD (~¥1,500 / ~₩14,000) | **$8** (~¥1,200 / ~₩11,000) |
| Google AI Ultra 5x | $40 USD (~¥6,300 / ~₩56,000) | **$35** (~¥5,300 / ~₩46,000) |
| Google AI Ultra 20x | $100 USD (~¥15,800 / ~₩140,000) | **$85–$90** (~¥14,000 / ~₩115,000) |

4. Click **Save** (`保存` / `저장`).
5. **Mandatory verification**: Reload or inspect the Spend card (`0 / <CAP>`). If it shows `0 / 0`, re-open **Edit spend cap** (`費用の上限を編集` / `지출 한도 수정`), re-enter the value, confirm the input reflects the typed digits before clicking **Save**, and verify the card now displays `0 / <CAP>`. *(Web spinbuttons can occasionally submit `0` if input/blur events did not settle, which would block 100% of API requests.)*
6. **Critical scope boundary**: AI Studio's Monthly Spend Cap covers **only Gemini API usage on this single project**. It does **not** cap Vertex AI, Firebase, Google Maps Platform, Cloud Run, or other projects sharing the same billing account. If the user runs any other GCP services or multiple projects on the same billing account, also set a **GCP Billing Budget Alert** at `https://console.cloud.google.com/billing/<CREDIT_BILLING_ACCOUNT_ID>/budgets` and ensure combined project spend stays below 85–90% of the monthly grant.

### Step F — Install Guard 2: Minimum Prepay Deposit + Auto-Reload OFF (or Postpaid Branch)

Open `https://aistudio.google.com/billing?billing=<CREDIT_BILLING_ACCOUNT_ID>` and check which billing model the account uses:

#### Branch 1 — Prepay Billing Account (Standard for AI Studio)

1. On the **Prepay** widget, verify **Auto-reload: Off** (`オートチャージ: オフ` / `자동 충전: 사용 안함`).
2. Click **Buy credits** (`クレジットを購入` / `크레딧 구매`).
3. **Check every field before confirming**:
   - **Amount**: **DO NOT leave the default selected** — Google commonly pre-selects a mid-tier option (~$20 / ¥3,200). Explicitly click the **minimum radio option** (~$5 / ¥800) and verify it is `[checked]`.
   - **Auto-reload toggle**: Confirm the switch is **OFF** (unchecked).
   - **Payment method**: Note the saved card suffix. If **no card is on file**, hand off directly to the user's browser — never ask for card numbers, CVV, or 2FA codes in chat.
4. **Human Approval Gate**: Present the exact amount, saved card suffix, and Auto-Reload OFF status to the user. Click **Pay now** (`今すぐ支払う` / `지금 결제`) **only** after explicit user approval.
5. **Double-charge guard**: If the checkout dialog hangs or takes time to update after clicking `Pay now`, **never click `Pay now` a second time** until you verify transaction history or email receipt.
6. Confirm **"Payment complete"** (`お支払いが完了しました` / `결제가 완료되었습니다`), click **OK**, then reload `https://aistudio.google.com/projects` and verify:
   - Status warning (`No credits` / `Prepay required`) is gone.
   - Billing tier displays **Tier 1** (Paid Tier).

#### Branch 2 — Automatic Postpaid Billing Account (Legacy / Regional Accounts)

If no **Prepay** / **Buy credits** widget appears and the account is configured as **Automatic Postpaid**:

1. Do not search for a non-existent Prepay button; verify the project is already active on **Tier 1** and linked to the credit-bearing billing account.
2. Explicitly warn the user that Automatic Postpaid has **no Prepay balance hard-stop** — protection depends on the **Monthly Spend Cap** (Step E) plus **GCP Billing Budget Alerts** (`console.cloud.google.com/billing/<ID>/budgets`).

---

## 3. Troubleshooting Browser Automation Edge Cases

| Issue Observed in Real Portals | Root Cause | Safe Resolution |
|---|---|---|
| Google Pay / "Buy credits" iframe renders **completely blank / black** and radio buttons time out | Cross-origin payment widgets suppress rendering when the browser tab is in the background (`visibilityState === 'hidden'`) | Bring the dedicated tab to the foreground if supported; if still blocked or if 3D Secure triggers, give the user the direct billing URL (`aistudio.google.com/billing?billing=...`) to complete the click in their visible window |
| Google Skills sign-in hangs or fails | Sign-in form embeds **reCAPTCHA** | Never attempt to bypass or wait out CAPTCHA; hand off `https://www.skills.google/users/sign_in` to the user, then verify `https://www.skills.google/my_account/credits` after they sign in |
| Spend Cap saves as `0` (`0 / 0`) | Spinbutton value not committed before clicking Save | Re-open **Edit spend cap** (`費用の上限を編集` / `지출 한도 수정`), fill the amount, verify the input element holds the target number, then click **Save** and confirm `0 / <CAP>` |
| `https://www.youtube.com/paid_memberships` times out on initial load | Heavy SPA hydration delay | Re-check in a fresh dedicated tab or read rendered body text once interactive; verify only one membership (`Provided by Google One`) is active |
| User wants to use API credits later | No API key exists yet on the imported project | Tell the user they only need to click **Create API key** at `https://aistudio.google.com/api-keys` when ready — no extra billing setup needed |

---

## 4. Stretched-Budget Tips (Maximizing $40–$100/month)

- **Batch API (50% off)**: Route non-urgent bulk summarization, translation, classification, or evaluation jobs to the asynchronous Batch API (24h turnaround) to double effective credit capacity.
- **Context Caching (~90% off repeated input reads)**: Cache shared repository docs, schemas, or large system prompts when running repeated queries against the same context *(note: small hourly cache storage fee applies)*.
- **Isolate experimental agent loops**: Keep experimental scripts on a capped project so an infinite loop hits the project's Monthly Spend Cap before touching anything else.
