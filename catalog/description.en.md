The backpack is not bottomless any more. Every item takes room (litres), the backpack holds a limited volume — even when
the carry weight still allows more.

- **The volume of an item** — by the size of its icon in the inventory; ammo — by the part of the rounds left in the box
  (option "ammo takes no room").
- **The capacity** — a base one plus the backpack (small, normal, military, tourist) and the pockets of the outfit.
  Three modes: roomy, normal, tight.
- **A full backpack** does not let you pick up an item, take it from a body or a box, buy it or take it off a slot into
  the backpack. "Take all" takes as much as fits.
- **An overload** (a quest reward, a script) loses no items, but running and sprinting get slower until the extra is
  taken out.
- **The line "Volume: used / total"** next to the weight in the inventory, trade and search windows; an item under the
  cursor shows its own volume.
- **For other addons:** `addons.import("gwd_inventory_volume")`, the keys `inv_volume` and `inv_volume_capacity` in item
  sections.

Needs the engine with the event `actor_on_before_item_to_ruck`; on an older engine loot from bodies and boxes is not
limited. Weapons and gear in slots and on the belt take no room. The addon replaces no game files.
