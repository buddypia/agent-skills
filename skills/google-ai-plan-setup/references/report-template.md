# Master Benefit Checklist & Report Template (EN / JA / KO)

Render both the **live Master Benefit Checklist** (shown at the start and updated as items are checked) and the **final report** entirely in the user's language. Localize every heading, table column header, and status legend.

Keep personal identifiers (full email, account IDs, card numbers) out of any file saved for public sharing; only show minimal identifiers inline in a private live audit when helpful for disambiguation.

---

## 1. Status Legend (Use Consistently Across Start & Finish)

| Marker | English | 日本語 | 한국어 | Meaning |
|---|---|---|---|---|
| `[x]` | Active / Using | 利用中・有効 | 이용 중 · 활성 | Confirmed active and in use (or enabled with no action left) |
| `[ ]` | Unused / Dormant | 未利用・未確認 | 미이용 · 미확인 | Included in plan, not yet checked or not yet used |
| `[!]` | Action Needed | 要対応・未申請 | 조치 필요 · 미신청 | Needs claim, Prepay/Spend Cap setup, duplicate cancel, CAPTCHA login, or mobile activation |
| `[-]` | Not Eligible / Skip | 対象外・不要 | 미지원 · 제외 | Region-excluded, missing required hardware, or user opted to skip |

---

## 2. Live Master Benefit Checklist (Start-of-Run Intake & Progress Tracker)

Show this checklist at the **beginning** of Phase 1 (localized to EN / JA / KO). In Guided Mode, ask the user which items they already use vs. haven't touched so you focus on `[ ]` and `[!]` items. In Browser Audit/Claim Mode, update each row's marker live as you verify each portal.

```markdown
### <H_CHECKLIST>

- [ ] **Google One Plan & 20–30 TB Storage** — tier confirmed, family sharing reviewed
- [ ] **Antigravity CLI / IDE / Extensions** — currently using? (shared 5h + weekly pool)
- [ ] **Monthly Developer / AI Studio API Credits ($10 / $40 / $100)** — claimed + auto-apply ON + Paid Tier unlocked
- [ ] **Zero-Overage Billing Guards** — Monthly Spend Cap < free credit + Prepay min / Auto-Reload OFF (or Postpaid budget alert)
- [ ] **Gemini App (Web / Mobile · Deep Think / Deep Research)** — separate quota utilized?
- [ ] **Gemini Notebook (ex-NotebookLM · 300–600 sources)** — ULTRA/PRO badge confirmed & utilized?
- [ ] **Google Colab (200 / 1,000 / 2,000 CCU)** — Google AI plan active & no duplicate Pro/Pro+ billing
- [ ] **Google Flow (1,000 / 10,000 / 25,000 credits)** — active (note: resets monthly, no rollover)
- [ ] **YouTube Premium Family (up to 6 accounts)** — `Provided by Google One` only; no duplicate web/App Store/Play/carrier billing
- [ ] **Google Workspace Extras** — Gemini in Gmail/Docs/Sheets/Slides/Vids, Meet extended calls, Calendar appointment schedules
- [ ] **Chrome AI / Search Deep Search / Android Studio** — aware & enabled where relevant
- [ ] **Developer Communities & Google Skills (35 credits/mo)** — GEAR/NVIDIA membership & Skills credits checked
- [ ] **Google Home Premium Advanced / Standard** — mobile app activation & no duplicate Nest Aware *(hardware required)*
- [ ] **Google Health Premium** — mobile app + Pixel Watch / Fitbit pairing & no duplicate Fitbit Premium *(hardware required)*
- [-] **Region-Restricted Perks** — AI Credit top-ups / Antigravity overage & Google Store 10% back *(verify local eligibility)*
```

---

## 3. Localized Section Headings (Final Report)

| Key | English | 日本語 | 한국어 |
|---|---|---|---|
| `<TITLE>` | Google AI Plan Audit & Setup Report | Google AI プラン特典監査・設定レポート | Google AI 플랜 혜택 점검 및 설정 리포트 |
| `<H_SUMMARY>` | Plan Summary & Environment | 契約プラン・実行環境 | 현재 플랜 및 실행 환경 |
| `<H_CHECKLIST>` | Master Benefit Checklist | 全特典チェックリスト（利用状況） | 전체 혜택 체크리스트 (이용 현황) |
| `<H_GUARDS>` | Configured Billing & Zero-Overage Safeguards | 設定済みの課金・超過防止ガード | 설정 완료된 결제 및 추가 과금 방지 가드 |
| `<H_QUOTAS>` | Separate-Quota Services (Outside Antigravity) | Antigravity とは別枠で使えるサービス | Antigravity 외 별도 한도 서비스 |
| `<H_PENDING>` | Pending User Actions | ユーザー操作が必要な残り項目 | 사용자 직접 조치 필요 항목 |
| `<H_REGIONAL>` | Regional Exclusions & Retired Tools | 地域制限・終了済みツールの注意点 | 지역 제한 및 종료된 구버전 도구 안내 |
| `<H_EXPIRY>` | Credit Expiry & Rollover Summary | クレジット有効期限・繰越ルール一覧 | 크레딧 유효기간 및 이월 규칙 요약 |

