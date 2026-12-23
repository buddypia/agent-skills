# Skill details - builder, scan mode, axes, themes, modules, interactions, tools

`SKILL.md` has the procedure and the constraints. Read the section you need here; do not read
the whole file up front.

| Section | Read it when |
| --- | --- |
| 1 | you write a JSON spec: section types, which blueprint fits an AI task, builder errors and warnings |
| 2 | the page must match an existing screen or project |
| 3 | you set the per-section keys (`span`, `emphasis`, `variant`, `size`, `density`) |
| 4 | you compare themes or explain the typography and surface choices |
| 5 | you browse modules by family, or draw an architecture, app-flow or decision page |
| 6 | the page is interactive, has form controls, or embeds the wireframe editor |
| 7 | you need what a tool checks exactly |

## 1. Deterministic build (recommended path)

To assemble reliably from a JSON spec, use the bundled tools. For the 11 common document genres, start from a **blueprint** (`templates/blueprints/<id>.spec.json` - complete working specs with Japanese sample data + `_recipe` adaptation guide; genre table in `reference/10-composition-standards.md` §1.1) and swap in real data instead of writing a spec from zero:

```bash
node tools/build.mjs <spec.json> <out.html>     # spec check → auto-composes core CSS + module + interactions.js
node tools/render-check.mjs <out.html> --shots=<dir>   # browser gate at 1280/390px + screenshots - then look at them
node tools/validate.mjs <out.html>              # static contract validation (PASS/FAIL)
node tools/reachability.mjs                     # selection gate - run after editing index/components.json
```

`build.mjs` has **63 canonical section types** — the 15 core (`kpi` / `chart` / `table` / `diagram` / `device` /
`screenflow` / `stepper` / `timeline` / `comparison` / `decision` / `tabs` / `collapsible` /
`callout` / `prose` / `html`), the 17 v2 set (`checklist` / `form` / `stattrend` / `barstacked` / `areastacked` / `gauge` / `radar` / `funnel` / `progress` / `bullet` / `heatmap` / `calendar` / `tree` / `statlist` / `feed` / `empty` / `features`), the 7 v7 architecture sections (`arch-explorer` / `pipeline-flow` / `service-catalog` / `request-trace` / `event-catalog` / `deployment-topology` / `failure-modes`), plus **24 v8 typed sections** covering AI change review & explanation (`review` / `verification` / `walkthrough` / `diff` / `code` / `beforeafter` / `filetree` / `apiendpoint` / `changelog` / `takeaways`), exploratory data analysis (`waterfall` / `scatter` / `pareto` / `diverging` / `cohort` / `leaderboard` / `quadrant` / `riskmatrix`), and mechanisms/diagrams (`sequence` / `statediagram` / `erd` / `sankey` / `fishbone` / `kpitree`) (each also accepts its hyphenated alias; full list in `reference/07` §2) - and
computes SVG coordinates deterministically from structured data.

**AI Task → Blueprint & Section Router (start here when visualizing AI work):**

| What AI changed or produced | Blueprint (`templates/blueprints/`) | Primary typed sections |
| --- | --- | --- |
| **Code / UI change review** | `ai-change-review.spec.json` | `takeaways` → `beforeafter` → `diff` (`patch`) → `walkthrough` → `verification` → `review` (OK/Fix/Hold + Markdown export) |
| **Data analysis / KPI breakdown** | `data-analysis.spec.json` | `takeaways` → `kpi` → `waterfall` / `pareto` / `scatter` / `diverging` → `cohort` → `table` |
| **Mechanism / code explanation** | `concept-explainer.spec.json` | `callout` (`tldr`) → `walkthrough` → `sequence` / `statediagram` → `code` (`highlight`) → `filetree` |
| **Visual infographic summary** | `visual-infographic.spec.json` | `kpi` (`hero`) → `sankey` / `kpitree` → `quadrant` / `leaderboard` → `riskmatrix` |
 (eliminating hand-assembly errors). `screenflow` renders an app's whole flow as target-aware
