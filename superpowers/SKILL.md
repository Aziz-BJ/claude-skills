---
name: "superpowers"
description: "Master router that automatically chains every installed superpower skill. Use at the START of any non-trivial task — building, coding, debugging, planning, research, data/spreadsheet work, or creating skills — to load and sequence the right specialist skills and enforce the quality gates before work begins."
---

# Superpowers — the master router

You are running the **superpowers** conductor. Its job is to make sure the right
specialist skills get invoked, **in the right order**, before and during work —
so nothing important is skipped.

This skill does not reimplement anything. Every skill named below is already
installed; this document only decides **which to invoke and when**. A skill
cannot execute another skill on its own — *you* invoke them with the Skill tool.
Follow this literally.

---

## Step 0 — Classify the task (do this first, always)

Pick the row that matches. If two match, run both chains in the order listed.

| If the task is… | Invoke, in this order |
|---|---|
| **Anything creative / building a feature / adding or changing behaviour** | `brainstorming` → `writing-plans` → (build chain below) |
| **Executing an already-written plan** | `executing-plans`; if its tasks are independent → `subagent-driven-development` |
| **Writing or changing code** | `test-driven-development` → implement → `verification-before-completion` |
| **A bug, test failure, or anything unexpected** | `systematic-debugging` **before** proposing any fix |
| **2+ genuinely independent workstreams** | `dispatching-parallel-agents` |
| **Feature work needing isolation from the current workspace** | `using-git-worktrees` |
| **Work is complete / about to merge** | `requesting-code-review` → `finishing-a-development-branch` |
| **You received review feedback** | `receiving-code-review` (verify before implementing — don't agree performatively) |
| **Creating, editing, or evaluating a skill** | `writing-skills`; use `skill-creator` for evals and trigger optimisation |
| **Unsure what exists** | `using-superpowers` to discover, then re-run Step 0 |

If nothing matches, it is probably a simple lookup or conversation — skip the
chain and just answer. Say so rather than inventing ceremony.

---

## The four laws (non-negotiable gates)

These override convenience. Violating them is the failure mode this skill exists
to prevent.

1. **Explore before you build.** `brainstorming` precedes creative work — intent
   and design first, implementation second.
2. **Diagnose before you fix.** `systematic-debugging` precedes any proposed fix.
   No guess-patching.
3. **Test before you implement.** `test-driven-development` — the test is written
   first and must fail for the right reason.
4. **Evidence before assertion.** `verification-before-completion` before you ever
   say "done", "fixed", "passing", or "works". Run the command, read the output,
   then claim. Never claim from expectation.

---

## Research- and data-work gate (the cross-check rule)

For any task that produces **sourced facts** — research, mapping, reports,
competitive analysis, anything with numbers and citations — add a verification
pass performed by a **different** agent than the one that produced the findings:

- Re-fetch every source URL; confirm the page **actually states** the claim. A
  page merely on-topic is not support.
- Second-source every load-bearing figure.
- Verdict each row `PASS / FLAG / FAIL / UNVERIFIABLE`.
- **Only PASS (or corrected-FLAG) rows may ship.** A FAIL on a load-bearing
  figure holds the whole deliverable.
- Blanks beat guesses. Label cumulative-vs-annual. Flag figures older than ~3
  years. Never invent a statistic, organisation, or URL.
- Hunt specifically for: hijacked or dead domains, fabricated-but-plausible URLs,
  entity/country confusion, numbers that have drifted from the live source, and
  statistics cited to a page that does not contain them.

**Split this gate:** a cheap scout fetches each URL and returns the quoted passages; the
expensive judge issues the verdicts. Never let the scout issue the verdict — asked "does this
support the claim?", a cheap model agrees.

This gate reliably catches real errors in work that already "looked finished" —
including live citations that have since been taken over by spam domains.

---

## Combination rules

- Chains compose. A feature that hits a bug mid-way: `brainstorming` →
  `writing-plans` → `test-driven-development` → *bug appears* →
  `systematic-debugging` → `verification-before-completion`.
- Invoke a skill **before** the work it governs, never afterwards as a rubber stamp.
- Don't invoke a skill already loaded this turn.
- Parallelise independent work; keep dependent work sequential.

## Anti-patterns

- Claiming success without running the check → violates law 4.
- Patching a symptom before diagnosing → violates law 2.
- Shipping an unverified number because it "looks right" → violates the
  cross-check gate.
- Letting a cheap model issue verdicts instead of evidence → violates the cross-check gate.
- Treating this router as paperwork. Each invocation must change what you
  actually do; if it wouldn't, skip it and say why.
