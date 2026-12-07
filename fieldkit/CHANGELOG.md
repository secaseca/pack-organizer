# Pack Organizer changelog

## 0.1.8 — Item name opens options
- Removed the ellipsis trigger; clicking the item name opens its options popover on desktop and mobile.
- Mobile item status appears alongside the name as optional/type/quantity when space allows.
- When the name is too long, optional/type status moves below the name and quantity appears immediately before the weight.
- Retained viewport-aware positioning and single-open behavior for item popovers.

## 0.1.7 — Backpack item controls
- Reworked adding existing gear to merge duplicate records, increment total quantity and move the item into the searched category.
- Kept packing checkboxes visible in normal mode while disabling edits until packing mode is enabled.
- Moved quantity editing into the mobile item-actions popover.
- Removed the category selector from item actions; category changes are handled by drag-and-drop.
- Added a one-line mobile summary for active item type, quantity and optional status.
- Made item popovers viewport-aware and exclusive: opening one closes any other open item menu.
- Added a styled confirmation before removing an item from a backpack.

## 0.1.6 — Compact backpack rows and safer data handling
- Search suggestions mark items already in the current backpack and show their current category. Adding again increments quantity and moves the item to the searched category.
- Reworked backpack contents into a clean, table-like list with category item count, percentage and total weight.
- Replaced always-visible mobile item controls with a compact per-item menu; quantity and weight remain visible in each row.
- Gear-page Add to places the item in Uncategorized in the selected backpack.
- New gear defaults to 0 g and can be cancelled without entering a name or weight.
- Added full-backup copy-to-clipboard and pasted-JSON restore.
- Replaced native alert, confirmation and rename prompts with styled in-app dialogs.
- Added responsive table, row, search, form and dialog layouts for phone widths while retaining desktop columns.

## 0.1.5 — Full backups and easier item management
- Added full-app JSON backup and restore, including the gear library, all backpacks, item quantities, per-backpack types, categories and settings.
- Changed the dark interface from green-tinted charcoal to neutral black/grey.
- Added drag-and-drop item movement between categories and relative placement inside a category.
- Added touch-friendly category selection and up/down item ordering controls.
- Made the Heaviest items section collapsible.
- Added an Add to action on every gear-list item to choose a destination backpack.
- Improved mobile spacing, navigation, statistics layout, item controls, dialogs and gear-list actions.

## 0.1.4 — Backpack-specific item controls
- Item type can be overridden independently in each backpack; gear-library types remain unchanged.
- Added per-item quantities and separate base, consumable, worn, pack and skin-out weights.
- Added a base-weight goal and a top-seven heaviest-items list with base-only/all-items filtering.
- Replaced the separate gear-picker panel with per-category search/add fields, matching gear suggestions and quick gear creation.
- Category names can be renamed in place; categories can be collapsed, reordered, added and deleted.
- Added a category manager popup with drag-and-drop ordering; items in deleted categories move to Uncategorized.
- Switched the default interface to dark mode.
- Backpack imports/exports preserve quantities, backpack-specific types, base goals and collapsed categories.

## 0.1.3 — Simplified backpack workflow
- Replaced FieldKit's trip checklist/storage workflow with a reusable gear library and multiple independent backpack lists.
- Gear records contain name, weight in grams, type (base, worn or consumable) and notes.
- Backpacks select from the shared gear library and organise items into backpack-specific categories.
- Optional items remain visible but are excluded from weight totals.
- Added category-weight donut, base/worn/consumable breakdown, packing mode and packed/unpacked checks.
- Added separate JSON export/import for the gear library and each backpack, including importing a backpack as a new list.
- Removed refill/restock, stock depletion, trip planning, storage kits, photo scanning, AI, evacuation presets and archive workflows.
- Data remains in browser localStorage; no account or backend.
