# Items

Items are equipment pieces that grant bonuses to player stats when used. Each
item defines base damage values and optional stat-bonus effects scaled by player
level.

Source of truth: `mods/core/items/*.json`, loaded via the mod system. Each item
defines a name, glyph, slot, base damage range, and optional stat-bonus effects
expressed as formulas (see the `mods/core/stats.json` registry for the complete
list of stats an item can reference). **If you add or change an item's stats,
update this page in the same change.**

## Iron Sword *(first weapon)*

| Attribute | Value |
|---|---|
| Glyph | `/` |
| Type | weapon |
| Slot | main_hand |
| Base Damage | 4–9 |

**Effect:** Strength bonus, scaling with level: `level*1.5+2`

A basic melee weapon granting a modest Strength boost that increases with
character level.

## Inventory management

Not yet implemented — players can see which items exist, but cannot pick them
up, drop them, or equip them. This page will gain detailed sections on inventory
management, swapping loadouts, and item effects once that system is built.
