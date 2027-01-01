# Nutrients

By Weng (Weng Fei Fung).

![Last Commit](https://img.shields.io/github/last-commit/Siphon880gh/nutrients/main)
<a target="_blank" href="https://github.com/Siphon880gh" rel="nofollow"><img src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" alt="Github" data-canonical-src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" style="max-width:8.5ch;"></a>
<a target="_blank" href="https://www.linkedin.com/in/weng-fung/" rel="nofollow"><img src="https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin&labelColor=blue" alt="Linked-In" data-canonical-src="https://img.shields.io/badge/LinkedIn-blue?style=flat&amp;logo=linkedin&amp;labelColor=blue" style="max-width:10ch;"></a>
<a target="_blank" href="https://www.youtube.com/@WayneTeachesCode/" rel="nofollow"><img src="https://img.shields.io/badge/Youtube-red?style=flat&logo=youtube&labelColor=red" alt="Youtube" data-canonical-src="https://img.shields.io/badge/Youtube-red?style=flat&amp;logo=youtube&amp;labelColor=red" style="max-width:10ch;"></a>

You log the foods you ate for each day of the week. Each line is matched to a **food definition** that stores that food’s macros and nutrients. Those values roll up into the dashboards: daily/weekly macros and calories, **micronutrients** vs daily targets, and **longevity** nutrients by section. Your **TDEE**, **body weight**, and **gender** shape nutrient targets and macro and calorie goals.

Client-only nutrition tracker for weekly meals and reusable food definitions. The app runs from static files: `index.html`, `styles.css`, and `app.js`. Sample food data lives in `data-food/definitions-food.json`.

## Quick start

Serve the folder over HTTP (required for `fetch` of sample JSON), then open `index.html`:

```bash
python3 -m http.server 8765
# open http://localhost:8765/
```

Built-in definitions load automatically on every visit — no import step:

1. **Food definitions** — `data-food/definitions-food.json` is always included. Foods you add (or built-ins you edit or delete) are saved locally and listed after the built-ins; **Restore built-ins** undoes edits/deletes to built-ins.
2. **Exercise definitions** — `data-exercises/definitions-exercise.json` is always included; exercises you add in **Exercise Definitions** are saved locally after the built-ins.
3. **Food entry** — optional: in the Mon–Sun day-meals area, click **Import sample** to load `data-food/day-meals.json` for the current week.

Type food names in day meals that match your definitions; macros, micros, and longevity totals update automatically.

## How it works

### Dashboard — macros and calories

Empty week before any meals are logged:

![Dashboard with no meals logged](docs/screenshots/01-dashboard-empty.png)

After importing sample meals, each day shows protein, carbs, fats, and total calories:

![Dashboard with sample meals](docs/screenshots/06-dashboard-populated.png)

### Food definitions

Define reusable foods with macros, micronutrients, and longevity fields. Start empty:

![Food definitions empty state](docs/screenshots/02-food-definitions-empty.png)

Click **Import sample** to load bundled definitions (trail mix, peanuts, eggs, rice, and more):

![Food definitions after Import sample](docs/screenshots/03-food-definitions-sample.png)

### Food entry — Mon–Sun meals

Log what you ate each day. Lines can include a serving multiplier (e.g. `* 2`). Start a line with `//` or `#` to add a comment (ignored for matching and totals). On an empty line, the food-entry tip offers **Add comment with //**, **Add comment with #**, and **Add divider ---**.

![Food entry before Import sample](docs/screenshots/04-food-entry-empty.png)

**Import sample** fills the week with example meals. Matched foods are highlighted and roll up to the dashboard:

![Food entry with sample meals](docs/screenshots/05-food-entry-sample.png)

Here's a food entry that uses multipliers `*4`, divider lines, and comments (doesn't cause matching errors):
![Food entry with multipliers and dividers](docs/screenshots/05b-food-entry-sample-divider.png)


### Micro requirements

Weekly average (or per-day) intake vs FDA % DV or IOM body-weight minimums. Set body weight in Settings for nutrients without an FDA DV:

![Micro requirements panel](docs/screenshots/07-micro-requirements.png)

