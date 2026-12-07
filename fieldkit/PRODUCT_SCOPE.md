# Pack Organizer — product scope

## Workflow
1. Maintain one reusable gear library.
2. Create multiple independent backpacks.
3. Add gear from a category search or use **Add to** on the gear page to select a backpack; gear-page additions go to Uncategorized.
4. Adding an item already in a backpack merges duplicates, increments total quantity and moves the item to the searched category.
5. Change an item's type and quantity independently per backpack.
6. Move and reorder items between categories using drag-and-drop.
7. Rename, collapse, add, remove and reorder backpack-specific categories.
8. Mark items optional to keep them visible while excluding them from weight totals.
9. Use packing mode to tick packed items; the checkboxes remain visible but disabled outside packing mode.
10. Review base, consumable, worn, pack and skin-out weights; set a base-weight goal and inspect the seven heaviest items.
11. Export/import the gear library, individual backpacks or complete app data as JSON; full backups also support clipboard copy and pasted JSON restore.

## Mobile item actions
- Clicking the item name opens its options popover.
- The one-line summary shows optional/type/quantity when space permits.
- For long item names, optional/type indicators move to a smaller line below the name and quantity appears immediately before the weight.
- Only one item popover can be open at a time; it is positioned inside the viewport.
- Category movement uses drag-and-drop; there is no category selector in the item options.

## Interface
- Backpack contents use a compact table-like layout.
- On narrow screens, quantity and weight remain visible in each item row.
- Alerts, confirmations and rename prompts use in-app dialogs.

## Data model
- Gear: id, name, weight in grams, default type (`base`, `worn`, `consumable`), notes.
- Backpack: id, name, categories, baseGoal, collapsedCategories, items.
- Backpack item: gearId, category, quantity, backpack-specific type, optional, packed.
- A full backup contains the reusable gear library and every backpack.
- Data is stored locally in the browser. No account, sync, API or server.

## Excluded from this version
Trip planner, storage zones/kits, refill/restock, stock depletion, consumable deductions, AI, photo scanning, evacuation presets, archive and marketing/onboarding flows.
