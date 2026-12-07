# Pack Organizer changelog

## 0.1.10 — Clean mobile status and packing rows
- Removed the duplicate desktop/mobile item-name triggers. Each normal row now has one plain-text name summary that opens the item options.
- Mobile status is consistently shown underneath the name using compact abbreviations: opt, C (consumable), W (worn) and quantity.
- Rebuilt packing-mode row styling with explicit, separate columns for checkbox, item name, type, quantity and weight.
- Increased CSS selector specificity for packing rows so legacy normal-row styles cannot move the item name into the type column.
- Kept packing-mode type and quantity columns separate on small phones and tablets.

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
