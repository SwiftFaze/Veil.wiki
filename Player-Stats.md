# Player Stats

Defined in `Stats.java`: six base attributes plus current/max HP and
current/max Mana. Each class's base values live in JSON under
`src/main/resources/classes/` and are applied via `PlayerClass.applyBaseStats()`
— see [Classes](Classes) for the actual numbers per class.

Source of truth: `Stats.java`. **If a formula here changes (e.g.
`getAttackPower()`/`getDefense()`), update this page in the same change.**

## Base attributes

| Attribute | Currently affects |
|---|---|
| Strength | Attack Power |
| Dexterity | Attack Power, Defense |
| Constitution | Defense |
| Intelligence | *(not yet wired into any formula)* |
| Wisdom | *(not yet wired into any formula)* |
| Luck | *(not yet wired into any formula)* |

Intelligence, Wisdom, and Luck are tracked per class already (see
[Classes](Classes)) but don't feed into anything yet — expect this table to
change as spellcasting/loot/etc. get implemented.

## Derived combat stats

Computed on demand, not stored (`Stats.getAttackPower()` /
`Stats.getDefense()`):

- **Attack Power** = Strength × 2 + Dexterity ÷ 2 (integer division, rounds down)
- **Defense** = Constitution + Dexterity ÷ 3 (integer division, rounds down)

## HP and Mana

Max HP and Max Mana are set directly by each class in `applyBaseStats()` —
they are *not* derived from Constitution/Intelligence/etc. Current HP and
Current Mana start equal to their max values. Nothing in the game
currently spends or restores either (no combat or ability system yet).

## Leveling

`Level.java`: every player starts at level 0 with 0 XP.
`getMaxXp()` = (current level + 20) × 5 — 100 XP to clear level 0, 105 for
level 1, and so on. Nothing currently grants XP or triggers a level-up.
