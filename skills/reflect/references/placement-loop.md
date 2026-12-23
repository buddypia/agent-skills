# Placement loop — outer loop, Generator–Critic gate, decision aids

Read this before Step 4 unless the case takes the lightweight path (one-off / low-risk, anticipated ⑥).
`SKILL.md` has the summary; the full criteria are here.

## 1. Iterative Refinement Loop (why "step by step", not "all at once")

Both source patterns (Reflexion, AutoGen Reflection — see `references/rationale.md`) share: **"generate → critique (against criteria) → stop at an approval gate, else refine and repeat"** + **carry prior reflections forward as memory**.

**Scope guard**: the Generator–Critic gate covers **only Step 4/6 placement** — a rubric-verifiable, decomposable judgment. The Step 2 causal narrative is open-ended reasoning where LLM self-critique is unreliable; it gets a **human agreement gate** (collaboration Phase 2) instead. Do not extend the inner loop to Step 2.

```
[Outer loop — Reflexion "trials" · step by step]
  0 trigger → 1 facts (blameless) → 2 5 Whys → 3 class, then per problem:
  · Handle problems one at a time, by priority (NO batch — don't fix everything at once)
  · On entry, read long-term memory: scan prior ledgers
        e.g. grep -l "<class keyword>" <ledger-dir>/retro-*.md → compare same-class Decisions
    · Empty grep is suspect, not proof of a new class: before minting a new keyword, list
      existing ones (grep -A1 -h '^## Class' <ledger-dir>/retro-*.md) or grep 1–2 synonyms;
      REUSE an existing class keyword when it fits — mint new only when none does.
    · While reading same-class ledgers, also check their ## Next for open "- [ ]" items:
      do them now, or close them with a one-line reason in the new ledger's Next —
      never silently carry.
    · If a same-class ledger you rely on is older than review_interval_days, re-run its
      ## Verify cmd before trusting its Decision; if it fails → new Step 0 near-miss (gate gap).
    → carry past tier decisions forward; don't re-litigate ("why this tier" rationale) —
      UNLESS the recurrence check below falsifies the prior decision
    → RECURRENCE CHECK: if a prior same-class ledger's Decision installed tier ①–⑤, confirm
      (i) the new incident actually falls inside that ledger's ## Class definition (a keyword
      grep hit alone is NOT confirmation) and (ii) the prevention was implemented and active
      at incident time. Both hold → the prior prevention is falsified: do NOT carry its
      decision forward; Step 2's first Why becomes "what made it possible for this to recur
      despite the prevention"; the Generator's default proposal is a higher tier (re-proposing
      the same tier requires explaining the observed failure mode). The Critic gate (esp.
      C2/C4) still decides — recurrence licenses re-litigation, not automatic escalation.
    │
    └─[Inner loop — AutoGen Generator–Critic · approval gate]
         Generator : propose the Step 4 tier + Step 6 prevention design
                     + a named concrete violating input (feeds C5 and Step 8)
                     + a maintenance-cost enumeration: who/what updates the mechanism, what
                       breaks when stale, expected trigger frequency per the ledger grep (feeds C4)
         Critic    : evaluate with the Critic checklist below → APPROVE / REVISE (+reason)
         Gate      : REVISE names the violated C# + one concrete redirection (this is what
                     the ledger's "Rejected tiers + reason" records) → Generator re-proposes
                     APPROVE → exit to implementation
         Stuck     : in round 2+, the Critic's FIRST check is the diff vs the prior proposal —
                     same tier + same mechanism with cosmetic rewording = a failed round;
                     the same C# firing twice consecutively → escalate to human now (skip round 3)
         Stop      : approved OR inner iterations max 3
                     (no convergence → escalate to human approval, collaboration Phase 4)
    │
  Step 5 cure + Step 6 prevent + Step 8 negative test
  Self-Reflection : record the final approved rationale + rejected REVISE reasons in the Step 7
                    ledger Decision (accumulates as long-term memory → read by the next problem)
  → next problem (re-enter outer loop)
```

## 2. Critic checklist (the approval gate — criteria for the Step 4 placement)

The Critic interrogates the Generator's placement proposal. Any hit → **REVISE** (the gate *uses* tiers ①–⑥ without redefining them):

