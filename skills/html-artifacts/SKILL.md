---
name: html-artifacts
description: >-
  Create a self-contained offline HTML file for reports, specifications,
  dashboards, diagrams and UI prototypes using bundled templates and
  deterministic builds. Use when the requested deliverable is HTML;
  scan existing UI when fidelity matters.
command: /html-artifacts
user_invocable: true
argument-hint: "[--shape=…] [--theme=…] <what to generate>"
version: 1.0.0
category: meta
---

# /html-artifacts - Self-Contained HTML Artifacts (unified system)

Generates **one self-contained `.html`** from any input with a **single template-driven,
dependency-free** system.

**Core constraint:** the output is always ONE `.html`. CSS is inlined in `<style>` and JS
in `<script>`. No CDN / external library / build step. It opens offline in any browser.

---

## Instructions

### Overall flow (8 phases + optional scan gate)

```
DECIDE → BRIEF → TARGET → (SCAN if current UI) → DETECT → THEME+LAYOUT → ASSEMBLE → FILL → VALIDATE → LOOK → DELIVER
```

| # | Phase | What to do |
|---|---------|---------|
| 1 | **DECIDE** | Whether it should be HTML at all. Use HTML if you need visual hierarchy, diagrams, interaction, or shareability; use Markdown for agent self-consumption. |
| 1b | **BRIEF** | Size the job (S / M / L - table below) and write every explicit ask of the user as a requirement in the spec's `brief.requirements` (`{ "id": "R1", "text": "…" }` - one row per ask: each chart, table, comparison, language, tone, length or "must include"). Each section then claims what it satisfies with `"covers": ["R1"]`; the build fails while a requirement is uncovered, so nothing the user asked for is silently dropped. An ask you cannot satisfy gets `"waived": "<reason>"` and is reported to the user. Contract: `reference/07` §1.6. |
| 2 | **TARGET** | Read `reference/00-target-surface.md` and determine `--target=auto|mobile-app|tablet-app|web-app|desktop-app|document|diagram` plus `--viewport=auto|phone|tablet|desktop` and `--lang=auto|ko|ja|en`. Korean/Japanese prompt phrases count as first-class detection signals. Browser delivery is not the same thing as Web UI. |
| 2b | **SCAN** | If the request references the current/existing UI, a specific local route, a screenshot, or asks for an as-is copy/redesign, read `reference/08-project-scan.md` and gather evidence before DETECT (its Step 0 reuses a fresh `spec-preview` UI cache; `reference/09-framework-scan-playbooks.md` gives the shortest route-to-component path). The scan overrides generic theme/layout defaults; do not invent colors, spacing, typography, text, or behavior that the project already defines. |
| 3 | **DETECT** | **Match the task or document GENRE to one of the 15 blueprints first** (`templates/blueprints/<id>.spec.json`; genre table in `reference/10-composition-standards.md` §1.1): 経営/進捗/SaaS/技術仕様/アーキテクチャ/提案/障害/会議/リリース/調査/導入 plus universal AI-review/visual flows — `ai-change-review` (code/UI diffs + verification logs + human OK/Fix signoff), `data-analysis` (KPI + waterfall/pareto/scatter/cohort), `concept-explainer` (walkthrough + sequence/state/code), `visual-infographic` (Sankey/KPI-tree/quadrant/risk-matrix). Adapt its `_recipe` instead of composing from zero; otherwise pick a **shape** (report / spec / code-review / data-viz / diagram / infographic / prototype / editor). Override with `--shape=`. |
| 4 | **THEME+LAYOUT** | Choose **theme / layout / header / density explicitly** via the content→axes mapping table below ("Page axes"). Silently falling back to the defaults is a contract violation - even when the mapping's own pick is what you want, choose it consciously and state all four axes in the delivery message. Override with `--theme=` or `style="--accent:#HEX;--on-accent:#fff"`. |
| 5 | **ASSEMBLE** | **Pick modules by SEARCHING the index first** - run `node tools/index.mjs --find "<keywords from the request>"`, then `node tools/index.mjs --details <ids>` for the chosen few's full contract. If you can't run the tool, skim the ~9KB `index/INDEX.md`. Do **not** read every module file, and do **not** load the 75KB `index/COMPONENTS.md` wholesale. Open `reference/04-module-catalog.md` only when you need a chosen module's full CSS/markup contract. Then, using `templates/base.template.html` as the skeleton, arrange the needed modules under `<main class="container layout-<layout>">` - exactly one `layout-*` class on the page main. In `bento`/`split` give each direct child its `--span`; in `sidebar` group sections by `area`. **Inline the core CSS in the order `reset → tokens → themes → elements → module CSS`, and `interactions.js` just before `</body>`.** |
| 6 | **FILL** | Fill each module's `{{VARIABLES}}` with real data. Match the user's language and the product language the repo declares (its CLAUDE.md/AGENTS.md or i18n config). For diagrams, compute the SVG coordinates and fill them in (`tools/build.mjs` generates them deterministically). For `mobile-app`, use a device frame or the deterministic `type:"device"` section. |
| 7 | **VALIDATE** | The spec check in the builder runs first - fix what it stops on, don't work around it. Then `node tools/render-check.mjs <out.html> --shots=<dir>` (1280px and 390px): overflow, dead `#anchors`, broken images and console errors FAIL; fix its warnings (tiny, clipped or colliding text, orphaned rows, empty sections) unless you can say why they are fine. Then `node tools/validate.mjs <out.html>` for the static contract; its warnings never fail the gate, but `default-sandwich` means the look was left at the defaults - confirm that is intended. Every check: `reference/11-skill-details.md` §7. |
| 7b | **LOOK** | Open the screenshots (`Read` the PNGs) at both widths. Ask: does the first screen answer the user's question? Is every number labelled with its unit and period? Is anything cramped, truncated, or visually louder than its importance? Fix and rebuild - the gates catch defects, not unclear pages. If no Chromium-based browser is found (`render-check` exits 3), say the page was not visually checked. |
| 8 | **DELIVER** | Write the file to the user's path if given; else `<project>/.tmp/html-artifacts/<slug>.html` when the repo git-ignores `.tmp/`; else `./<slug>.html`. **Never deliver from the session scratch dir (`$TMPDIR`)** - it is deleted when the session ends. Present the absolute path, the requirement ledger (✓ covered / – waived with reason), **the chosen theme / layout / header / density** (explicit or derived), and anything not verified. Open it with `open <file>`. |

