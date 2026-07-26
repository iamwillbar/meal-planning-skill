# Mealie Cheatsheet (meal-planning skill)

Only the Mealie MCP tools this workflow uses. Full docs: the Mealie MCP tools reference.

## Core rules

- **Filters use slugs or UUIDs, never display names.** `tags=["quick-meals"]` ✅ /
  `tags=["Quick Meals"]` ❌. Resolve with `get_tags` / `get_categories` first.
- **`entry_type`** for meal plan entries ∈ `breakfast`, `lunch`, `dinner`, `side`.
- **Recipe entry vs free-text entry:** give a meal plan entry *either* `recipe_id` (UUID of an
  existing recipe) *or* `title` (free text like "Leftovers", "Eat out", "Simple pasta") — not both.

## Discovery — resolve slugs

- `get_tags(page?, per_page?)` → tags with slugs + UUIDs.
- `get_categories(page?, per_page?)` → categories with slugs + UUIDs.
- `get_tag_by_slug(tag_slug)` / `get_category_by_slug(category_slug)` → one organizer + its recipes.

## Recipes — find and inspect

- `get_recipes(search?, page?, per_page?, categories?, tags?, require_all_tags?, require_all_categories?)`
  - `categories` / `tags`: arrays of **slugs/UUIDs**.
  - `require_all_tags` / `require_all_categories`: `true` = AND, default `false` = OR.
  - Returns summaries incl. recipe **id** (UUID), name, slug, description.
- `get_recipe_concise(slug)` → essential fields for planning (timing, servings, ingredients). Use
  this, not the detailed variant, when planning.

## Links & images (for the review step)

Build these from fields `get_recipes` already returns (`slug`, `id`) plus the Mealie
base URL the agent is configured with. No extra tool call is needed.

- **Recipe page:** `<base>/g/<group>/r/<slug>` — link the recipe name in the proposal.
  `<group>` is the Mealie group slug (`home` on a default single-group instance).
- **Recipe image (thumbnail):** `<base>/api/media/recipes/<id>/images/min-original.webp`
  — `<id>` is the recipe **UUID**. Use `original.webp` for full size, `tiny-original.webp`
  for the smallest. A recipe with no image returns 404 here — skip it in the gallery.

Example (base `https://mealie.example`, group `home`):

- page → `https://mealie.example/g/home/r/chicken-tikka-masala`
- image → `https://mealie.example/api/media/recipes/9f8b…/images/min-original.webp`

## Meal plan — read and write

- `get_all_mealplans(start_date?, end_date?, page?, per_page?)` — dates `YYYY-MM-DD`. Read existing
  entries for the target range before writing to avoid duplicates.
- `get_todays_mealplan()` — today's entries.
- `create_mealplan(date, recipe_id?, title?, entry_type="breakfast")` — single entry.
- `create_mealplan_bulk(entries)` — preferred for a whole week. `entries` is a list of objects:
  ```json
  [
    { "date": "2026-07-13", "entry_type": "dinner", "recipe_id": "<uuid>" },
    { "date": "2026-07-14", "entry_type": "dinner", "title": "Leftovers from Monday" },
    { "date": "2026-07-15", "entry_type": "dinner", "title": "Eat out" }
  ]
  ```
  Each entry: `date` (ISO, required), `entry_type`, and either `recipe_id` or `title`.