| # | Critic question | REVISE trigger |
|---|------------|--------------|
| C1 | Highest applicable tier? (① Eliminate > ② Hook > ③ Gate ...) | a higher tier could prevent it but a lower one was chosen |
| C2 | Not over-engineered? (is ⑥ "do nothing" the right answer?) | a one-off / low-risk case is getting a new hook/rule |
| C3 | If ② hook: zero risk of false-blocking legitimate work? | false-block possible → need the signal at the moment of action? ②-warn; gate-time is enough? ③ |
| C4 | Prevention value > future maintenance cost? | maintenance-cost enumeration missing, incomplete, or negative ROI |
| C5 | Can the prevention be shown to fail on a concrete, named violating input? (N/A for ⑤/⑥ — no executable gate) | no concrete violating input named, or an unverifiable "I blocked it" claim |
| C6 | No contradiction/duplication vs prior ledgers? (long-term memory) | unexplained conflict with a prior Decision; OR the class recurred after a ①–⑤ prevention and the proposal reuses the failed tier without explaining its failure. Exception: new evidence justifies a higher tier → APPROVE only with the `Superseded-by:` back-edit on the old ledger |

**Verdict format** (full path only — the lightweight path keeps its one-pass, C2-only verdict): before issuing APPROVE/REVISE the Critic emits six lines, `C1: PASS/FAIL — evidence` … `C6: PASS/FAIL — evidence`. A holistic verdict-first judgment is invalid. Evidence rules:
- **C6** — quote the matched Decision lines from the outer-loop ledger grep (or write `0 matches`); if that grep was not actually run, run it now — never answer C6 from memory.
- **C5** — PASS requires the violating input named in the Generator's proposal; if none is named, REVISE for that reason alone.
- **C4** — the Critic verifies the Generator's maintenance-cost enumeration is complete and consistent with the C6 grep frequency; it does not re-judge ROI by feel.

All pass → **APPROVE** → Steps 5/6/8.

**Critic independence (the core of both source patterns = separating generation from evaluation)**:
- **Adversarial default (always)**: the Critic assumes "this proposal is wrong" and tries to refute it via C1–C6; only when refutation fails does it APPROVE — so the Generator doesn't defend its own answer. A hunch is not a refutation: a REVISE is valid only if it names (1) the violated C-item, (2) the exact part of the proposal that violates it, and (3) a concrete violating scenario or counter-example. Adversarial framing biases toward manufacturing objections — a correct ⑥ (do-nothing) proposal must not be upgraded without such a located refutation. The Critic begins by restating the proposal as externally submitted material ("A proposal was submitted: …"), not as a continuation of the Generator's narrative.
- **High-risk placements or classes (① schema redesign · ② new hook · Step 3 class = irreversible/externally visible)**: run the Critic in an **independent context** to reduce context anchoring (same-model self-preference persists even in a separate context — the evidence rules above carry that weight). Run it as a Task-tool subagent (using the host agent's default or strongest available reasoning model) and require the full C1–C6 refutation reasoning BEFORE stating APPROVE/REVISE. Still no convergence after 3 → human approval (collaboration Phase 4).

> **Lightweight path (avoid over-engineering)**: for a genuine one-off / low-risk case (Step 3 anticipates ⑥), shorten the inner loop to **one pass** — the Critic only needs to clear C2 (over-engineered?), then record and proceed. The loop itself must not become the over-engineering.

## 3. Decision aids for the Step 4 tree

- ② vs ③: must it be blocked the **moment** a tool is created (②), or is a commit/PR/CI **gate** not too late (③)? Latter → ③ (lighter than a hook, lower false-block risk).
- ⑤ vs ⑥: a recurring **class** → ⑤ (Rule); a true one-off → ⑥.
- **If any false-block risk exists**: need the signal at the moment of action → ②-warn; gate-time is enough → ③. Blocking legitimate work is a hook's worst failure.
- Combine: Step 3 class = irreversible/externally visible → the chosen ①/② prevention **MUST** be paired with an independent ③ detection layer (every prevention layer has holes — Swiss cheese). For all other classes, ① + ③ remains the most robust common pair but stays optional.
- Mitigation companion: the tree is prevention/detection-only — when the approved tier is slow to land (① redesign) or weak (⑤/⑥), also evaluate a cheap, immediately-landing mitigation (isolated worktree, narrowed permissions, backup / fast revert) so the plan balances near-term and structural (SRE anti-pattern: "focusing on elimination at the cost of mitigation").
