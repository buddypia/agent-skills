# Google AI Plan Benefit Catalog & Quota Reference

> **Snapshot date**: 2026-12-11. Pricing, credit allocations, model availability, and regional eligibility change over time. If today is more than 120 days past that date, or past a date in §5, treat the figures below as unconfirmed and tell the user so. Always verify live figures on `https://one.google.com/manage-membership`, `https://one.google.com/benefits`, and each service portal.

## Table of Contents

1. [Plan Tier Comparison (Ultra 20x / Ultra 5x / Pro)](#1-plan-tier-comparison-ultra-20x--ultra-5x--pro)
2. [Shared vs. Separate Quota Boundaries](#2-shared-vs-separate-quota-boundaries)
3. [Credit & Compute Unit Rollover / Expiry Matrix](#3-credit--compute-unit-rollover--expiry-matrix)
4. [Colab Compute Unit (CCU) Practical Estimates](#4-colab-compute-unit-ccu-practical-estimates)
5. [Retired or Consolidated Legacy Tools](#5-retired-or-consolidated-legacy-tools)
6. [Regional Caveats (US / Japan / Korea / Global)](#6-regional-caveats-us--japan--korea--global)
7. [Official Portal Directory](#7-official-portal-directory)

---

## 1. Plan Tier Comparison (Ultra 20x / Ultra 5x / Pro)

| Benefit / Resource | Google AI Pro | Google AI Ultra 5x | Google AI Ultra 20x |
|---|---|---|---|
| Typical reference pricing *(verify live local rate)* | ~$19.99 / ¥2,900 mo | ~$99.99 / ¥14,500 mo | ~$199.99 / ¥32,000 mo |
| Gemini app & Antigravity quota | Baseline Pro (1×) | 5× Pro | 20× Pro (highest tier) |
| Google One shared storage | 5 TB (region-dependent) | 20 TB (shareable w/ up to 5) | 30 TB (shareable w/ up to 5) |
| Monthly Developer / Cloud API credit | $10 USD / mo | $40 USD / mo | $100 USD / mo |
| Google Colab Compute Units (CCU) | 200 CCU / mo | 1,000 CCU / mo + premium GPUs | 2,000 CCU / mo + premium GPUs |
| Google Flow creative credits | 1,000 / mo | 10,000 / mo | 25,000 / mo |
| Gemini Notebook (ex-NotebookLM) | 500 notebooks / 300 sources | 500 notebooks / 500 sources | 500 notebooks / 600 sources |
| YouTube Premium | Lite / discount (region-dependent) | **Family Plan** (up to 6 household accounts) | **Family Plan** (up to 6 household accounts) |
| Google Home Premium | Standard (30-day event history) | **Advanced** (60-day event + 10-day 24/7) | **Advanced** (60-day event + 10-day 24/7) |
| Google Health Premium | Included (with paired device) | Included (with paired device) | Included (with paired device) |
| Google Workspace AI & extras | Gmail, Docs, Sheets, Slides, Drive, Vids, Meet extended calls, Calendar appointment schedules | Same + higher limits | Same + highest limits |
| Experimental early access | Standard | Priority (e.g., Project Genie) | Priority (e.g., Project Genie) |

*Official pages for this table: plans and storage `https://one.google.com/benefits` · API credit `https://me.developers.google.com/benefits` · Colab `https://colab.research.google.com/signup` · Flow `https://flow.google.com/` · Notebook `https://notebook.google.com/`.*

*Note: Google AI Plus (entry paid tier) does not include the monthly Google Developer Program API credit grant.*

---

## 2. Shared vs. Separate Quota Boundaries

### Surfaces that SHARE one quota pool (Antigravity ecosystem)

All of the following draw from the **same rolling 5-hour window + weekly ceiling**:

- Antigravity CLI (`agy`)
- Antigravity Desktop app
- Antigravity dedicated IDE
- Antigravity editor extensions (VS Code, JetBrains, Xcode, etc.)

Switching from CLI to IDE does **not** grant a separate quota, though it costs nothing extra to move between them.

### Surfaces with SEPARATE quota pools (unaffected by Antigravity limits)

| Separate Surface | Quota / Reset Model | Best Use Case When Offloading from Antigravity |
|---|---|---|
| **Google Cloud / Gemini API credits** | Monthly grant ($10 / $40 / $100), 12-month rolling rollover | Automated scripts, CI PR review, Batch API (50% off), Context Caching (~90% input read savings), Vertex AI, Firebase, Maps Platform, fallback when Antigravity hits a cap |
| **Gemini app (Web / Mobile)** | Independent rolling 5-hour + weekly pool | Architecture brainstorming, **Deep Think** (complex math/coding reasoning), **Deep Research** (multi-step cited reports) |
| **Gemini Notebook** (`notebook.google.com`) | Independent 5-hour + weekly pool | Grounded Q&A over 300–600 PDFs/specs/docs (up to 500k words / 200 MB per file), in-notebook cloud code execution, `@Gemini Notebook` extension |
| **Google Colab** (`colab.research.google.com`) | Monthly CCU (200 / 1,000 / 2,000), 90-day rolling rollover | GPU/TPU training, evaluation, large-scale audio/video transcription, heavy data jobs with up to 24h background execution + mounted 20–30 TB Google Drive |
| **Google Flow** (`flow.google.com`) | Monthly creative credits (reset monthly; no rollover) | Video generation (e.g., Veo Lite with Ultra discount, Omni Flash per-second billing) and multi-reference image/layer/SVG workflows |
| **Workspace / Chrome / Search / Android Studio** | Surface-specific quotas | Gmail/Docs/Vids drafting, Chrome multi-tab summary & Auto Browse, Search AI Mode / Deep Search, Android Gradle/Logcat debugging |
| **Google Skills** (`skills.google`) | Monthly learning credits (e.g., 35/mo via GEAR / Developer Program) | Guided Google Cloud & AI hands-on labs and skill badges |

---

## 3. Credit & Compute Unit Rollover / Expiry Matrix

Google bundles several similarly named credit systems with **different expiration mechanics**:

| Credit / Unit Type | Typical Ultra Allocation | Rollover & Expiry | Activation / Usage Note |
|---|---|---|---|
| **Developer / Cloud API Credit** | $40/mo (5x) or $100/mo (20x) | **12-month rolling rollover** (grants stack month-to-month) | Must claim + enable **auto-apply** + maintain a Prepay balance > $0 |
| **Google Colab Compute Units (CCU)** | 1,000/mo (5x) or 2,000/mo (20x) | **90-day rolling rollover** (oldest units consumed first) | Auto-applied under Google AI plan; stacks on top of standalone Colab plans |
| **Google Flow Credits** | 10,000/mo (5x) or 25,000/mo (20x) | **No rollover** — resets every billing cycle (daily free 50 also reset daily) | Ultra subscribers get discounted per-generation rates on select models |
| **Google Skills Credits** | 35/mo (GEAR / standard dev perk) | Monthly grant with fixed expiration date per batch | Check `skills.google/my_account/credits` |
| **Promotional / Welcome GCP Credits** | Varies (e.g., $300 GCP Free Trial) | Fixed expiry date (often 90 days for GCP Free Trial) | GCP Free Trial welcome credit typically **excludes Gemini API**; usable on other eligible GCP services |

---

## 4. Colab Compute Unit (CCU) Practical Estimates

Backend burn rates fluctuate dynamically, but empirical measurements help users size workloads:

| Accelerator | Approx. Burn Rate | ~Hours per 1,000 CCU (5x) | ~Hours per 2,000 CCU (20x) |
|---|---|---|---|
| NVIDIA T4 | ~1.1–1.2 CU/hr | ~830–900 hr | ~1,660–1,800 hr |
| NVIDIA L4 | ~1.7 CU/hr | ~580 hr | ~1,170 hr |
| NVIDIA A100 (40GB / 80GB) | ~5.4–7.5 CU/hr | ~130–185 hr | ~265–370 hr |
| NVIDIA H100 | ~18.1 CU/hr | ~55 hr | ~110 hr |

Always recommend appending this cleanup snippet at the end of long-running notebooks so finished jobs do not burn CCUs while idle:

```python
from google.colab import runtime
runtime.unassign()
```

---

## 5. Retired or Consolidated Legacy Tools

Older blog posts and videos still list retired products as active Google AI Ultra benefits. Flag these so users do not waste time looking for them:

| Legacy Tool | Status (as of Dec 2026) | Current Replacement |
|---|---|---|
| **Individual Gemini CLI** | Discontinued (June 18, 2026) for personal/AI Pro/Ultra plans *(enterprise Code Assist environments differ)* | **Antigravity CLI (`agy`)** |
| **Standalone Whisk & ImageFX** | Discontinued (April 30, 2026) | Consolidated into **Google Flow** (`flow.google.com`) |
| **Project Mariner** | Discontinued as a standalone experiment (May 2026) | Capabilities carried into **Chrome Auto Browse** & Search AI Mode |
| **Jules** | Sunsetting (end of December 2026; new tasks halted) | **Google Antigravity** |
| **Firebase Studio (ex-IDX)** | New workspaces closed (June 22, 2026); full shutdown scheduled March 22, 2027 *(core Firebase backends unaffected)* | **Google AI Studio** / **Google Antigravity** |
| **NotebookLM** (old name) | Rebranded (July 16, 2026); legacy URLs redirect | **Gemini Notebook** (`notebook.google.com`) |

---

## 6. Regional Caveats (US / Japan / Korea / Global)

Never copy US benefit lists verbatim without checking these regional differences:

1. **AI Credit top-ups & Antigravity overage (`Enable AI Credit Overages`)**:
   - Available in select regions (e.g., US) to purchase extra AI credits when baseline Antigravity quotas exhaust.
   - **Japan (and select other regions)**: Standalone AI Credit purchases / Antigravity overages are explicitly excluded under Google One regional terms. Users in excluded regions must wait for the rolling 5-hour/weekly refresh or switch to their **separate monthly Gemini API credit** or **Gemini app**.
   - **Korea**: Verify live AI Credit top-up eligibility on `https://one.google.com/benefits` before relying on overage billing; local payment rules and regional rollout status can differ from the US.
2. **Google Store 10% back (Google One 2 TB+ perk)**:
   - Available only in specific countries (such as US, Canada, UK, Germany, Australia).
   - **Japan, Korea, and many other countries**: Not eligible for the Google One 10% Google Store perk, even on 20 TB / 30 TB Ultra plans.
3. **YouTube Premium Family sharing & regional eligibility**:
   - Included at no extra cost on Google AI Ultra in eligible markets (upgraded from Individual to Family in late 2026).
   - **Korea & region-specific caveats**: Because YouTube Premium Family availability has historically differed in markets such as South Korea, always check `https://one.google.com/benefits` to confirm whether Individual or Family is bundled for the user's account region.
   - **Manager & cooldown rules**: Where Family sharing is supported, the Google AI Ultra subscriber **must be the Google Family Group Manager**, and all members (up to 5 additional accounts) must live in the same household. Warn users about Google's **12-month Family Group switching cooldown** before dissolving or moving members between groups.
   - **App-store / carrier duplicate billing**: Standalone YouTube Premium, Google One, or Fitbit subscriptions billed through **Apple App Store, Google Play, or mobile carriers** may not auto-cancel when switching to Google AI Ultra — inspect those billing portals separately.
4. **Google Home & Google Health feature availability**:
   - Both require activation in their respective **mobile apps** (not web-only).
   - **Google Health Premium** requires pairing a supported **Google Pixel Watch or Fitbit device**.
   - Certain Home features (e.g., sound detection, emergency calling, garage sensors) remain US/Canada-only; verify local feature notes on the benefit detail page.
5. **Prepay minimum amounts, local currency & FX drift**:
   - The minimum Google AI Studio Prepay deposit is ~$5 USD or local currency equivalent (e.g., **¥800 JPY** in Japan; in Korea, confirm the live KRW/USD checkout minimum, VAT handling, and international-card compatibility in the live checkout modal).
   - The pre-selected default radio button is typically 4× higher than the minimum (e.g., `$20` / `¥3,200`).
   - Because monthly grants are USD-denominated and converted at grant-time FX rates, non-USD accounts should set Monthly Spend Caps with an extra FX buffer (~80–85% of the observed local-currency grant).

---

## 7. Official Portal Directory

| Purpose | Direct URL |
|---|---|
| Active plan tier, storage, family settings | `https://one.google.com/manage-membership` |
| All regional Google One benefits | `https://one.google.com/benefits` |
| Developer Program monthly credits & auto-apply | `https://me.developers.google.com/benefits` |
| Developer communities (GEAR, NVIDIA, previews) | `https://me.developers.google.com/communities` |
| AI Studio projects & import | `https://aistudio.google.com/projects` |
| AI Studio billing, credits & Prepay | `https://aistudio.google.com/billing` |
| AI Studio Monthly Spend Cap | `https://aistudio.google.com/spend` |
| AI Studio API keys | `https://aistudio.google.com/api-keys` |
| GCP Billing linked projects & credits | `https://console.cloud.google.com/billing` |
| YouTube duplicate-billing check | `https://www.youtube.com/paid_memberships` |
| Google Colab plan & CCU check | `https://colab.research.google.com/signup` |
| Gemini Notebook | `https://notebook.google.com/` |
| Google Flow | `https://flow.google.com/` |
| Google Skills monthly credits | `https://www.skills.google/my_account/credits` |