### Scale - pick the path by the size of the job

| Size | Typical request | Path |
|---|---|---|
| **S** - one answer | "this data as a chart", "compare A and B", one diagram, one table | 1–3 sections. No blueprint, no nav. `header: "compact"`, the visual first, one `callout` (tldr) stating the takeaway. A KPI row only if there are ≥ 2 headline numbers. |
| **M** - one document | report, dashboard, proposal, review, spec of one feature (4–10 sections) | Blueprint if the genre matches (`reference/10` §1.1), else compose. Conclusion first (`callout` tldr or `kpi`), then evidence (charts / tables / diagrams), then detail; `prose` for narrative. `brief.requirements` for every ask. |
| **L** - a document set | architecture docs, research reports, multi-team specs, handbooks (≥ 8 titled sections or several chapters) | `layout: "stack"` + `chapter` on the first section of each part → sticky contents rail with scroll tracking (inline contents box below 1100px). Executive summary chapter first. Section `id`s for cross-links (`[see risks](#risks)`), `navTitle` for short contents labels. Keep each chapter a complete argument (claim → evidence → implication). If one page passes ~40 sections, split it into several artifacts that link to each other. |

Whatever the size: every chart has a title that states what it shows (with unit and period),
every number carries its unit, the most important thing on the page is visually the largest,
and nothing the user asked for is missing (the ledger proves it).

