# Pack Organizer changelog

## 0.1.9 — Packing mode and item-name polish
- Removed the button background and shape from desktop item-name click targets; names remain keyboard accessible.
- Expanded mobile status wording to full labels such as “optional · worn” rather than abbreviated/truncated text.
- Packing mode now renders static rows with separate item, type, quantity and weight columns.
- Only packed checkboxes are editable in packing mode; item, quantity, type, category and backpack editing controls are hidden or disabled.
- Clicking anywhere on a packing-mode item row toggles its packed checkbox.
- Drag handles and item option popovers are absent from packing rows.
- Adjusted the type and quantity columns to prevent “base” and “×1” from overlapping.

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
