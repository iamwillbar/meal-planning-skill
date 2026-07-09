# Stronger Dietary Handling — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Upgrade the meal-planning skill to support per-person household diets, a restriction-vs-preference model, and split-protein meals that serve two diets from one base dish.

**Architecture:** All changes are edits to `SKILL.md` (a markdown instruction file the agent follows at runtime). A new convention — a household profile at `~/.config/meal-planning/household.md` — is introduced by the instructions themselves; no code and no test harness exist. "Verification" for each task is a coherence read-through and a dry-run trace against the worked example in the spec.

**Tech Stack:** Markdown. The skill drives Mealie MCP tools + a calendar tool at runtime; those are unchanged.

**Reference:** Full design at `docs/superpowers/specs/2026-07-09-dietary-restrictions-design.md`. Current skill at `SKILL.md`. Mealie tool shapes at `references/mealie-cheatsheet.md`.

## Global Constraints

- Household profile path is exactly `~/.config/meal-planning/household.md` (single household; no multi-household support).
- The profile format is prose bullets with inline `(restriction)` / `(preference)` / `(not allergy)` annotations — the skill parses prose, no strict schema.
- **Restrictions are never violated, for anyone, under any goal.** Only **preferences** may be traded off, and only with an explicit reason in the proposal.
- The split-protein ("protein on the side") option is forbidden when any affected member's restriction is an allergy that cross-contamination would violate.
- `entry_type` ∈ {`breakfast`, `lunch`, `dinner`, `side`}. Split add-on proteins are written as free-text `side` entries (`title`, no `recipe_id`).
- Keep existing skill conventions: slugs-not-display-names for filters, approval before writing to Mealie, `create_mealplan_bulk` for the week.
- Preserve the existing markdown style: `##`/`###` headings, tables, tight bullets, ~100-col wrapping.

---

### Task 1: Household profile + two-tier diet model (Step 1 + new concept section)

Introduces the persisted profile and the restriction/preference vocabulary the rest of the skill depends on.

**Files:**
- Modify: `SKILL.md` (Step 1 table + narrative; add a new "Dietary model" section after Step 1)

**Interfaces:**
- Produces (referenced by later tasks): the terms **restriction**, **preference**, **fully shared**, **split protein**, **separate meals**; the profile path `~/.config/meal-planning/household.md`; the allergy/cross-contamination gate.

- [ ] **Step 1: Edit Step 1 (Gather requirements)**

Replace the `Dietary` and `People` rows so the skill reads the profile and captures per-person diets. Add a line before/after the table:

```markdown
| Dietary | Read the household profile (below). Confirm per-person restrictions vs preferences; ask for anything missing or unclear. |
| People | Which household members are eating, to compare against recipe servings and resolve each person's diet. |

Read `~/.config/meal-planning/household.md` for the household's diets. If it is
missing, or the request names a person or diet not in it, offer to create or
update it, and do so on confirmation. When an item's restriction-vs-preference
status is unclear from the file, ask — the distinction is safety-critical.
```

- [ ] **Step 2: Add the "Dietary model" concept section** (immediately after Step 1)

```markdown
## Dietary model

Each dietary item is one of two tiers:

- **Restriction** — allergy, "no pork", religious/medical. **Never** violated, for
  anyone, under any goal.
- **Preference** — vegetarian-by-choice, "less red meat". The default target, but
  may be traded off **occasionally** to serve variety, efficiency, or the calendar
  — always flagged with a reason in the proposal.

**Allergy gate:** the restriction/preference split also decides whether the
split-protein trick is safe. "Protein on the side" is fine for a preference (e.g.
vegetarian by choice) but **forbidden** when an affected member's restriction is an
allergy that cross-contamination would violate.

Example `~/.config/meal-planning/household.md`:

    # Household

    - **Will** — omnivore, no restrictions
    - **Alex** — vegetarian (preference, not allergy)
    - **Sam** — no pork (restriction); shellfish allergy (restriction)
```

- [ ] **Step 3: Verify — coherence read**

Re-read `SKILL.md` Step 1 + new section top-to-bottom. Confirm: profile path matches the Global Constraints exactly; both tiers defined; allergy gate stated; example present. Confirm no dangling reference to the old single-"Dietary" flow.

- [ ] **Step 4: Commit**

```bash
git add SKILL.md
git commit -m "meal-planning: add household profile and two-tier diet model"
```

---

### Task 2: Resolution ladder + cooking-burden guardrail (Step 4)

Replaces the single "dietary compliance" bullet in Step 4 with the mixed-household selection logic.

**Files:**
- Modify: `SKILL.md` (Step 4 "Draft the plan", the priority-order list)

**Interfaces:**
- Consumes (from Task 1): restriction/preference tiers, allergy gate, the three outcome names.
- Produces (referenced by Task 3): the outcome labels **shared / split / separate** used in the proposal and write-back.

