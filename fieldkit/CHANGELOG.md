# Pack Organizer changelog

## 0.1.3 — Simplified backpack workflow
- Replaced FieldKit's trip checklist/storage workflow with a reusable gear library and multiple independent backpack lists.
- Gear records contain name, weight in grams, type (base, worn or consumable) and notes.
- Backpacks select from the shared gear library and organise items into backpack-specific categories.
- Optional items remain visible but are excluded from total and category weights.
- Added category-weight donut, base/worn/consumable breakdown, packing mode and packed/unpacked checks.
- Added separate JSON export/import for the gear library and each backpack, including importing a backpack as a new list.
- Removed refill/restock, stock depletion, trip planning, storage kits, photo scanning, AI, evacuation presets and archive workflows.
- Data remains in browser localStorage; no account or backend.
