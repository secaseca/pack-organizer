# Pack Organizer

A small, local-first backpack planner adapted from FieldKit.

Open the app at [`fieldkit/index.html`](fieldkit/index.html). The app uses browser `localStorage`; it does not have accounts, cloud sync or a backend.

## Workflow
- Maintain one reusable gear list with default types, weights and notes.
- Create multiple independent backpacks. Add items inside categories or use **Add to** on the gear page to choose a backpack; gear-page additions go to Uncategorized.
- Search suggestions identify items already in the current backpack. Adding an existing item merges duplicates, increases its quantity and moves it to the searched category.
- Set an item's type and quantity independently inside each backpack.
- Click an item name to open its options; the name is plain clickable text rather than a button-shaped control.
- On mobile, optional and type statuses use full labels. For long names they appear below the name, while quantity sits before the weight.
- Packing mode shows static item details and permits changes only through packed checkboxes. Tapping anywhere on an item row toggles its checkbox.
- Review base, consumable, worn, pack and skin-out weights, set a base-weight goal, and inspect the seven heaviest items.
- Export/import the gear list, individual backpacks or a complete **full backup**. Full backups can be copied to the clipboard and restored from pasted JSON.

New gear starts at 0 g. Cancel the form at any time without entering a name or weight. Destructive confirmations and rename prompts use in-app dialogs.

## Backups
A full backup contains the entire gear library and every backpack. Restoring it replaces all data currently stored in that browser. Individual backpack files require their matching gear list to be imported first.

## Hosting
This is a static site. Enable GitHub Pages for the `main` branch with the repository root as the source; the root `index.html` redirects to the app.
