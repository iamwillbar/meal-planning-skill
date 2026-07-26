---
name: meal-planning
description: Use when the user asks to plan meals — dinners, lunches, breakfasts, or a full week — for a set of days and wants the plan built in Mealie. Triggers on "plan my dinners", "meal plan for next week", mentions of dietary restrictions, number of people, leftovers, eating out, prep time, or working around a calendar/schedule.
---

# Meal Planning

## Overview

Turn a request for days + meals + diet + headcount into a calendar-aware, variety-balanced,
ingredient-efficient meal plan, and write it into Mealie **after the user approves it**. Source from
existing Mealie recipes; use free-text entries (e.g. "Leftovers", "Eat out") for gaps.

Tool argument shapes and the tools this workflow uses live in `references/mealie-cheatsheet.md`.
The user's calendar is read through whatever calendar tool the agent has (busy/free windows, event
times) — this skill is not tied to a specific provider.

## When to use

- User asks to plan meals/dinners/lunches for specific days or a week and wants it in Mealie.
- Request includes dietary needs, number of people, or "work around my schedule / prep time".

**Not for:** looking up a single recipe, editing one recipe, or generating a shopping list only.

## Step 1 — Gather requirements

Confirm these before planning; ask for whatever is missing:

| Input | Notes |
|-------|-------|
| Dates | Resolve relative dates ("next week") to explicit ISO dates (`YYYY-MM-DD`). |
| Meal slots | Which of `breakfast` / `lunch` / `dinner` / `side` per day. |
| Dietary | Read the household profile (below). Confirm per-person restrictions vs preferences; ask for anything missing or unclear. |
| People | Which household members are eating, to compare against recipe servings and resolve each person's diet. |

Read `~/.config/meal-planning/household.md` for the household's diets. If it is
missing, or the request names a person or diet not in it, offer to create or
update it, and do so on confirmation. When an item's restriction-vs-preference
status is unclear from the file, ask — the distinction is safety-critical.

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

## Step 2 — Read the calendar

Pull events for each target date and tag the day to drive selection:

| Signal | Tag |
|--------|-----|
| Busy day / short evening window | **quick meal** (or eat-out candidate) |
| Open evening | room for an **involved** recipe |
| Big-batch cook tonight, or early/late commitment next day | next night = **leftovers** |
| Travel / dinner event / social plans | **eat out** |

## Step 3 — Survey Mealie recipes

1. Resolve dietary/quick filters to **slugs first** with `get_tags` / `get_categories`. Filters take
   slugs or UUIDs, **never display names**.
2. `get_recipes` with `search` / `categories` / `tags` to find candidates.
3. `get_recipe_concise` on candidates to read time, servings, and ingredients.
4. Prefer recipes not made recently (check last-made) for variety.

## Step 4 — Draft the plan

Apply in priority order:

1. **Calendar constraint** per day (quick / involved / leftovers / eat out).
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
3. **Variety** — rotate proteins, cuisines, and cooking methods; avoid repeats.
4. **Ingredient overlap** — reuse a perishable across 2–3 meals and cluster its uses so it's consumed
   before spoiling. Assume ~2 shopping trips per 7 days: front-load meals using trip-1 perishables,
   put trip-2 perishables in later meals.
5. Fill leftovers / eat-out / simple-meal slots as **free-text entries** (no recipe). To seed a
   leftovers night, deliberately place a recipe that serves more than the headcount the night before.

Note where a recipe's `servings` differs from headcount and flag scaling in the proposal
(informational — no shopping list is produced).

## Step 5 — Propose & confirm

Present a table and ask the user to approve or tweak. **Do not write to Mealie yet.**

| Date | Meal | Recipe / entry | How it covers the household | Prep note (why) | Effort |
|------|------|----------------|-----------------------------|-----------------|--------|

**Link each Mealie recipe** in the "Recipe / entry" column to its recipe page, e.g.
`[Chicken Tikka Masala](https://<mealie-host>/g/<group>/r/<slug>)`. Free-text entries
(Leftovers, Eat out, simple meals) have no recipe — leave them as plain text.

After the table, add a **photo gallery** for the proposed recipes so the user can see
them at a glance (images render on surfaces that support them; the links above always
work). One thumbnail per distinct recipe, captioned with its name:

    ![Chicken Tikka Masala](https://<mealie-host>/api/media/recipes/<recipe_id>/images/min-original.webp)

See `references/mealie-cheatsheet.md` for how to build the page and image URLs from the
`slug` and `id` returned by `get_recipes`. Skip the gallery entry for any recipe with no
image.

Follow the gallery with a one-line summary of how many nights are **shared** vs
**split** vs **separate**, so over-splitting is visible before approval. Flag any
preference traded off and why. Still note where `servings` differs from headcount.

## Step 6 — Write to Mealie

After approval:

1. `get_all_mealplans` for the date range to avoid duplicating existing entries.
2. `create_mealplan_bulk` — one entry per slot with `date` (ISO), `entry_type`, and either
   `recipe_id` (existing recipe) **or** `title` (free-text: leftovers, eat out, simple meal). Never
   both.
3. For a **split-protein** night, write the base dish as the `dinner` recipe entry
   **and** a free-text `side` entry on the same date for the add-on protein,
   labeled for whom (e.g. `title: "Grilled chicken — for the omnivores"`, no
   `recipe_id`). For **separate** meals, write distinct entries per diet.
4. Report back what was created, including the **shared / split / separate**
   breakdown for the week.

## Mealie gotchas

- Tag/category filters need **slugs or UUIDs**, not display names — look them up first.
- `entry_type` ∈ {`breakfast`, `lunch`, `dinner`, `side`}.
- Recipe entries need the recipe **UUID** (from `get_recipes`); free-text entries use `title` with
  no `recipe_id`.
- Prefer `create_mealplan_bulk` for a whole week over one call per slot.

## Common mistakes

- Writing to Mealie before the user approves the draft.
- Filtering recipes by display name instead of slug (returns nothing).
- Ignoring the calendar — putting a 90-minute recipe on a packed evening.
- Over-repeating a protein or cuisine across the week.
- Buying a perishable used in only one meal (waste); not clustering its uses.
- Forgetting to flag when a recipe serves fewer/more than the headcount.
- Handling an **allergy** with a "protein on the side" add-on (cross-contamination
  can violate the restriction — only preferences qualify for split protein).
- Splitting or cooking separate meals when a fully-shared dish would satisfy
  everyone (needless cooking burden).
