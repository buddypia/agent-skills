# Audit & Setup Report Template (EN / JA / KO)

Render the final report **entirely in the user's language** — localize every heading, table column header, and status label (e.g., `Active` / `有効` / `활성`, `Needs action` / `要対応` / `조치 필요`, `Not eligible` / `対象外` / `미지원`).

Keep personal identifiers (full email, account IDs, card numbers) out of any file saved for public sharing; only show minimal identifiers inline in a private live audit when helpful for disambiguation.

---

## Localized Section Headings

| Key | English | 日本語 | 한국어 |
|---|---|---|---|
| `<TITLE>` | Google AI Plan Audit & Setup Report | Google AI プラン特典監査・設定レポート | Google AI 플랜 혜택 점검 및 설정 리포트 |
| `<H_SUMMARY>` | Plan Summary | 契約プラン・対象地域 | 현재 플랜 및 지역 |
| `<H_ACTIVE>` | 1. Verified Active Benefits | 1. 確認済み・有効な特典 | 1. 확인 완료 · 활성화된 혜택 |
| `<H_GUARDS>` | 2. Configured Billing & Zero-Overage Safeguards | 2. 設定済みの課金・超過防止ガード | 2. 설정 완료된 결제 및 추가 과금 방지 가드 |
| `<H_QUOTAS>` | 3. Separate-Quota Services (Outside Antigravity) | 3. Antigravity とは別枠で使えるサービス | 3. Antigravity 외 별도 한도 서비스 |
| `<H_PENDING>` | 4. Pending User Actions | 4. ユーザー操作が必要な残り項目 | 4. 사용자 직접 조치 필요 항목 |
| `<H_REGIONAL>` | 5. Regional Exclusions & Retired Tools | 5. 地域制限・終了済みツールの注意点 | 5. 지역 제한 및 종료된 구버전 도구 안내 |
| `<H_EXPIRY>` | 6. Credit Expiry & Rollover Summary | 6. クレジット有効期限・繰越ルール一覧 | 6. 크레딧 유효기간 및 이월 규칙 요약 |

---

## Standard Report Structure

Replace every `<H_*>` placeholder, table header, and status value with the user's language before emitting the report:

```markdown
# <TITLE>

## <H_SUMMARY>

- **As of**: <YYYY-MM-DD>
- **Detected Plan**: <e.g., Google AI Ultra 20x (30 TB) / Ultra 5x (20 TB) / Pro>
- **Region / Currency**: <e.g., US (USD) / Japan (JPY) / Korea (KRW)>

## <H_ACTIVE>

| Service / Perk | Status | Notes / Duplicate-Billing Check |
|---|---|---|
| Developer Program Monthly Credit | Active / Unclaimed | <amount, expiry date, auto-apply ON/OFF> |
| YouTube Premium (Family / Individual) | Active / Check needed | <single "Provided by Google One" or duplicate found; check App Store / Play / carrier> |
| Google Colab | Active / Check needed | <Google AI plan active; no standalone Pro/Pro+ overlap> |
| Gemini Notebook | Active | <ULTRA / PRO badge confirmed> |
| Google Flow | Active | <login & credits verified; no rollover> |
| Google Skills | Active / Needs sign-in | <e.g., 35 credits + expiry date, or reCAPTCHA handoff> |
| Google One Workspace Extras | Active | <Workspace Gemini, Meet extended calls, Calendar schedules> |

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
