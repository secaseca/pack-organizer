# Pack Organizer — product scope

## Normal backpack mode
- Maintain a reusable gear list and multiple independent backpacks.
- Add gear from category search or the gear page; gear-page additions go to Uncategorized.
- Existing gear additions increment quantity and move the row to the searched category.
- Laptop/desktop (min-width 701px, hover + fine pointer): inline `c`/`w`/`opt` toggles after the item name; no popup.
- Touch devices and narrow windows: one plain-text item-name summary opens the row's options.
- Backpacks can be duplicated (deep copy, new id, packed flags cleared); list rows show category count, item count and weight.
- Print button: A4 portrait, two columns, with text sized to fit where possible.
- On mobile, a separate small subline shows `opt`, `C`, `W` and quantity as applicable.
- Item options include type, optional status, quantity and item ordering; category movement uses drag-and-drop.

## Packing mode
- Uses a separate static row structure with columns for checkbox, item name, type, quantity and weight.
- Only the packed checkbox is editable.
- Tapping anywhere in the row toggles the packed checkbox.
- Item-name options, category editing and drag handles are absent while packing.
- Column placement is explicitly defined for desktop, tablet and narrow mobile widths.

## Kits
- A kit is a named group of gear with a note and total weight; a gear item belongs to at most one kit.
- Kits are managed on the Gear list page. In a backpack, kit items render in a collapsible block and can be added as a group or individually.
- Deleting a kit ungroups its gear; it does not delete gear or backpack items.

## Data model
- Gear: id, name, weight in grams, default type (`base`, `worn`, `consumable`), notes, kitId (or null).
- Backpack: id, name, categories, baseGoal, collapsedCategories, collapsedKits, items.
- Backpack item: gearId, category, quantity, backpack-specific type, optional, packed, kitId (or null).
- Data is stored locally in browser `localStorage`; full backup (version 2) contains the gear library, kits and every backpack. Version 1 backups still restore.

## Excluded
Trip planner, storage zones, refill/restock, stock depletion, AI, photo scanning, evacuation presets and archive workflows.