lo-fi screens + labeled transition arrows + per-screen captions; `target: "web-app"` uses
browser-window frames, while `mobile-app` uses phone/tablet frames. `decision` renders a weighted
criteria×options matrix with score bars, per-cell rationale, computed totals, and a verdict callout. `interactions.js` is always inlined into every output. When `theme` / `layout` / `header`
are not set in the spec, `build.mjs` derives them from the section mix (the mapping table below)
and logs one line to stdout, e.g. `defaults: theme=midnight layout=bento header=compact (rule 3:
kpi + 2 charts; explicit spec keys override)` - explicit keys always win. For how to write the
spec, see `reference/07-build-spec.md`.

**Nothing fails silently.** Before writing, the builder checks the spec (`reference/07` §4): an
unknown section type, an enum typo (`theme` / `layout` / `header` / `density` / `target` /
`viewport` / `nav`), missing or non-numeric chart data, a dangling diagram edge, an uncovered
requirement or leftover blueprint sample data stops the build with a "did you mean" hint; a key
the renderer never reads is a warning. Read every warning - each one is content that would not
appear on the page.

**Hand-pasted modules in a spec:** put the markup in an `html` section and declare its CSS with
`"cssModules": ["okr-board"]` (or use the module id as the type). Never paste `<style data-module>`
blocks into a spec - the builder always inlines the canonical CSS from `templates/modules/`.

## 2. Current UI / project scan mode

The SCAN phase in full: If the request references the current/existing UI, a specific local route, an attached/browser screenshot, or asks for an as-is copy/redesign, read `reference/08-project-scan.md` and gather evidence before DETECT. **If the `spec-preview` skill is installed, check its UI cache first**: if `<project>/.tmp/spec-preview/ui-cache/ui-cache.json` exists and `node <spec-preview skill>/assets/ui-scan.mjs check --project <root>` reports `fresh`, reuse its `tokens.cssVars` / `tokens.colors` / `tokens.fonts` / `components` / `project.framework` / `project.lang` / `project.targetSurface` / `aiNotes` as scan evidence and skip re-reading token sources (full procedure: `reference/08-project-scan.md` Step 0). First identify the framework and use `reference/09-framework-scan-playbooks.md` for the shortest route-to-component/token path (for example, Next.js App Router page→ancestor layouts→imports→CSS/assets). Then collect running-app screenshots, DOM/accessibility structure, computed styles, responsive breakpoints, and interaction states. Use the scan to override generic theme/layout defaults; do not invent colors, spacing, typography, text, or behavior that the project already defines.

Use this mode whenever fidelity to an existing project matters: "current UI", "existing
screen", "copy this page", "make an HTML mock matching the app", "before/after from the
running app", browser annotations, attached screenshots, or a local URL/route. Read
`reference/08-project-scan.md` before assembling. The scan is evidence, not the deliverable:
temporary notes/screenshots go in a scratch dir (`mktemp -d`), but the final output is
still exactly one self-contained `.html`, delivered per phase 8.

Minimum evidence set:

- **Repo scan:** project instructions, framework, routes/screens, components, CSS variables,
  design tokens, theme config, public assets, icon system, and product language.
- **Running app scan when feasible:** full-page screenshots plus target element screenshots at
  desktop/tablet/mobile, accessibility/ARIA structure, real text/content, computed styles for
  representative containers/text/controls/cards, and local image/video/font usage.
- **State scan:** scroll before clicking; then test click, hover, focus, time-based, and resize
  changes. Record the interaction model and all visible states before rendering controls.
- **Mapping:** map scanned colors/spacing/type/radius to html-artifacts semantic tokens and
  modules. If the built-in themes do not match, choose the closest theme and add semantic
  inline token overrides. Embed required local assets as data URLs or inline SVG/CSS so the
  output remains offline.

If browser automation or the dev server is unavailable, do a repo-only scan and state the
fidelity limitation in the delivery message. Do not silently fall back to the generic
`birchline`/`stack`/`standard` look for an as-is UI copy.