### Deterministic build (recommended path)

Build from a JSON spec. For a common document genre, start from a **blueprint**
(`templates/blueprints/<id>.spec.json`; genre table in `reference/10-composition-standards.md` §1.1)
and swap in real data instead of writing a spec from zero:

```bash
node tools/build.mjs <spec.json> <out.html>     # spec check → auto-composes core CSS + module + interactions.js
node tools/render-check.mjs <out.html> --shots=<dir>   # browser gate at 1280/390px + screenshots - then look at them
node tools/validate.mjs <out.html>              # static contract validation (PASS/FAIL)
```

The spec format is `reference/07-build-spec.md`. The section types and the blueprint for each
kind of AI output (code review, data analysis, explanation, infographic) are in `reference/11-skill-details.md` §1.

**Nothing fails silently.** An unknown section type, an enum typo, missing chart data, a dangling
diagram edge, an uncovered requirement or leftover blueprint sample data stops the build with a
"did you mean" hint. Read every warning - each one is content that would not appear on the page.

### Current UI / project scan mode

Use it whenever fidelity to an existing project matters: "current UI", "existing screen", "copy
this page", a mock matching the app, attached screenshots, or a local URL/route. Read
`reference/08-project-scan.md` before assembling and `reference/11-skill-details.md` §2 for the minimum evidence set. If the
browser or the dev server is unavailable, scan the repo only and state that limit in the delivery
message. Do not silently fall back to the generic `birchline`/`stack`/`standard` look.

### Page axes - theme / layout / header / density (choose explicitly in phase 4)

Every artifact sets four page-level axes; the builder emits `data-layout` and `data-density`
on `<html>` (alongside `lang` / `data-theme` / `data-target` / `data-viewport`):

- **`layout`**: `stack` / `bento` (12-col grid) / `sidebar` (sticky side rail + main) / `split` (hero + 2-col)
- **`header`**: `standard` / `compact` (one baseline row) / `banner` (full-bleed tinted band) / `split` (title left, meta right) / `none` (floating controls strip only)
- **`density`**: `comfortable` (default) / `compact` / `spacious` - rescales the whole spacing scale via `--sp-unit`
- **`theme`**: one of the 10 themes - explicit always wins

When an axis is not set explicitly, derive it from the section-type mix - **first matching
rule wins; each derived value fills only the axes the spec leaves unset** (`density` always
defaults to `comfortable`):

| # | Condition (section types present) | theme | layout | header |
|---|---|---|---|---|
| 1 | `screenflow` or `device` | `interactive-warm` | `stack` | `compact` |
| 2 | `decision` | `slate` | `stack` | `split` |
| 3 | `kpi` AND ≥2 `chart` | `midnight` | `bento` | `compact` |
| 4 | `chart` or `table` | `nord` | `bento` | `compact` |
| 5 | `diagram` | `dark-focus` | `stack` | `compact` |
| 6 | `stepper` or `timeline` | `forest` | `stack` | `banner` |
| 7 | `comparison` | `rose` | `stack` | `banner` |
| 8 | otherwise | `birchline` | `stack` | `standard` |

Per-section keys, navigation keys and module variants: `reference/11-skill-details.md` §3.

### Themes, modules, interactions

- **Themes**: `birchline` (default) / `dark-focus` / `interactive-warm` / `minimal` / `midnight` /
  `slate` / `forest` / `rose` / `nord` / `sunset`. One `<html data-theme="…">` attribute restyles
  every element. Details: `reference/03-themes-and-palettes.md`.
- **Modules** (112, 5 families): discover them with the index below, never by reading files.
  Families and the shapes that map to them: `reference/11-skill-details.md` §5. For an **architecture** page read that section
  first: one topology diagram is not an architecture document.
- **Interactions** (27, wired by data attributes) and form controls: `reference/11-skill-details.md` §6,
  contract in `reference/05-components-interactions.md`.

### Constraints (must always uphold)

