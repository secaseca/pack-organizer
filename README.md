# Pack Organizer

A small, local-first backpack planner adapted from FieldKit.

Open the app at [`fieldkit/index.html`](fieldkit/index.html). The app uses browser `localStorage`; it does not have accounts, cloud sync or a backend.

## Workflow
- Maintain one reusable gear list with default types, weights and notes.
- Create multiple independent backpacks. Add items inside categories or use **Add to** on the gear page to choose a backpack.
- Set an item's type and quantity independently inside each backpack.
- Drag items between categories and into a specific position within a category. On touch screens, use the category selector and up/down controls.
- Rename, collapse, add, delete and drag to reorder categories.
- Mark items optional to keep them visible while excluding them from weight totals.
- Use packing mode to tick packed items.
- Review base, consumable, worn, pack and skin-out weights, set a base-weight goal, and inspect the seven heaviest items.
- Export the gear list, individual backpacks or a **full backup** containing all app data from **Backups**.

A full backup restores the gear list and all backpacks together, replacing the data currently stored in that browser. Individual backpack files require their matching gear list to be imported first.

## Hosting
This is a static site. Enable GitHub Pages for the `main` branch with the repository root as the source; the root `index.html` redirects to the app.
