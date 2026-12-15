# Pack Organizer — product scope

## Normal backpack mode
- Maintain a reusable gear list and multiple independent backpacks.
- Add gear from category search or the gear page; gear-page additions go to Uncategorized.
- Existing gear additions increment quantity and move the row to the searched category.
- Laptop/desktop (min-width 701px, hover + fine pointer): inline `c`/`w`/`opt` toggles after the item name; no popup.
- Touch devices and narrow windows: one plain-text item-name summary opens the row's options.
- Backpacks can be duplicated (deep copy, new id, packed flags cleared); list rows show category count, item count and weight.
- Print button: A4 portrait. One full-width column if it fits at 8 pt or larger (max 12.5 pt); otherwise two columns, shrinking to 7 pt to stay on one page; very long lists use 8 pt over several pages. Kits print as a sub-block inside their category.
- On mobile, a separate small subline shows `opt`, `C`, `W` and quantity as applicable.
- Item options include type, optional status, quantity and item ordering; category movement uses drag-and-drop.

## Packing mode
- Uses a separate static row structure with columns for checkbox, item name, type, quantity and weight.
- Only the packed checkbox is editable.
- Tapping anywhere in the row toggles the packed checkbox.
- Item-name options, category editing and drag handles are absent while packing.
- Column placement is explicitly defined for desktop, tablet and narrow mobile widths.

## Select mode
- The gear list and backpack contents have a **Select** button: tick items, pick a destination (category or kit) and move them together. Not available in packing mode. Backpack items can only move into a kit they belong to.

## Gear list
- Gear is organised in categories (add, rename, reorder, collapse, delete; deleting moves gear and kits to Uncategorized). Each gear item has one category and at most one kit.
- A kit belongs to a gear category; gear in a kit always takes the kit's category. Gear is dragged between categories and into/out of kits.

## Kits
- A kit is a named group of gear with a note and total weight, created on the Gear list page.
- In a backpack a kit sits inside one category (all its items share that category) as a collapsible block, collapsed when first added. Items can be added from the kit all at once or one by one, and the whole kit can be moved to another category.
- An item dragged out of a kit onto a category becomes a loose item there; a kit block only accepts its own items. Category totals include kit items.
- A kit can be removed from a backpack (removes its items from that backpack only).
- Deleting a kit ungroups its gear; it does not delete gear or backpack items.

## Data model
- Gear: id, name, weight in grams, default type (`base`, `worn`, `consumable`), notes, category, kitId (or null).
- Kit: id, name, note, category (gear category), collapsed.
- Backpack: id, name, categories, baseGoal, collapsedCategories, collapsedKits, items.
- Backpack item: gearId, category, quantity, backpack-specific type, optional, packed, kitId (or null; only valid when it equals the gear's kitId; kit items share the kit's category).
- State: gear, kits, gearCategories, collapsedGearCategories, packs. Stored locally in browser `localStorage`.
- Full backup is version 3 (adds gearCategories and collapsedGearCategories); versions 1 and 2 still restore and are migrated.
- Repository layout: `index.html` (whole app, version in the `application-version` meta tag), `manifest.webmanifest`, README, CHANGELOG, PRODUCT_SCOPE, `.gitignore`.

## Excluded
Trip planner, storage zones, refill/restock, stock depletion, AI, photo scanning, evacuation presets and archive workflows.