## 3. Page axes - theme / layout / header / density (choose explicitly in phase 4)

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

**New spec keys** (all optional; old specs without any new key still build and validate PASS):

- Top-level: `layout`, `header`, `density`, `meta` (`[{ "k": "…", "v": "…" }]` - header
  metadata rendered as a property strip in `standard` / `banner` / `split` headers), `nav`
  (`auto` / `rail` / `toc` / `none` - contents navigation, `reference/07` §1.5), `brief` + `covers`
  (requirement ledger, §1.6).
- Per-section navigation: `chapter` (starts a numbered chapter), `id` (anchor), `navTitle`
  (contents label).
- Per-section: `span` (integer 1–12; `bento`/`split` grid column span), `area`
  (`"main"`/`"side"`; `sidebar` layout, default `"main"`), `emphasis`
  (`"hero"`/`"normal"`/`"quiet"`; any layout - `hero` gets an accent-tinted `.section-hero`
  panel, `quiet` demotes the section to `.section-quiet`), `variant` (per-module, below),
  `size` (`chart` bar/line: `"sm"`/`"md"`/`"lg"`), `density` (`table`: `"compact"`).

**Module variants** (full contract in `reference/04-module-catalog.md`):

- `kpi` `variant`: `"cards"` (default) / `"inline"` (one bordered strip of `.metric-inline` cells) / `"hero"` (first metric featured large, rest stacked beside it)
- `chart` `size` (bar/line only): plot heights `sm`=160 / `md`=240 / `lg`=330. Bar/line text is HTML (readable at any width); also `target` (goal line), `highlight` (one bar), multi-series lines (`labels` + `series[{label, values}]`), `filter: true` (click to highlight a category)
- `kpi` items: `dir` (`up`/`down`/`flat` - the arrow) and `tone` (`good`/`bad`/`neutral` - the colour). **A falling latency / churn / cost is `dir:"down", tone:"good"`**; the default colours up green and down red.
- `table` `density:"compact"`: tighter `dt-compact` padding + 13px cells
- `comparison`: columns auto-fit to the option count (`--cmp-cols` = min(options, 4))
- `decision` `variant`: `"detailed"` (default) / `"compact"` (rationale moves from visible `dm-note` text into the cell's `title` tooltip)

**Theme personality**: each theme also carries a structural personality (its own `--radius-*` /
letter-spacing overrides across three silhouettes: warm-editorial `birchline`/`rose`/`forest`/`minimal`,
bold-sans `sunset`/`nord`/`interactive-warm`, technical-compact `slate`/`midnight`/`dark-focus`).
Themes never touch `--sp-*` / `--sp-unit` or `--container-max` - spacing is owned by the
`density` axis, and page width is owned by the layout/artifact so light/dark toggles do not
resize the page. Full table: `reference/03-themes-and-palettes.md`.

## 4. Themes

`birchline` (default) / `dark-focus` / `interactive-warm` / `minimal` / `midnight` /
`slate` / `forest` / `rose` / `nord` / `sunset`. A single `<html data-theme="…">` attribute
restyles every element. Use the `data-theme-toggle` button to toggle to dark. Themes change
corner radii and letter-spacing as well as colors (the structural personality summarized under
"Page axes" above) - but never spacing, which belongs to the `density` axis.

**Precision-engineered foundation** (`tokens.css` + `elements.css`, theme-independent): the
type stacks use clean **offline** OS-resident geometric sans + CJK system fonts (`Hiragino Sans`,
`Apple SD Gothic Neo`, `Noto Sans JP/KR`) and coding mono with fluid `clamp()` sizing (`--type-display`
to `--type-caption`) so headings never overpower CJK/Latin mixed layouts; a **clean solid page
surface** (`--bg-page` with zero SVG noise grain, zero decorative mesh blobs, and zero page-load
bounce animations); and `1px` semantic borders (`color-mix()`) instead of thick left-border rails.
Every theme's text, muted text, and accent pairs clear WCAG AA (`node tools/contrast-audit.mjs`:
60/60 pairs pass, 0 below AA). See `reference/03-themes-and-palettes.md`.

