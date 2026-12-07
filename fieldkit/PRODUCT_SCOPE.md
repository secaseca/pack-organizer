# Pack Organizer — product scope

## Workflow
1. Maintain one reusable gear library.
2. Create and choose between multiple independent backpacks.
3. Add items inside each backpack category by searching the reusable gear library; create a gear record when no match exists.
4. Edit an item's type and quantity independently for each backpack.
5. Rename, collapse, add, remove and reorder backpack-specific categories.
6. Mark items optional to keep them visible while excluding them from weight totals.
7. Enter packing mode and check off packed/unpacked items.
8. Review base, consumable, worn, pack and skin-out weights; set a base-weight goal and inspect the seven heaviest items.
9. Export/import the gear library and each backpack as separate JSON files.

## Data model
- Gear: id, name, weight in grams, default type (`base`, `worn`, `consumable`), notes.
- Backpack: id, name, categories, baseGoal, collapsedCategories, items.
- Backpack item: gearId, category, quantity, backpack-specific type, optional, packed.
- An item's backpack-specific type never changes its reusable gear-library type.
- Data is stored locally in the browser. No account, sync, API or server.

## Excluded from this version
Trip planner, storage zones/kits, refill/restock, stock depletion, consumable deductions, AI, photo scanning, evacuation presets, archive and marketing/onboarding flows.
