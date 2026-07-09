# Design: Stronger dietary handling for meal-planning

**Date:** 2026-07-09
**Status:** Approved (design), pending implementation
**Affects:** `SKILL.md`, new `~/.config/meal-planning/household.md` convention

## Problem

The meal-planning skill treats "Dietary" as one flat set of rules for the whole
plan, with a single hard line: "never violate a hard restriction." That doesn't
serve a **mixed-diet household**, where members have different needs and many
recipes can satisfy two diets at once by varying a **separable protein** (added on
top / on the side / minimal prep). Today the skill would either pick a lowest-
common-denominator meal or cook two entirely separate meals, missing the middle
ground.

## Goals

1. Model per-person dietary needs for a household, persisted so they aren't
   re-entered every week.
2. Distinguish **restrictions** (never violate) from **preferences** (violable
   occasionally to meet other goals).
3. Unlock recipes that serve multiple diets via a **split protein**, inferred from
   the recipe itself — no library curation required.
4. Keep cooking burden low: prefer one shared dish; use split/separate meals
   judiciously and make their cost visible.

## Non-goals

- No shopping-list generation (unchanged from current skill).
- No new Mealie data model; split meals reuse existing entry types.
- No structured recipe metadata / tagging requirement.

## Design

### 1. Household profile file

A markdown file the skill reads and maintains at
`~/.config/meal-planning/household.md`:

```markdown
# Household

- **Will** — omnivore, no restrictions
- **Alex** — vegetarian (preference, not allergy)
- **Sam** — no pork (restriction); shellfish allergy (restriction)
```

Behavior:

- At **Step 1 (Gather requirements)**, the skill reads this file instead of asking
  for diets every week.
- If the file is missing, or the request mentions a person/diet not in it, the
  skill offers to create or update it (and does so on confirmation).
- Each dietary item is classified as **restriction** or **preference** (see below).
  When the classification is unclear from the file, the skill asks — the
  distinction is safety-critical.

### 2. Two-tier diet model

Every dietary item is one of:

- **Restriction** — allergy, "no pork", religious, medical. **Never** violated,
  for anyone, under any goal. Inviolable.
- **Preference** — vegetarian-by-choice, "eat less red meat". The default target,
  but may be traded off **occasionally** to serve variety, ingredient efficiency,
  or calendar fit. Any trade-off is stated explicitly in the proposal with its
  reason.

The allergy-vs-preference distinction also gates the split-protein trick: "protein
on the side" is only safe for preference-based diets. A cross-contamination-
sensitive **allergy restriction** can never be handled by a shared cooking surface
/ side add-on.

### 3. Per-meal resolution ladder

For each meal in a mixed household, try in priority order and stop at the first
that fits well:

1. **Fully shared** — one recipe satisfying every member's restrictions *and*
   preferences. Default and strongly preferred.
2. **Split protein** — base dish satisfies the restricted member(s); a separable
   add-on protein covers the others. Eligible only when **all** hold:
   - the base is genuinely compliant on its own for the restricted member(s);
   - the protein is added on top / on the side / cooked separately per the recipe,
     inferred from `get_recipe_concise` (ingredients + instructions);
   - no affected member's restriction is an allergy that cross-contamination would
     violate.
   Written as a recipe entry + free-text `side` entry.
3. **Trade off a preference** — if no good shared/split option exists, occasionally
   violate a *preference* (never a restriction) to hit another goal; flagged in the
   proposal.
4. **Separate meals** — last resort: distinct entries per diet.

### 4. Cooking-burden guardrail

Effort is a cost to minimize across the week:

- If a night **can** be fully shared without violating a restriction, it **must**
  be — the skill does not reach for split/separate to satisfy a mere preference
  when a shared option exists.
- **Fully-shared should cover most nights**; split-protein is occasional; separate
  meals are rare.
- Every split/separate night is marked with its added effort so over-splitting is
  visible before approval.

### 5. Proposal & write-back

**Proposal table** gains household-coverage and effort columns:

| Date | Meal | Recipe / entry | How it covers the household | Prep note | Effort |
|------|------|----------------|-----------------------------|-----------|--------|
| Tue | dinner | Chana masala | Shared — all diets ✓ | quick | 1 dish |
| Thu | dinner | Rice bowls + grilled chicken (side) | Base veg for Alex; chicken on side for Will | — | split (+1) |

A summary line reports how many nights are shared vs split vs separate, so
over-splitting is obvious before the user approves.

**Write-back (Step 6):**

- **Shared** → single recipe entry (unchanged).
- **Split** → base recipe entry **plus** a free-text `side` entry labeled for whom
  (e.g. "Grilled chicken — for the omnivores") on the same date.
- **Separate** → distinct entries per diet.
- Report back includes the shared/split/separate breakdown.

## Changes to SKILL.md

- **Step 1** — add: read/maintain `~/.config/meal-planning/household.md`; classify
  each item as restriction vs preference.
- **New concept section** — two-tier diet model + allergy/cross-contamination gate.
- **Step 4** — replace the single "dietary compliance" bullet with the resolution
  ladder + cooking-burden guardrail.
- **Step 5** — expand the proposal table (coverage + effort columns, summary line).
- **Step 6** — add split-meal write-back (recipe + side entry) and breakdown report.
- **Common mistakes** — add: violating a restriction via a "side" add-on
  (cross-contamination); over-splitting when a shared dish exists.

## Open questions

None.