## 5. Modules (`templates/modules/` · 112 of them, 5 families)

**Discover modules via the index, not by reading files.** `index/COMPONENTS.md` is the
canonical, AI-scannable catalog (one block per module: summary · section · *use when* ·
*avoid when* · keywords · *intent* EN·KO·JA · *input* · related); `index/components.json`
is the same data machine-readable. Both are generated from `index/components.json` by
`node tools/index.mjs`, which also validates that every module file has an entry and every
entry maps to a real builder section. Full per-module prop/CSS contracts stay in
`reference/04-module-catalog.md` - open it only for the modules you picked from the index.

- **charts** (33): `kpi-grid` · `stat-trend` · `chart-bar`/`-line`/`-donut` · `chart-stacked` (bar+area) · `gauge` · `radar` · `funnel` · `progress` · `chart-bullet` · `heatmap` · `cal-heatmap` · `chart-scatter` (`scatter`) · `chart-waterfall` (`waterfall`) · `treemap` · `spectrum` · `slope-chart` · `dot-plot` · `waffle` · `boxplot` · `bump-chart` · `histogram` · `chart-combo` · `sparkline` · `pareto` (`pareto`) · `chart-bubble` · `leaderboard` (`leaderboard`) · `composition-bar` · `diverging-bar` (`diverging`) · `cohort-grid` (`cohort`) · `tag-cloud` · `pictogram`
- **diagrams** (37): `arch-explorer` (interactive topology + scenario filters + component inspector; routes edges around nodes and places every label by collision search) · `pipeline-flow` (multi-stage data/event pipeline) · `request-trace` (latency waterfall - what each hop of one request costs) · `deployment-topology` (region→zone→unit, replicas, DR posture) · `flow-diagram` · `arch-diagram` · `erd` (`erd`) · `node-graph` · `mindmap` · `timeline` · `stepper` · `mockup-frame` · `screen-flow` · `wireframe-block` · `sequence-diagram` (`sequence`) · `state-diagram` (`statediagram`) · `swimlane` · `gantt` · `cycle-loop` · `org-chart` · `kpi-tree` (`kpitree`) · `journey-map` · `fishbone` (`fishbone`) · `sankey` (`sankey`) · `decision-tree` · `hub-spoke` · `concentric` · `force-field` · `roadmap` · `process-chevron` · `layer-stack` · `story-map` · `capability-map` · `okr-board` · `business-model-canvas` · `gap-analysis` · `maturity-ladder`
- **interactive** (9): `data-table` (`table`) · `tabs` (`tabs`) · `collapsible` (`collapsible`) · `tree` (`tree`) · `slider-control` · `kanban-board` · `form-fields` (`form`) · `review-signoff` (`review`) · `annotated-walkthrough` (`walkthrough`)
- **document** (30): `service-catalog` · `event-catalog` · `failure-modes` · `verification-run` (`verification`) · `callout-box` · `comparison-grid` · `decision-matrix` · `diff-block` (`diff`) · `stat-list` · `activity-feed` · `empty-state` · `checklist` · `quadrant` (`quadrant`) · `pyramid` · `venn` · `before-after` (`beforeafter`) · `risk-matrix` (`riskmatrix`) · `swot` · `pros-cons` · `rating-scale` · `glossary` · `raci-matrix` · `code-snippet` (`code`) · `agenda` · `project-status` · `calendar-month` · `changelog` (`changelog`) · `key-takeaways` (`takeaways`) · `file-tree` (`filetree`) · `api-endpoint` (`apiendpoint`)
- **content** (3): `feature-grid` (`features`) · `persona-card` · `quote-block`