- [ ] **Step 1: Replace the dietary bullet in Step 4**

Current item 2 reads `**Dietary compliance** — never violate a hard restriction.`
Replace it with the ladder + guardrail:

```markdown
2. **Dietary compliance (mixed household)** — for each meal, take the first option
   that fits well:
   1. **Fully shared** — one recipe satisfying every member's restrictions *and*
      preferences. Default; strongly preferred.
   2. **Split protein** — base dish satisfies the restricted member(s); a separable
      add-on protein covers the others. Eligible only when **all** hold: the base
      is compliant on its own for the restricted member(s); the protein is added on
      top / on the side / cooked separately per the recipe (read
      `get_recipe_concise` — ingredients + instructions); and no affected member's
      restriction is a cross-contamination allergy. Written as a recipe entry + a
      free-text `side` entry.
   3. **Trade off a preference** — only if no good shared/split option exists,
      occasionally violate a *preference* (never a restriction), flagged with its
      reason in the proposal.
   4. **Separate meals** — last resort: distinct entries per diet.

   **Cooking burden is a cost to minimize.** If a night *can* be fully shared
   without violating a restriction, it **must** be — never reach for split/separate
   just to satisfy a preference. Fully-shared should cover most nights; split is
   occasional; separate is rare.
```

- [ ] **Step 2: Verify — dry-run trace**

Trace the spec's worked example against the edited Step 4: household = Will (omnivore) + Alex (vegetarian preference). Confirm "Chana masala" resolves to **fully shared** and "rice bowls + grilled chicken" resolves to **split** — and that a shellfish-allergy member would be blocked from any seafood side. Confirm the ladder stops at the first fit and the guardrail forbids gratuitous splitting.

- [ ] **Step 3: Commit**

```bash
git add SKILL.md
git commit -m "meal-planning: add mixed-household resolution ladder and burden guardrail"
```

---

### Task 3: Proposal table + split write-back + report (Steps 5 & 6)

Surfaces coverage/effort to the user and teaches the skill to write split meals into Mealie.

**Files:**
- Modify: `SKILL.md` (Step 5 proposal table; Step 6 write-back; Common mistakes)

**Interfaces:**
- Consumes (from Task 2): the shared / split / separate outcome labels.

- [ ] **Step 1: Expand the Step 5 proposal table**

Replace the existing table header and add a summary-line instruction:

```markdown
| Date | Meal | Recipe / entry | How it covers the household | Prep note (why) | Effort |
|------|------|----------------|-----------------------------|-----------------|--------|

Follow the table with a one-line summary of how many nights are **shared** vs
**split** vs **separate**, so over-splitting is visible before approval. Flag any
preference traded off and why. Still note where `servings` differs from headcount.
```

- [ ] **Step 2: Add split write-back to Step 6**

After the existing `create_mealplan_bulk` bullet, add:

```markdown
3. For a **split-protein** night, write the base dish as the `dinner` recipe entry
   **and** a free-text `side` entry on the same date for the add-on protein,
   labeled for whom (e.g. `title: "Grilled chicken — for the omnivores"`, no
   `recipe_id`). For **separate** meals, write distinct entries per diet.
4. Report back what was created, including the **shared / split / separate**
   breakdown for the week.
```

(Renumber the existing "Report back" bullet into step 4 above.)

- [ ] **Step 3: Add to Common mistakes**

```markdown
- Handling an **allergy** with a "protein on the side" add-on (cross-contamination
  can violate the restriction — only preferences qualify for split protein).
- Splitting or cooking separate meals when a fully-shared dish would satisfy
  everyone (needless cooking burden).
```

- [ ] **Step 4: Verify — full read-through**

Read `SKILL.md` end-to-end. Confirm: Step 5 table has the two new columns + summary line; Step 6 writes recipe + `side` entry with no `recipe_id` on the side; report includes the breakdown; Common mistakes covers the allergy and over-split traps. Confirm the shared/split/separate vocabulary is consistent across Steps 4–6 (no synonym drift).

- [ ] **Step 5: Commit**

```bash
git add SKILL.md
git commit -m "meal-planning: surface diet coverage in proposal and write split meals"
```

---

## Self-Review

**Spec coverage:**
- Household profile file → Task 1 ✓
- Two-tier diet model + allergy gate → Task 1 ✓
- Per-meal resolution ladder → Task 2 ✓
- Cooking-burden guardrail → Task 2 ✓
- Proposal table (coverage + effort + summary) → Task 3 ✓
- Split write-back (recipe + side) + breakdown report → Task 3 ✓
- Common-mistakes additions → Task 3 ✓

**Placeholder scan:** No TBD/TODO; every edit shows the exact markdown to insert.

**Consistency:** The labels **fully shared / split / separate** and terms **restriction / preference** are defined in Task 1 and reused verbatim in Tasks 2–3. Profile path is identical everywhere and matches Global Constraints.
