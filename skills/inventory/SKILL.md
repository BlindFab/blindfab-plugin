---
name: inventory
description: Use when the person asks about inventory in BlindFab, such as products, stock on hand, where stock is kept, locations holding more than they should, placement rules, automatic product naming, or the warehouse kiosk.
---

# Inventory in BlindFab

Read the `blindfab` skill first.

## Reading stock and products

- Find products, stock and locations with `search_records`, then `read_record`.
- For "how much do we have", use `read_stock` with the product's id: it gives sealed full units
  separately from tracked pieces and their measured total. Search alone never shows the balance.
- Give quantities exactly as BlindFab returns them, with their units. BlindFab keeps every amount
  in one unit and converts it itself; if you convert, say which way.
- Use the company's own words for its stock. Companies name their products and stock units
  differently, so repeat the names BlindFab returns rather than guessing a generic word.

## Finding and fixing over-full locations

The check **Locations Holding More Than Their Rule Allows** (`check_inventory_over_full_locations`)
finds locations whose placement rule allows one product or one item but hold more.

1. Run the check. It changes nothing.
2. Show the person what it found: each location, what is in it and what the rule allows.
3. If they want it fixed, the fix it feeds is **Keep the Newest Piece in Each Location**
   (`preview_inventory_keep_newest_in_location`). Propose it only for the locations the check found and the
   person agreed to.
4. Apply only after a yes. The person can undo it.

## Changes BlindFab can make from here today

Each preview tool has a matching apply tool; use the ones that exist.

| Change                                 | Preview tool                                |
| -------------------------------------- | ------------------------------------------- |
| Product Naming                         | `preview_inventory_product_naming`          |
| Placement Rule                         | `preview_inventory_placement_rule`          |
| Keep the Newest Piece in Each Location | `preview_inventory_keep_newest_in_location` |
| Kiosk Profile (warehouse)              | `preview_inventory_kiosk_profile`           |

- **Placement Rule** says whether each matching location holds one product or one item, which
  locations it covers, and whether it is on.
- **Product Naming** turns automatic product names on or off.
- **Kiosk Profile** decides what people can do at a shared warehouse tablet.

## When there is no action for it

Receiving, moving, counting or adjusting stock may not be available from here yet. Say so and give
the steps from `read_help`.
