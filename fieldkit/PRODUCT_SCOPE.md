# Pack Organizer — product scope

## Normal backpack mode
- Maintain a reusable gear list and multiple independent backpacks.
- Add gear from category search or the gear page; gear-page additions go to Uncategorized.
- Existing gear additions increment quantity and move the row to the searched category.
- One plain-text item-name summary opens the row's options.
- On mobile, a separate small subline shows `opt`, `C`, `W` and quantity as applicable.
- Item options include type, optional status, quantity and item ordering; category movement uses drag-and-drop.

## Packing mode
- Uses a separate static row structure with columns for checkbox, item name, type, quantity and weight.
- Only the packed checkbox is editable.
- Tapping anywhere in the row toggles the packed checkbox.
- Item-name options, category editing and drag handles are absent while packing.
- Column placement is explicitly defined for desktop, tablet and narrow mobile widths.

## Data model
- Gear: id, name, weight in grams, default type (`base`, `worn`, `consumable`), notes.
- Backpack: id, name, categories, baseGoal, collapsedCategories, items.
- Backpack item: gearId, category, quantity, backpack-specific type, optional, packed.
- Data is stored locally in browser `localStorage`; full backup contains the gear library and every backpack.

## Excluded
Trip planner, storage zones/kits, refill/restock, stock depletion, AI, photo scanning, evacuation presets and archive workflows.
