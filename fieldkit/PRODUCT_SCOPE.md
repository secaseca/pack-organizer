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
- Quantity, type, optional status and ordering live in a compact item popover.
- The popover is positioned within the viewport; only one item popover can be open at a time.
- A single-line status shows the active type, quantity and optional state.
- Category selection is not exposed as an item control; use drag-and-drop to move items between categories.

## Interface
- Backpack contents use a compact table-like layout.
- On narrow screens, row actions are grouped into a per-item menu while quantity and weight remain visible.
- Alerts, confirmations and rename prompts use in-app dialogs.

## Data model
- Gear: id, name, weight in grams, default type (`base`, `worn`, `consumable`), notes.
- Backpack: id, name, categories, baseGoal, collapsedCategories, items.
- Backpack item: gearId, category, quantity, backpack-specific type, optional, packed.
- A full backup contains the reusable gear library and every backpack.
- Data is stored locally in the browser. No account, sync, API or server.

## Excluded from this version
Trip planner, storage zones/kits, refill/restock, stock depletion, consumable deductions, AI, photo scanning, evacuation presets, archive and marketing/onboarding flows.
