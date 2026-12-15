# Pack Organizer changelog

## 0.3.1 — Select mode, remove kit, tidier gear buttons
- **Gear list buttons** are one line each: `Categories`, `＋ Kit`, `＋ Gear`, `Select`.
- **Select mode** (gear list and backpack contents): tap **Select**, tick several items, choose a destination (a category, or a kit) and press **Move**. In a backpack, items moved to a category become loose items there, and only a kit's own items can be moved into that kit (others are skipped with a message). Select is not available in packing mode and ends when packing mode starts or you leave the page.
- **Remove kit** button on each kit in a backpack removes the kit and its items from that backpack (your gear list is unchanged).

## 0.3.0 — Kits inside categories, gear categories, one-column print
- **Backpack:** a kit now lives inside one of the backpack's categories instead of being its own section. The add-kit dialog asks which category to put it in, and the kit starts collapsed the first time it is added. Category weight, item count and share include the kit's items. A kit's **Move to category…** button moves the whole kit; dragging an item out of a kit onto a category still makes it a loose item, and dragging it back into its kit works as before (only that kit's own items are accepted). The donut chart is by category again.
- **Gear list:** gear now has top-level categories, like a backpack. Categories can be added, renamed (click the name), reordered, collapsed and deleted (**Categories** button). Kits sit inside a gear category, and gear in a kit follows the kit's category. Drag gear between categories and into or out of kits; the gear form and kit form have a Category field.
- **Print:** the sheet is a single full-width A4 column when the list fits at 8 pt or larger. Only longer lists switch to two columns (down to 7 pt to keep one page); very long lists keep 8 pt and continue on extra pages. Kits print as a shaded sub-block inside their category.
- **Data (backup version 3):** full backups and gear exports now include `gearCategories` and `collapsedGearCategories`; gear and kits have a `category`. Version 1 and 2 backups, gear files and data already saved in the browser still load: gear is placed in the category it already had in your backpacks (otherwise Uncategorized) and each kit goes with its gear.
- **Structure:** the repository is flat: `index.html` (the whole app, with its version in the `application-version` meta tag), `manifest.webmanifest`, `README.md`, `CHANGELOG.md`, `PRODUCT_SCOPE.md`, `.gitignore`. The `fieldkit/` folder, the redirect page and the `VERSION` file are removed.

## 0.2.1 — Print backpack list
- New **Print** button on the backpack page opens the browser print dialog (choose "Save as PDF" for a PDF). The list is laid out for A4 in two columns, with a header, weights, category and kit blocks, tick boxes, item details, quantities and weights.
- The app chooses a text size to fit the list on one page where possible; very long lists continue over additional pages.

## 0.2.0 — Kits
- Added named gear kits with notes and total weight. Kits can be created, edited, collapsed and deleted on the Gear list page.
- Gear can be grouped into kits; backpack contents can show kit blocks and add all or selected kit items.
- Full backups now include kits (version 2); older version 1 backups still load.

## 0.1.12 — Duplicate backpack and clearer list summary
- Added a **Duplicate** button to copy a backpack into a new one, with packed checkboxes cleared.
- Backpack list summaries now show category count, item count and weight.

## 0.1.11 — Inline item toggles on laptops
- On wide screens with a mouse/trackpad, item rows show inline `c`, `w` and `opt` toggles; quantity remains in its column.
- Touch devices and narrow windows keep the item-name options popup.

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
