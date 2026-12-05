---
name: "pilot-fish"
description: "Model-tiering and delegation discipline — route work to the cheapest model that can do it correctly, and use small models to absorb context so the expensive model never ingests raw material. Use when a task involves heavy reading, searching, fetching, or repetitive processing, or whenever you want to cut token burn without losing quality."
---

# Pilot Fish — delegation and model tiering

A pilot fish swims ahead of the shark, doing the small work. This skill is the
discipline for using cheap, fast models as scouts so the expensive model only
spends its budget on judgment.

## The core principle (most people get this backwards)

**Delegate for context absorption, not task substitution.**

The saving does *not* come from a cheap model doing the same reasoning more
cheaply. It comes from a cheap model **reading the raw material and returning a
compressed, quoted extract**, so the expensive model never ingests the bulk.

Ingestion is the token sink. Thinking is not.

A corollary that costs people a lot: downgrading the *reasoning* step usually
loses money. A weaker model rarely returns obviously-broken output — it returns
**plausible** output with a missed edge case, and finding that costs more than
the tokens saved. Downgrading the *ingestion* step is nearly free.

## Routing by judgment density

Route on how much judgment the task needs, not how big it is.

| Tier | Use for | Examples |
|---|---|---|
| **Haiku (scout)** | Mechanical, well-specified, verifiable output | Fetching URLs, reading/grepping files, extracting fields, enumerating, format conversion, "does this page contain string X", first-pass classification, boilerplate |
| **Sonnet (worker)** | Well-specified implementation with mild ambiguity | Routine code against a clear spec, structured writing, applying a known pattern across many files, drafting from an outline |
| **Opus (judge)** | Ambiguity, architecture, consequence | Design decisions, non-obvious debugging, verification rulings, security calls, anything where being confidently wrong is expensive, final synthesis |

**Transcription → cheap. Design → expensive.** That single distinction decides
most cases.

## The evidence rule (non-negotiable)

**Scouts return evidence. Judges return conclusions.**

A cheap model must hand back *quotes, values, file paths, line numbers, raw
extracts* — never a verdict you then trust. Ask a scout "does this source support
claim X?" and you'll get agreeable noise. Ask it "quote every sentence containing
this figure" and you get something a judge can rule on.

Phrase scout prompts as **retrieval**, never as **assessment**.

## Never delegate downward

- The verification gate itself (evidence-before-assertion rulings)
- Security, auth, privacy, or destructive-action decisions
- Anything where a confidently-wrong answer is worse than no answer
- The final synthesis where the pieces get reconciled

## What actually saves tokens

1. **Push ingestion down-tier.** A scout reads the 400-line file and returns the
   12 relevant lines.
2. **Prefer text over pixels.** Screenshots are expensive; page-text and
   accessibility-tree reads are far cheaper and usually more accurate. Screenshot
   only when the *rendering itself* is the thing being checked.
3. **Batch mechanical steps.** One call doing twenty actions beats twenty calls.
4. **Ask for the compressed artifact.** Have scouts write findings to a file and
   return a summary plus the path — don't pipe raw dumps through context.
5. **Don't re-read what you already know.** Re-reading a file you just wrote is
   pure waste.

**Parallel dispatch buys wall-clock, not tokens.** Fanning out five scouts costs
the same tokens as five serial scouts; it just finishes sooner. Parallelise for
latency, tier for cost.

## Dispatch patterns

**Scout → Judge** (the default, and the highest-value one)
Cheap model retrieves and quotes → expensive model rules. Use for any
verification, audit, or fact-check. Preserves the catch rate at a fraction of the
ingestion cost.

**Fan-out sweep**
N cheap scouts over N independent targets (files, URLs, records), each returning
a fixed-shape extract; one judge reconciles. Keep the return shape identical
across scouts so reconciliation is mechanical.

**Draft → Refine**
Mid-tier drafts to a clear spec; top-tier edits. Only worth it when the spec is
genuinely tight — otherwise you pay twice.

**Don't bother** when the task is small. Delegation has fixed overhead (prompt,
round-trip, reconciliation). Under roughly a page of material, just do it.

## Calibrating

Don't theorise about where the tier boundary sits — measure it. Take a
representative task, run it at two tiers, and diff the outputs. If they match,
the boundary is above that task; move it down permanently. Re-check when the
task shape changes.

Signals you tiered too low: output needed correction; the model asserted without
evidence; it missed something you then caught. Any of these means the delegation
lost money — move that task up a tier and keep it there.
