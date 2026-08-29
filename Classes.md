# Classes

Every player has a class assigned from the moment they're created — there's
no character-creation screen yet, so this happens automatically (see
[Player Stats](Player-Stats) for what these numbers mean). Picking/being
assigned a class immediately applies its base stats.

Source of truth: `mods/core/classes/warrior.json` / `mage.json`, loaded via
the mod system. Each class defines base stat values and may include optional
per-level growth curves expressed as formulas (see the `mods/core/stats.json`
registry for the complete list of stats a class can customize). **If you change
either class's numbers, update this page in the same change.**

## Warrior *(default starting class)*

| Attribute | Value |
|---|---|
| Strength | 15 |
| Dexterity | 10 |
| Constitution | 14 |
| Intelligence | 6 |
| Wisdom | 6 |
| Luck | 8 |
| Max HP | 120 |
| Max Mana | 20 |

Derived: **Attack Power 35**, **Defense 17**.

A durable melee build — highest HP of the two classes, modest mana pool.

## Mage

| Attribute | Value |
|---|---|
| Strength | 6 |
| Dexterity | 9 |
| Constitution | 8 |
| Intelligence | 16 |
| Wisdom | 14 |
| Luck | 7 |
| Max HP | 70 |
| Max Mana | 100 |

Derived: **Attack Power 16**, **Defense 11**.

A fragile, mana-heavy build — less than half the Warrior's Attack Power and
Defense, five times the mana pool.

## Class selection

Not yet implemented — every new player currently starts as a Warrior
(`PlayerInfo`'s constructor). This page will gain a "how to pick a class"
section once that exists.
