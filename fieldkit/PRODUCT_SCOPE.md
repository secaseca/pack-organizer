# Pack Organizer — product scope

## Workflow
1. Maintain one reusable gear library.
2. Create and choose between multiple backpacks.
3. Add gear-library items to a backpack and assign each item to a backpack-specific category.
4. Mark items optional to keep them visible while excluding them from weight totals.
5. Enter packing mode and check off packed/unpacked items.
6. Review total weight, packed weight, category weight distribution and base/worn/consumable weight breakdown.
7. Export/import the gear library and each backpack as separate JSON files.

## Data model
- Gear: id, name, weight in grams, type (`base`, `worn`, `consumable`), notes.
- Backpack: id, name, categories, items.
- Backpack item: gearId, category, optional, packed.
- Data is stored locally in the browser. No account, sync, API or server.

## Excluded from this version
Trip planner, storage zones/kits, refill/restock, stock quantities, consumable deductions, AI, photo scanning, evacuation presets, archive and marketing/onboarding flows.
