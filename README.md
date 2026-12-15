# Pack Organizer

A small, local-first backpack planner adapted from FieldKit.

Open [`index.html`](index.html). The whole app is that one file. The app uses browser `localStorage`; it does not have accounts, cloud sync or a backend.

## Backpack workflow
- Maintain one reusable gear list and multiple independent backpacks.
- Add gear from category search or use **Add to** in the gear page. Gear-page additions go to Uncategorized.
- Adding gear already in a backpack increases its quantity and moves it to the searched category.
- Item type, quantity and optional status are editable independently in each backpack.
- On a laptop/desktop (wide screen + mouse), each item shows clickable `c`, `w` and `opt` toggles after its name; quantity is edited in the quantity column.
- On touch devices and narrow windows each normal item row has one plain-text name summary that opens its options.
- On mobile, abbreviated status appears underneath the name: `opt`, `C` (consumable), `W` (worn), and quantity.
- Packing mode uses a separate static row layout with distinct checkbox, item, type, quantity and weight columns. Only the packed checkbox is editable; tapping anywhere on a packing row toggles it.
- Review base, consumable, worn, pack and skin-out weights, set a base-weight goal, and inspect the seven heaviest items.

- **Duplicate** a backpack from its page to start a new trip from an existing list (packed checkboxes reset).
- The backpack list shows `categories · items · weight` for each backpack.
- **Gear categories:** the gear list is organised in categories (add, rename, reorder, collapse, delete) and kits sit inside them. Drag gear between categories and kits.
- **Kits** are named groups of gear (with a note and total weight) created on the Gear list page. In a backpack a kit sits inside a category as a collapsible block (collapsed when first added). Add the whole kit or only some of its items, move it to another category, or drag an item out of it.
- **Select** several items (gear list or backpack contents) and move them to a category or kit in one go. A kit in a backpack can be removed with its **Remove kit** button.
- **Print** a backpack from its page: A4, one full-width column when it fits at 8 pt or larger, otherwise two columns (down to 7 pt), with extra pages only for very long lists. Use "Save as PDF" in the print dialog for a PDF.

## Backups
Export/import the gear list (with its categories and kits), individual backpacks or a complete **full backup** (backup version 3; versions 1 and 2 still restore). Full backups can be copied to the clipboard and restored from pasted JSON. Restoring a full backup replaces all app data stored in the browser.

## Hosting
This is a static site. Enable GitHub Pages for the `main` branch with the repository root as the source; `index.html` is the app.

## Files
```
index.html            the entire application (version in the application-version meta tag)
manifest.webmanifest
README.md
CHANGELOG.md
PRODUCT_SCOPE.md
.gitignore
```
