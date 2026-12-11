# Prerequisites, Dependencies & Multi-Environment Setup

This skill works across **any AI agent or chat interface** — with zero external dependencies in Guided Checklist mode, or optional browser automation when you want the agent to inspect logged-in Google portals directly.

---

## 1. Compatibility & Dependency Matrix

| Operating Mode | Supported Environments | Required Tools & Libraries | External API Keys |
|---|---|---|---|
| **Guided Checklist Mode** (`guide` — default fallback) | Any LLM chat, Claude Code, Codex, Antigravity, Cursor, Windsurf, Cline | **None** (pure prompt + direct URLs + interactive checklist) | None |
| **Browser Audit Mode** (`audit` — read-only portal checks) | Any agent supporting MCP or built-in browser control | One browser controller (**Playwright MCP**, **Chrome DevTools MCP**, or IDE built-in browser) + Chrome/Chromium + **Node.js 18+** (for `npx` MCP servers) | None |
| **Browser Claim & Safeguard Mode** (`claim`) | Same as Browser Audit Mode | Same as Browser Audit Mode + **logged-in Google browser session** (user handles sign-in, 2FA, CAPTCHA, and payment confirmation) | None |

- **Python**: Not required.
- **OS support**: macOS, Linux, and Windows.
- **Skill CLI install** (optional): `Node.js 18+` if installing via `npx skills add buddypia/agent-skills --skill google-ai-plan-setup`; manual folder copy requires no runtime at all.

---

## 2. Account, Billing & Hardware Prerequisites

Before auditing or claiming benefits, confirm which prerequisites apply to your setup:

| Category | Requirement | Why It Matters |
|---|---|---|
| **Google Account** | Personal `@gmail.com` holding the Google AI Pro / Ultra plan | Google Workspace business/school accounts are ineligible for the consumer Developer Program monthly credit grant |
| **Multi-account browser** | Verify active account avatar (`authuser`) on each portal | Work Workspace accounts signed in at `authuser=0` frequently show false "ineligible" or wrong billing accounts |
| **Monthly API credit unlock** | Saved payment method on Google Cloud / Google Pay *(only for Prepay accounts)* | Unlocks monthly free credits via a one-time minimum Prepay charge (~$5 / ¥800) with Auto-Reload OFF; if no card is saved, add it yourself directly in the browser |
| **Family sharing** | Subscriber must be the **Google Family Group Manager** | Required to share YouTube Premium Family and 20–30 TB storage with up to 5 household members (note Google's 12-month Family Group switching cooldown) |
| **Mobile-only perks** | Google Home mobile app (supported cameras) / Google Health mobile app (paired Pixel Watch or Fitbit) | These cannot be activated from a desktop browser |

---

## 3. Setting Up Browser Automation (Optional, for `audit` / `claim`)

If you want your agent to inspect portals automatically instead of clicking links yourself, attach **one** standard browser tool.

### Critical Gotcha: Fresh Browser Profiles Are Logged Out

By default, **Playwright MCP launches a clean, temporary browser profile with no Google cookies**. Because Google portals require an authenticated session (and often trigger 2FA/reCAPTCHA on automated logins), choose one of the two supported login flows below:

#### Option A — Playwright MCP (`@playwright/mcp`) with Persistent Profile (Recommended)

1. **Prerequisite**: `Node.js 18+` (`node -v`) and Chrome/Chromium installed.
2. Add Playwright MCP to your agent's MCP configuration using a dedicated persistent user-data directory so your manual Google login stays cached across sessions:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest",
        "--browser", "chrome",
        "--user-data-dir", "<path-to-dedicated-browser-profile>"
      ]
    }
  }
}
```

3. On the first run, let the browser window open, sign into your personal Google account **manually** (completing any 2FA / passkey / CAPTCHA), then tell the agent to continue the audit.
   - *Alternative*: If you prefer attaching `@playwright/mcp` to a Chrome instance you launched with `--remote-debugging-port=9222` (see Option B), pass `"--cdp-endpoint=http://127.0.0.1:9222"` instead of `--user-data-dir`.

#### Option B — Chrome DevTools MCP (`chrome-devtools-mcp`) Attached to a Running Chrome

1. **Prerequisite**: `Node.js 18+` and Google Chrome installed.
2. Launch Chrome with local-only remote debugging enabled (`127.0.0.1` only — never expose on `0.0.0.0`).
   - *Note*: Modern Chrome versions (136+) ignore `--remote-debugging-port` on the default user-data directory for security; pass a dedicated `--user-data-dir` path:

```bash
# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-address=127.0.0.1 \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.cache/chrome-ai-audit-profile"

# Linux
google-chrome \
  --remote-debugging-address=127.0.0.1 \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.cache/chrome-ai-audit-profile"

# Windows (PowerShell)
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --remote-debugging-address=127.0.0.1 `
  --remote-debugging-port=9222 `
  --user-data-dir="$env:LOCALAPPDATA\chrome-ai-audit-profile"
```

3. Register Chrome DevTools MCP in your agent's MCP config:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--browser-url",
        "http://127.0.0.1:9222"
      ]
    }
  }
}
```

4. Sign into your personal Google account inside that Chrome window, then start the audit. Close that debug-enabled browser instance when finished.

#### Option C — Built-In Agent Browser or Alternative MCP

If your host IDE/agent already exposes a logged-in browser tool (for example, an IDE-integrated browser controller or an already-configured Playwright / Chrome DevTools MCP), no extra install is needed — the skill uses whichever browser tool is available and opens a dedicated tab without touching existing tabs.

---

## 4. Fallback Behavior When No Browser Tool Is Available

If the agent detects no browser automation tool (or cannot access an authenticated session):

1. **Do not fail or block.** Automatically switch to **Guided Checklist Mode**.
2. Present the **Master Benefit Checklist** (`references/report-template.md`) so the user marks which perks they already use (`[x]`), haven't touched (`[ ]`), or want to skip (`[-]`).
3. Walk through only the unchecked/action-needed items one by one with direct official URLs and exact click paths, updating the checklist after each step.
