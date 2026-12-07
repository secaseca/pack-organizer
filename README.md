# Pack Organizer

A small, local-first backpack planner adapted from FieldKit.

Open the app at [`fieldkit/index.html`](fieldkit/index.html). The app uses browser `localStorage`; it does not have accounts, cloud sync or a backend.

## Workflow
- Maintain one reusable gear list with default item types, weights and notes.
- Create multiple independent backpacks; add gear from a search field at the end of each category, or create a new gear-list entry when there is no match.
- Set an item's type separately inside each backpack (base, consumable or worn) and adjust its quantity without changing the reusable gear record.
- Rename, collapse, add, delete and drag to reorder backpack-specific categories.
- Mark items optional to keep them visible while excluding them from weight totals.
- Use packing mode to tick packed items.
- Review base, consumable, worn, pack (base + consumable) and skin-out (pack + worn) weights, set a base-weight goal, and inspect the seven heaviest items.
- Export the gear list and each backpack as separate JSON files from **Backups**.

To restore everything on another browser/device, import the gear-list JSON first, then import each backpack JSON. Backpack files refer to gear by ID, so importing a backpack without its matching gear list is blocked. Backpack exports preserve quantities, backpack-specific item types, base-weight goals and collapsed categories.

## Hosting
This is a static site. Enable GitHub Pages for the `main` branch with the repository root as the source; the root `index.html` redirects to the app.
