Русский: [README.md](README.md)

<img src="https://raw.githubusercontent.com/Global-War-Addons/gwd_inventory_volume/main/catalog/icon.webp" width="112" align="right" alt="Backpack Capacity">

# gwd_inventory_volume — "Backpack capacity"

**Global-War-Dev** · [Player guide](https://github.com/Global-War-Addons/gwd_inventory_volume/blob/main/catalog/description.en.md) · [Latest release](https://github.com/Global-War-Addons/gwd_inventory_volume/releases/latest)

In the launcher, open **Addons → Catalog**, or download `gwd_inventory_volume-<version>.zip` and install it from **Addons → Installed**.

Backpack space is measured in litres. Larger backpacks and outfit pockets let you carry more, while overfilling slows you down.

## How it works

- **What takes room.** The items in the backpack. Items in slots (weapons, outfit, helmet, backpack, detector...) and on
  the belt take no room.
- **The volume of an item** (the first found): the key `inv_volume` of the item section → `[volumes]` of
  `configs/gwd_inventory_volume/volumes.ltx` → the size of the icon `inv_grid_width × inv_grid_height × cell_volume`
  (0.5 l per cell). Ammo — by the part of the box: `volume × rounds / box_size` (the option "Ammo takes room" turns it
  off). Quest items and `[no_volume]` (bolts) take no room.
- **The capacity:** `base_capacity` (25 l) + what the equipped items give: the key `inv_volume_capacity` of the section →
  `[capacity]` of the ltx (backpacks: 15 / 25 / 35 / 45 l) → a backpack without an entry `additional_inventory_weight × 2`,
  an outfit `outfit_capacity` (5 l). All of it times the mode of the option "Capacity" (×1.5 / ×1 / ×0.75).
- **Refusals.** No room — the item is not taken, the screen says "No room in the backpack: needs N l, M l free":
  - a pick up from the world (`actor_on_before_item_take`);
  - the search window of a body / a box / the equipment of a partner: drag, double click, "Take all" (takes what fits,
    the rest stays) — the engine event `actor_on_before_item_to_ruck`;
  - taking an item off a slot or the belt into the backpack (the option "No unequipping into a full backpack");
  - a deal: the volume bought minus the volume sold does not fit — no deal (`actor_on_before_trade_deal`).
- **Overload.** What comes without a veto: rewards and script gifts, an item pushed out of its slot by another one (a
  weapon or helmet swap). The backpack gets overloaded, running and sprinting slow down along a smooth curve: at
  `hard_limit` (140 % of the volume) running −20 %, sprinting −50 %. The option "Overload penalties" turns it off. The
  values are changed by deltas only (like gwd_body_health), changes of others are kept.
- **The line "Volume: used / total l"** — next to the weight in the inventory, trade and search windows; an item under the
  cursor adds its own volume. Colour: green, yellow from 80 %, red when overloaded.
- **Settings** — the tab "Backpack capacity" (order 997).

## An older engine

The event `actor_on_before_item_to_ruck` is sent by the new engine build only (`CUIActorMenu::ToBag`, "Take all"). On an
older build it never comes: the pick up, the trade, the line and the penalties work, moves from a body, a box or a slot
into the backpack are not limited.

## For other addons

`local api = addons.import("gwd_inventory_volume")` (an optional dependency: `load_after = gwd_inventory_volume`):
`api.item_volume(obj_or_section)`, `api.used()`, `api.capacity()`, `api.free()`,
`api.can_fit(obj_or_section_or_litres)`. Export version `1.0`. An own item gets a volume by the key `inv_volume`, own gear
gives room by the key `inv_volume_capacity`.

## Save

Writes nothing: the volume is counted from the inventory and the ltx. The addon switched off — the penalties are taken
back, nothing stays in the save.

## Known limits

- "Take all" asks for every item before the first one reaches the actor: the addon counts the permitted ones itself
  ("pending", `pending_ms`).
- The volumes by icons are a starting balance; exact values go to `[volumes]`.
- The exchange with a partner through the equipment window is limited only towards the actor (`"npc"`), the volume of
  the partner is not counted.
- A picked up item the engine puts straight into its free slot (`default_to_ruck = false`) is not checked. A pick up
  onto the belt (artefacts) is checked like the backpack.
- When the addon permits a move and another subscriber cancels it later, the volume of the item is held up to
  `pending_ms` (3 s).
- Taking a backpack or an outfit off into the backpack counts that the capacity drops by what this item gave.

## Checks

Tested in game.
