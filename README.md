# Pack Organizer

A small, local-first backpack planner adapted from FieldKit.

Open the app at [`fieldkit/index.html`](fieldkit/index.html). The app uses browser `localStorage`; it does not have accounts, cloud sync or a backend.

## Backpack workflow
- Maintain one reusable gear list and multiple independent backpacks.
- Add gear from category search or use **Add to** in the gear page. Gear-page additions go to Uncategorized.
- Adding gear already in a backpack increases its quantity and moves it to the searched category.
- Item type, quantity and optional status are editable independently in each backpack.
- Each normal item row has one plain-text name summary that opens its options.
- On mobile, abbreviated status appears underneath the name: `opt`, `C` (consumable), `W` (worn), and quantity.
- Packing mode uses a separate static row layout with distinct checkbox, item, type, quantity and weight columns. Only the packed checkbox is editable; tapping anywhere on a packing row toggles it.
- Review base, consumable, worn, pack and skin-out weights, set a base-weight goal, and inspect the seven heaviest items.

## Backups
Export/import the gear list, individual backpacks or a complete **full backup**. Full backups can be copied to the clipboard and restored from pasted JSON. Restoring a full backup replaces all app data stored in the browser.

## Hosting
This is a static site. Enable GitHub Pages for the `main` branch with the repository root as the source; the root `index.html` redirects to the app.
