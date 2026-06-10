# Larder — Weekly Deal-Led Meal Planner (PWA)

A single-file Progressive Web App that builds a week of meals around supermarket deals.

- **People** — scales every ingredient quantity.
- **Dietary requirements** — High protein, Vegetarian, Vegan, Pescatarian, Gluten-free, Dairy-free.
  Selecting Vegetarian/Vegan/Pescatarian **substitutes the protein** in each recipe
  (e.g. chicken → firm tofu, beef → soy mince, meat → fish), and Vegan also swaps dairy and eggs.
  The recipe method text updates to match the swapped protein.
- **Meal types** — Dinners (mapped to Mon–Sun), plus optional Breakfasts, Lunches, Snacks, Breads, Drinks, Desserts, each with its own count.
- **Deal-led generation** — recipes are scored by how many of their ingredients are on deal that week, so cheaper weeks are favoured.
- **Shopping list** — aggregated, grouped by aisle, with deal stickers, CSV export, and an indicative saving.

## Files
| File | Purpose |
|------|---------|
| `index.html` | The whole app (HTML + CSS + JS + 102-recipe dataset inline). Hostable on its own. |
| `manifest.json` | PWA metadata (name, icons, theme). |
| `sw.js` | Service worker — offline cache of the app shell. |
| `icon-192.png`, `icon-512.png` | Home-screen icons. |

## Run / install
Serve the folder over HTTP(S) — a service worker won't register from `file://`:

```bash
cd larder && python3 -m http.server 8080   # then open http://localhost:8080
```

On HTTPS (e.g. GitHub Pages, Azure Static Web Apps, Netlify) the browser will offer **Install / Add to Home Screen** and the app works offline.

## The data, honestly
- **Recipes (102).** Real, common dishes. Ingredient lists and quantities are factual; the
  method steps are paraphrased originals, not copied from any single source. Steps use a
  `{protein}` placeholder so substitution stays grammatically correct.
- **Deals (sample).** There is **no free, open API for live UK supermarket prices**
  (Tesco/Sainsbury's/ASDA/Aldi/Lidl/Morrisons do not publish one). The `DATA.deals` array
  holds realistic sample prices so the generator works today.

### Wiring real deal data
Replace the `DATA.deals` array (inside `index.html`) — or fetch it at runtime — with objects of the shape:

```js
{ "key":"chicken breast", "shop":"Tesco", "unit":"kg", "normal":6.50, "deal":4.50, "until":"Sun" }
```

`key` is matched as a lowercase substring against recipe ingredient names. Practical sources:
- A weekly CSV you maintain or paste in.
- Your own scheduled scraper writing JSON to a static endpoint.
- A paid aggregator (e.g. Trolley.co.uk's data) if you have access.

To load deals at runtime instead of inlining, swap the start of the script for:
```js
const DATA = await fetch("deals.json").then(r=>r.json());
```

## Extending recipes
Each recipe object: `{name, category, cuisine, baseProtein, servings, timeMins, tags, flags, ingredients[], steps[]}`.
- `baseProtein`: `chicken|beef|pork|lamb|fish|prawns|eggs|veg|none` (drives substitution).
- `flags`: `x-noveg` / `x-novegan` exclude a recipe from those diets where a swap wouldn't work.
- Put `{protein}` in steps wherever the main protein is named.

## Notes
- User settings and the last generated plan persist via `localStorage` (with an in-memory fallback).
- No server, no build step, no dependencies beyond two Google Fonts (which degrade to system fonts offline).
