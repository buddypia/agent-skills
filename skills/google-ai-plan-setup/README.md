# Google AI Plan Setup — Full-Benefit Audit, Claim & Zero-Overage Safeguard

A standalone, cross-agent **[Agent Skill](https://agentskills.io)** that audits everything bundled in a **Google AI Ultra** (20x / 5x) or **Google AI Pro** subscription, maps what runs on **separate quotas** outside Antigravity CLI, claims dormant developer credits, and sets up **zero-overage billing safeguards** (minimum Prepay deposit + Auto-Reload OFF + Monthly Spend Cap below the monthly free credit).

Primary instructions are written in **English** with built-in multilingual support for **English, Japanese, and Korean** (matching the user's language automatically and handling regional differences across US, Japan, Korea, and global accounts).

For the full agent procedure, see [SKILL.md](./SKILL.md).

## What problem it solves

Many developers subscribe to Google AI Ultra for Antigravity CLI or Gemini chat and unintentionally leave the majority of their subscription value untouched — or hesitate to unlock their monthly `$40–$100` Google Cloud / Gemini API credits out of fear of runaway cloud bills:

- Monthly **Google Developer Program / AI Studio credits** sit unclaimed or locked behind a required minimum Prepay deposit (`$5` / `¥800`), while the checkout modal defaults to a higher amount (`$20` / `¥3,200`).
- **Multiple billing accounts** hide active credits behind an older `$0` free-trial account.
- **Duplicate subscriptions** (standalone YouTube Premium, Colab Pro/Pro+, Nest Aware, Fitbit Premium) keep billing alongside the bundle.
- **Region-specific limits** (such as AI Credit top-up restrictions or Google Store 10% credit exclusions outside select countries) cause confusion when following US-centric guides.
- **Retired tools** (individual Gemini CLI, standalone Whisk/ImageFX, Project Mariner, Jules, Firebase Studio) waste time if you rely on outdated blog posts.

## What the 6-phase checklist workflow does

The skill starts with a **Master Benefit Checklist** (`[x]` Active/Using · `[ ]` Unused/Dormant · `[!]` Action Needed · `[-]` Not Eligible) and updates each item step by step so you see exactly which perks you already use, which ones are sitting idle, and which need action:

```
Phase 1: Master Checklist Intake + Plan & Google One Discovery (active / unused / mobile-only / regional)
  → Phase 2: Separate-vs-Shared Quota Mapping (Antigravity pool vs. 7 independent pools)
  → Phase 3: Monthly Developer Credit Claim + Zero-Overage Safeguards
             (Auto-apply ON → find credit-bearing billing account → import linked project →
              Monthly Spend Cap < free credit → minimum Prepay + Auto-Reload OFF → Tier 1 verify)
  → Phase 4: Ecosystem & Duplicate-Billing Audit (YouTube Family, Colab, Notebook, Flow, Skills)
  → Phase 5: Separate-Quota Playbook (how to route coding, research, docs, GPU, and API workloads)
  → Phase 6: Final Updated Checklist & Localized Report (EN / JA / KO)
```

## Prerequisites, dependencies & supported environments

Works in **any environment** — with automatic fallback when no browser automation tool is present:

| Mode | Supported Environments | Dependencies / Libraries | Account & Login Prerequisites |
|---|---|---|---|
| **Guided Checklist** (`guide` — works everywhere) | Any LLM chat, Claude Code, Codex, Antigravity, Cursor, Windsurf, Cline | **None** (no MCP, Node.js, or Python required) | None — agent walks you through the checklist with direct portal URLs |
| **Browser Audit / Claim** (`audit` / `claim`) | Any agent with MCP or built-in browser tools (macOS / Linux / Windows) | **Node.js 18+**, Chrome/Chromium, and one browser tool: **Playwright MCP** (`@playwright/mcp`), **Chrome DevTools MCP** (`chrome-devtools-mcp`), or an IDE built-in browser | Logged-in **personal `@gmail.com`** session (Google Workspace business accounts cannot claim consumer Developer Program credits) |

> **Important Playwright MCP note**: By default, `@playwright/mcp` opens a fresh, logged-out browser profile. To audit Google portals automatically, configure `--user-data-dir` (sign in manually once on first run) or attach `chrome-devtools-mcp` to a local `127.0.0.1:9222` debug Chrome instance. Full copy-paste MCP configs for macOS, Linux, and Windows live in [`references/environment-setup.md`](./references/environment-setup.md).

Additional optional prerequisites for specific perks:
- **Unlocking monthly API credits (Prepay accounts)**: a payment method on file for the one-time minimum Prepay deposit (`~$5` / `¥800`, with Auto-Reload OFF).
- **Family sharing**: subscriber must be the Google Family Group Manager.
- **Mobile-only perks**: Google Home mobile app (supported cameras) and Google Health mobile app (paired Pixel Watch or Fitbit).

## Safety & privacy by design

- **Payment & cancellation gate**: Never confirms a card charge, plan change, or subscription cancellation without showing the exact amount, payment method, and Auto-Reload state for explicit user approval. Never requests passwords, 2FA/OTP codes, or card numbers in chat.
- **CAPTCHA & 3DS handoff**: Never attempts to bypass reCAPTCHA, 2FA, or protected payment frames; hands off the exact URL and remaining clicks cleanly.
- **Zero-overage double guard**: Pairs **Auto-Reload OFF** with a **Monthly Spend Cap set below the monthly free credit** (absorbing ~10-minute usage-reporting latency and FX drift), verifies the saved cap persisted, and warns that AI Studio's Spend Cap covers Gemini API on that single project only (recommending GCP Billing Budget Alerts for other GCP services).
- **Portable & PII-free**: Contains no machine-specific CLI names, local paths, or personal account data.

## When NOT to use

Skip this skill for general Gemini API SDK coding, prompt engineering, Google Workspace enterprise admin billing, or debugging Antigravity CLI code bugs unrelated to subscription perks or quotas.

## Install

Using the [`skills`](https://skills.sh) CLI:

```bash
npx skills add buddypia/agent-skills --skill google-ai-plan-setup
```

Or copy `skills/google-ai-plan-setup/` directly into your agent's skills directory (for example `~/.claude/skills/google-ai-plan-setup/` or `~/.agents/skills/google-ai-plan-setup/`).

## Example prompts (EN / JA / KO)

- **English**: `"Audit my Google AI Ultra plan, tell me what separate-quota perks I'm missing besides Antigravity CLI, and help me unlock the monthly AI Studio credits with zero extra charges."`
- **日本語**: `"Google AI Ultraの特典と見落としがちな別枠サービスをまとめて、AI Studioの月額クレジットを追加課金なしで使えるように設定して"`
- **한국어**: `"Google AI Ultra 혜택이랑 Antigravity CLI 외 별도 한도로 쓸 수 있는 서비스 정리하고, AI Studio 월간 크레딧을 추가 과금 없게 설정해줘"`

## Bundled references

- [`references/workflow.md`](./references/workflow.md) — The step-by-step procedure of phases 1 to 5.
- [`references/environment-setup.md`](./references/environment-setup.md) — Prerequisites, runtime dependencies, copy-paste Playwright MCP / Chrome DevTools MCP setup (macOS / Linux / Windows), and zero-dependency fallback behavior.
- [`references/benefit-catalog.md`](./references/benefit-catalog.md) — Tier matrix (Ultra 20x / 5x / Pro), separate vs. shared quotas, credit rollover/expiry table, retired tools, and US / JP / KR regional caveats.
- [`references/billing-safeguards.md`](./references/billing-safeguards.md) — Detailed runbook for Developer Program credits, Prepay minimum deposit, Auto-Reload OFF, Spend Cap calibration, Paid Tier privacy terms, and troubleshooting.
- [`references/report-template.md`](./references/report-template.md) — Live Master Benefit Checklist (`[x]` / `[ ]` / `[!]` / `[-]`) and standardized report template with EN / JA / KO localized headings.

## References & Attribution

This skill is an original workflow grounded in official Google documentation and real-world portal verification:

- Google One / Google AI Plans & Benefits — https://one.google.com/benefits
- Google AI Studio Billing, Prepay & Project Spend Caps — https://aistudio.google.com/docs/billing
- Google Developer Program Benefits — https://me.developers.google.com/benefits
- Google Colab Compute Units & Terms — https://colab.research.google.com/signup
- Gemini Notebook — https://notebook.google.com/
- Google Flow — https://flow.google.com/
- Google Skills — https://www.skills.google/

## License

Released under the MIT License — © 2026 buddypia. See [LICENSE](./LICENSE).

## Disclaimer

This is an independent open-source skill and is **not affiliated with, endorsed by, or sponsored by Google**. Subscription pricing, included credit amounts, model availability, regional eligibility, and UI flows change over time — always verify exact terms and billing amounts on Google's official portals before confirming any payment or plan change.
