# Pack Organizer — product scope

## Workflow
1. Maintain one reusable gear library.
2. Create multiple independent backpacks.
3. Add gear inside each backpack category, or use **Add to** from the gear library to choose a destination backpack.
4. Change an item's type and quantity independently per backpack.
5. Drag items between categories and reorder them within categories; touch controls provide category selection and up/down ordering.
6. Rename, collapse, add, remove and reorder backpack-specific categories.
7. Mark items optional to keep them visible while excluding them from weight totals.
8. Use packing mode to tick packed items.
9. Review base, consumable, worn, pack and skin-out weights; set a base-weight goal and inspect the seven heaviest items.
10. Export/import the gear library, individual backpacks or the complete app data as JSON.

## Data model
- Gear: id, name, weight in grams, default type (`base`, `worn`, `consumable`), notes.
- Backpack: id, name, categories, baseGoal, collapsedCategories, items.
- Backpack item: gearId, category, quantity, backpack-specific type, optional, packed.
- A full backup contains the reusable gear library and every backpack.
- Data is stored locally in the browser. No account, sync, API or server.

## Excluded from this version
Trip planner, storage zones/kits, refill/restock, stock depletion, consumable deductions, AI, photo scanning, evacuation presets, archive and marketing/onboarding flows.