Nutrient cards show % of target with color-coded status:

![Micronutrient cards](docs/screenshots/08-micro-nutrients.png)

### Longevity and wellness

Longevity nutrients by section — fats, omegas, fiber, and related compounds for healthy aging:

![Longevity and wellness panel](docs/screenshots/09-longevity-wellness.png)

% DV bars for aim nutrients (higher is better) and limit nutrients (lower is better):

![Longevity nutrient bars](docs/screenshots/10-longevity-nutrients.png)

## App Data

- `data-food/definitions-food.json` contains bundled food definitions for import.
- `definitions-micronutrients.json` and `definitions-longevity.json` contain nutrient explanation copy.
- `demographic-dv.js` and `longevity-dv.js` provide daily value targets.
- Browser `localStorage` (via `persist.js` / `NutrientsPersist`) stores food definitions, day meals, favorites, and settings across sessions. See `specs-data-persistence.md`.
- `migrations/food-text.json` renames food text already saved in this browser. See **Food text migrations** below.

## Food text migrations

Use this when a food name changes and older diary lines should follow it. Edit `migrations/food-text.json`. Each rule replaces `from` with `to`.

```json
{
  "rules": [
    {
      "id": "2026-10-22-hk-cafe-chicken-steak-with-skin",
      "from": "Hong Kong Cafe Style - Chicken Steak 1 piece (about 5 oz cooked, palm-sized)",
      "to": "Hong Kong Cafe Style - Chicken Steak 1 piece with skin (about 5 oz cooked, palm-sized)"
    }
  ]
}
```

On each load, the app searches stored nutrients data for that exact text and rewrites it. This covers every account on this browser: past days, saved meals, food definition names, and quiz favorites. A serving operator after the name stays put, so a line ending in `*2` or `* 2/3` is still `*2` or `* 2/3` after the rename.

Leave a rule in the file after it has run. Once the old text is gone, later loads change nothing.

Also update the sample JSON so new imports use the new name:

```bash
node scripts/apply-food-text-migrations.js
```

That applies the same rules inside the sample food file, sample day meals, and the other food JSON files. It replaces the text only and does not reformat those files. Then reload the app so saved history in this browser is updated too.

## QA Food Definitions Tool

Use `.agents/skills/qa-definitions-food.json` to audit food definition nutrients with AI.

The tool explains its purpose when invoked, asks which sample file to QA, asks whether to use the default nutrient set or a custom list, then rotates through nutrient-food pairs that still need review.

Then use `.agents/skills/qa-definitions-food-label-gaps.json` for a second pass. Nutrition Facts labels don't have to list most vitamins and minerals (vitamins A, C, E, K, the B vitamins, biotin, folate, phosphorus, iodine, magnesium, zinc, selenium, copper, manganese, chromium, molybdenum, chloride, choline), so a branded or restaurant food copied from its label is checked against USDA FoodData Central and NIH ODS data instead. Run `node scripts/run-label-gap-qa.js` to list what is still missing or 0 without a verified-zero note.

Example prompt to invoke tool: "Let's QA the food definitions at data-food/" 

Default audit nutrients:
- Magnesium
- Potassium
- Calcium
- Zinc
- Vitamin D
- Vitamin A
- Vitamin C
- Fiber

The QA flow only asks AI about foods where the selected nutrient is `0` or missing. Reviewed pairs are tracked by hash key:

```text
{nutrientKey}|{foodName}
```

The default progress file is `data-food/definitions-food-qa-checked.json`.

Example prompt with the definitions file opened:

```
Use qa skill that's found locally and make sure the food definitions have Manganese amounts if a food has it.
```

## Categorize Food Definitions Tool

Use `.agents/skills/categorize-food-definitions.json` to find food names that match no category in `definitions-food-categories.json`, then assign them to an existing category (extend patterns) or a new category. Categories can also define `sourcePatterns` (and `notesPatterns` for foods without a source); the Recipes category uses these to collect Recipes-app foods without adding a prefix to their names.

Helper: `node scripts/list-uncategorized-foods.js [--json] [foods.json]`

Example prompt: "Categorize any uncategorized foods"
