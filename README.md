# Pack Organizer

A small, local-first backpack planner adapted from FieldKit.

Open the app at [`fieldkit/index.html`](fieldkit/index.html). The app uses browser `localStorage`; it does not have accounts, cloud sync or a backend.

## Workflow
- Add equipment once in **Gear list** with its weight, type and notes.
- Create multiple backpacks and add items from the shared gear list.
- Assign each item to a category inside that backpack. Optional items remain visible but do not count toward weight.
- Use **Packing mode** to tick packed items.
- Export the gear list and each backpack as separate JSON files from **Backups**.

To restore everything on another browser/device, import the gear-list JSON first, then import each backpack JSON. Backpack files refer to gear by ID, so importing a backpack without its matching gear list is blocked.

## Hosting
This is a static site. Enable GitHub Pages for the `main` branch with the repository root as the source; the root `index.html` redirects to the app.