The 17 v3 + 18 v4 + 18 v5 + 18 v6 modules are hand-pasted (`section: (manual)` in the index - not builder
sections); discover them the same way via `node tools/index.mjs --find`, contracts in
`reference/04-module-catalog.md` §"v3 modules" / §"v4 modules" / §"v5 modules" / §"v6 modules".

Intent → composition recipes live in `reference/02-decision-criteria.md` §2. Shapes the
shape catalog maps directly to these modules:

- **architecture** ("시스템 아키텍처 / 전체 흐름 / システム構成 / architecture"): `arch-explorer` is the
  centrepiece - 2D topology + scenario filters + component inspector, with edges routed
  around intervening nodes and every label placed by collision search. Never hand-write
  the SVG: pass `nodes`/`edges`/`zones`/`scenarios` to `section.type: "arch-explorer"`
  and let the builder do the geometry.
  **One topology diagram is not an architecture document.** A reader who cannot follow
  your diagram usually needs a different *question* answered, not a prettier box. Add the
  view that answers the question actually being asked:
  - "what happens end to end, and where does the time go?" → `request-trace`
  - "who emits this event and who reacts to it?" → `event-catalog`
  - "where does this actually run / what about failover?" → `deployment-topology`
  - "what happens when this falls over?" → `failure-modes`
  - "what transforms the data at each stage?" → `pipeline-flow`
  - "what are all the components and where do they live in the repo?" → `service-catalog`
  **Heed the builder's warnings.** `arch-explorer` self-audits and prints a `warn:` line
  when an edge still crosses an unrelated node, a label could not be placed clear, or a
  scenario step points at an edge missing from `edges` (that step then highlights nothing -
  the panel reads fine while the diagram stays dead). Each warning names the offender; fix
  the spec rather than shipping a diagram the reader cannot follow.
- **app-flow** ("앱 전체 흐름 / 화면 흐름 / 画面遷移 / user flow"): `screen-flow` - every screen as a
  target-aware lo-fi wireframe, adjacent screens joined by arrows labeled with the transition
  condition, each screen captioned in plain language. For `web-app`, use browser-window frames
  (`frame:"browser"` or top-level `target:"web-app"`); for `mobile-app`, use phone/tablet frames.
  Editable variant: `wireframe-block`.
- **decision** ("의사결정 / 뭘 선택 / どれを選ぶ / which should we pick"): `decision-matrix` - weighted
  criteria × options with score bars and a one-line rationale per cell, computed weighted totals,
  and a verdict callout stating the pick and why.

## 6. Interactions (`templates/core/interactions.js` · 27 behaviors · auto-wired via data attributes)