---

## 4. Standard Final Report Structure

Replace every `<H_*>` placeholder, table header, and status value with the user's language before emitting the report:

```markdown
# <TITLE>

## <H_SUMMARY>

- **As of**: <YYYY-MM-DD>
- **Detected Plan**: <e.g., Google AI Ultra 20x (30 TB) / Ultra 5x (20 TB) / Pro>
- **Region / Currency**: <e.g., US (USD) / Japan (JPY) / Korea (KRW)>
- **Execution Mode**: <Guided Checklist Mode (no browser tool) | Browser Audit / Claim Mode (tool used)>

## <H_CHECKLIST>

| Status | Benefit / Perk | Current State & Duplicate-Billing Check |
|---|---|---|
| `[x]` / `[ ]` / `[!]` / `[-]` | Developer Program Monthly Credit | <amount, expiry date, auto-apply ON/OFF> |
| `[x]` / `[ ]` / `[!]` / `[-]` | Zero-Overage Billing Guards | <Spend Cap + Prepay min / Auto-Reload OFF or Postpaid alerts> |
| `[x]` / `[ ]` / `[!]` / `[-]` | YouTube Premium (Family / Individual) | <single "Provided by Google One" or duplicate found; check App Store / Play / carrier> |
| `[x]` / `[ ]` / `[!]` / `[-]` | Google Colab | <Google AI plan active; no standalone Pro/Pro+ overlap> |
| `[x]` / `[ ]` / `[!]` / `[-]` | Gemini Notebook | <ULTRA / PRO badge confirmed> |
| `[x]` / `[ ]` / `[!]` / `[-]` | Google Flow | <login & credits verified; no rollover> |
| `[x]` / `[ ]` / `[!]` / `[-]` | Google Skills (35 credits/mo) | <active + expiry date, or reCAPTCHA sign-in handoff> |
| `[x]` / `[ ]` / `[!]` / `[-]` | Google Workspace Extras | <Workspace Gemini, Meet extended calls, Calendar schedules> |
| `[x]` / `[ ]` / `[!]` / `[-]` | Google Home / Google Health Premium | <mobile-only activation status; hardware required> |

## <H_GUARDS>

- **Billing Model & Tier**: <Prepay / Automatic Postpaid · Tier 1 (Paid Tier — API data excluded from model training)>
- **Linked Project**: <project name (omit IDs in public docs)>
- **Prepay Deposit**: <minimum amount paid, N/A for Postpaid, or pending user confirmation>
- **Auto-Reload**: **OFF** *(verified — no automatic recurring charges; or N/A for Postpaid)*
- **Monthly Spend Cap**: **<cap amount>** *(verified persisted; set below monthly free credit; covers Gemini API on this project only — use GCP Budget Alerts if sharing the billing account with Vertex AI / Firebase / other projects)*

## <H_QUOTAS>

- **Shared pool**: Antigravity CLI, Desktop app, IDE, editor extensions
- **Independent pools**: Developer API/Cloud credits, Gemini app (Deep Think / Deep Research), Gemini Notebook, Google Colab CCU, Google Flow, Workspace/Chrome/Search/Android Studio, Google Skills

## <H_PENDING>

- [ ] <e.g., Complete minimum Prepay checkout with Auto-Reload OFF (if not already confirmed)>
- [ ] <e.g., Sign in to `https://www.skills.google/users/sign_in` (reCAPTCHA-gated)>
- [ ] <e.g., Activate Google Home Premium in the Google Home mobile app (if using supported cameras)>
- [ ] <e.g., Activate Google Health Premium in the Google Health mobile app (if pairing Pixel Watch / Fitbit)>
- [ ] <e.g., Create an API key at `https://aistudio.google.com/api-keys` when ready to call Gemini API>

## <H_REGIONAL>

- **Region-specific notes**: <e.g., AI Credit top-ups / Antigravity overage and Google Store 10% back excluded in Japan; check local YouTube Family & Prepay currency rules in Korea>
- **Retired tools to skip**: Individual Gemini CLI (→ Antigravity CLI), Whisk/ImageFX (→ Google Flow), Project Mariner (→ Chrome Auto Browse), Jules (→ Antigravity), Firebase Studio (→ AI Studio / Antigravity)

## <H_EXPIRY>

| Credit Type | Rollover / Expiry |
|---|---|
| Developer / Cloud API Credits | 12-month rolling rollover (keep Prepay balance > 0 on Prepay accounts) |
| Google Colab CCU | 90-day rolling rollover (oldest consumed first) |
| Google Flow Credits | No rollover (resets every billing cycle) |
| Google Skills Credits | Fixed monthly batch expiry |
```