- Never use any external library or CDN (Vanilla only, works offline)
- Colors **only via semantic tokens** (never write raw hex directly)
- Diagrams **only as inline SVG** (no ASCII diagrams; `role="img"`+`aria-label`/`<title>` required)
- The output is always a **single, self-contained** `.html`
- No dead controls in prototypes or UI proposals: every visible `<button>` or link that looks
  clickable must either be wired with an existing `data-*` interaction, a scoped custom inline
  script, or a real destination/action. If it is only illustrative, render it as non-interactive
  markup (`span`, `div`, chip, badge), never as an inert `<button>` or `href="#"`.
- Target-aware rendering is mandatory: if the target is `mobile-app`, the first meaningful
  preview must be phone/app-shaped, not a generic web page, dashboard, or landing hero.
- Language-aware rendering is mandatory: if the prompt/project language is Korean, visible
  artifact labels and explanatory copy should be Korean. Keep only canonical flags and
  implementation identifiers in English.
- Choose structure and visual treatment from the user's purpose, content, interaction and
  project evidence. Record the selected axes in the spec; do not rotate them based on previous
  deliveries or randomness. Reuse a fitting composition for the same conditions.

---

## Reference Files

Consulted during generation (`reference/`). Counts and full listings are owned by these
documents (themes = 03 / modules = 04 / behaviors = 05); other documents only reference them.

- `reference/01-overview-and-flow.md` - Overview, 8 phases, 5-skill integration mapping, 5-layer architecture
- `reference/00-target-surface.md` - Shared target surface detection and rendering contract
- `reference/02-decision-criteria.md` - HTML decision, shape catalog (integration of 7 shapes + 11 types)
- `reference/03-themes-and-palettes.md` - Theme, palette selection, token spec, structural personality, density axis
- `reference/04-module-catalog.md` - Variables, classes, lineage, and builder variants of every module
- `reference/05-components-interactions.md` - Data-attribute contract for every `interactions.js` behavior (§3.9–§3.12 = wireframe-block editor)
- `reference/06-usage-guide.md` - Practical steps: assemble → fill → validate → deliver
- `reference/07-build-spec.md` - JSON spec format for `tools/build.mjs` (sections, target/viewport, layout/header/density axes, content-aware defaults, fallbacks)
- `reference/08-project-scan.md` - Evidence-first scan protocol for copying or redesigning the current project UI
- `reference/09-framework-scan-playbooks.md` - Framework detection and route/component/token scan playbooks, including Next.js App Router
- `reference/10-composition-standards.md` - Document blueprints (genre → template table, `templates/blueprints/`), composition rules (C1–C8), typography rules (T1–T7: the 7 `--type-*` roles, fine-tuning protocol), spacing/color rules, verification gate
- `reference/11-skill-details.md` - Builder section types, scan evidence, spec keys and variants, themes, module families, interactions, tools (read one section at a time)
- `examples/specs/` - Working build specs per shape (report / spec / dashboard / editor / diagram / code-review / app-flow / decision)

## Index (module discovery - search, don't read everything)

1. **Search:** `node tools/index.mjs --find "<keywords>"` → top candidates ranked by tag/keyword/intent (EN·KO·JA)/use-when. Korean & Japanese queries match directly.
2. **Drill in:** `node tools/index.mjs --details <id> [<id>…]` → the chosen modules' full contract only.
3. Fallbacks (no tool): `index/INDEX.md` (~9KB, one line each) → `index/COMPONENTS.md` (full prose index) → `reference/04-module-catalog.md` (full CSS/markup).

## Tools

`build.mjs` (spec → page) · `render-check.mjs` (browser gate + screenshots) · `validate.mjs` (static
contract) · `index.mjs` (module search and index) · `reachability.mjs` (run after ANY edit to
`index/components.json`) · `contrast-audit.mjs` (WCAG AA per theme). What each one checks:
`reference/11-skill-details.md` §7.