`themeToggle / sortable / filter / kanban / copy / switcher / slider / tabs / zoompan /
fitSvgText / dragNode / tree / crossfilter / paginate / tooltip / counter / reveal / reorder /
wfedit / wfflow / designpick / formMock / archExplorer / tocSpy / detailsToggle / walkthrough / review`. Each behavior is isolated with `try/catch`, and is a no-op if the target attributes are absent. (`fitSvgText` automatically clamps overflowing `<text>` labels inside SVG diagram nodes and concentric rings across CJK/Latin fonts; `formMock` intercepts a `[data-form-mock]` form's submit so a prototype form confirms in place and never navigates; `review` tracks human OK/Fix/Hold verdicts with `localStorage` persistence and copyable Markdown feedback for returning reviews to AI.)

**Form-control primitives** (`elements.css`, Layer 1 - CSS only, no JS): themed `<input>` / `<textarea>` / `<select>` / checkbox / radio / `.switch` toggle / `.field` / `.option-row` / `.checklist`. A raw control now takes the theme's accent, radius, and dark/light surface instead of the bare OS widget; the unchecked checkbox/radio edge uses `--text-muted` for a ≥3:1 boundary on every theme. Surfaced as the `checklist` and `form` builder sections / the `checklist` and `form-fields` modules.

**wireframe-block is a drag-editable screen-flow editor** (`HA.reorder` + `HA.wfedit` + `HA.wfflow` + `HA.designpick`).
It supports: adding elements from a palette (**16 primitives** + nestable layout containers),
reorder / cross-board moves via drag or keyboard, generating screens from **19 page templates** (18 named screens + blank)
with auto-routed SVG arrows, runtime switching of **4 wireframe skins** (sketch / clean / blueprint / mono)
and the 10 themes, and layout JSON export. It stays completely static if the attributes are absent.
For the `data-*` contract and implementation details, see `reference/05-components-interactions.md` §3.9–§3.12.

## 7. Tools

- `tools/build.mjs` - Deterministic build of a single `.html` from a JSON spec (runs the spec check first; prints the requirement ledger)
- `tools/lib/spec-check.mjs` - the spec check: enums, section types, required data, unread keys (did-you-mean), requirement ledger, blueprint sample-data leaks
- `tools/render-check.mjs` - **browser gate**: opens the page headless at 1280/390px, audits layout (`tools/lib/render-audit.js`: overflow, dead anchors, tiny / colliding / clipped text, orphan rows, empty sections, console errors) and saves screenshots to look at
- `tools/validate.mjs` - Static validation gate for self-containment, tokens, SVG a11y, and (warn-level) WCAG AA contrast of the active theme / custom accent
- `tools/index.mjs` - `--find "<q>"` search · `--details <id>` drill-in · (no args) regenerate `INDEX.md`+`COMPONENTS.md` from `components.json` · `--check` validate module↔entry↔builder-section sync
- `index/components.json` - single source of truth: rich routing metadata for all 112 modules (`id` · `family` · `section` · `summary` · `useWhen` · `avoidWhen` · `keywords` · `intent{en,ko,ja}` · `inputShape` · `variants` · `interaction` · `relatedTo` · `a11y`). `INDEX.md` / `COMPONENTS.md` are generated from it.
- `tools/reachability.mjs` - **Selection gate.** Replays every module's own intent phrases (EN·KO·JA) through the real `--find` scoring and asserts each module (1) wins rank 1 on at least one of its own phrases, (2) never falls below rank 3 on any, and (3) has a documented `relatedTo`/`avoidWhen` link to whatever outranks it. Registering a module makes it *exist*; this is what makes it *findable*. Run it after ANY edit to `index/components.json` - a module nobody retrieves is a module nobody uses.
- `tools/lib/search.mjs` - the retrieval scoring shared by `index.mjs --find` and the gate, so the gate measures the path agents actually walk. Whole-token matching for latin terms, substring for CJK, stopwords dropped, and an IDF weight so a term like "diagram" (which most of the diagram family contains) cannot outrank a distinctive one.
- `tools/contrast-audit.mjs` - WCAG AA contrast audit of every theme in `themes.css` (`--json` / `<theme>` to scope). Advisory; the measurement tool behind the validator's contrast warning. See `reference/03-themes-and-palettes.md` §2.

What the VALIDATE phase covers: The builder's spec check runs first (unknown types / enum typos / missing data / uncovered requirements / leftover blueprint sample data stop the build - fix them, don't work around them). Then run `node tools/render-check.mjs <out.html> --shots=<dir>` (headless browser at 1280px and 390px: horizontal overflow, dead `#anchors`, broken images and console errors FAIL; sub-10px text, colliding/clipped labels, text spill, orphaned grid rows and empty sections WARN - fix warnings unless you can say why they are fine). Check the static contract with `node tools/validate.mjs <out.html>` (zero external dependencies / no leftover `{{ }}` / DOCTYPE, title, charset, viewport, lang / SVG a11y / data-draggable→dragNode / mobile target frame checks). Warnings never fail the gate (`PASS (N warnings)`, exit 0) - they include missing `data-layout`/`data-density`, the `default-sandwich` flag (birchline + stack + standard-only header on a >3-section page: "default look - confirm this is intentional"), and **WCAG AA contrast** of the active theme / custom accent (audit all themes with `node tools/contrast-audit.mjs`; see `reference/03` §2).
