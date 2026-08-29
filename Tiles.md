# Tiles

Tiles are the terrain that makes up the game world — grass, water, walls,
doors, and so on. Since Veil is moddable, tiles aren't hardcoded: they're
JSON files that any mod (including the base game's own `core` mod) can
add or replace.

## The tile JSON schema

A tile is one JSON file with four fields:

```json
{
  "id": "core:grass",
  "symbol": "⡐",
  "color": { "r": 179, "g": 224, "b": 160 },
  "walkable": true
}
```

- **id** — a namespaced identifier, `<mod-id>:<name>`. `core:` is the base
  game's own tiles; a third-party mod uses its own mod id instead
  (`goblin-pack:swamp_water`, for example).
- **symbol** — the single character drawn for this tile.
- **color** — the RGB color the symbol is drawn in.
- **walkable** — whether a player can move onto this tile.

A mod can replace another mod's tile by giving it the *same* id plus an
`"overrides"` field naming that id — otherwise two mods claiming the same
id is treated as a mistake and the game refuses to start rather than
silently picking one.

## Core tiles

These ship with the base game (`core` mod):

| Tile | ID | Symbol | Walkable |
|------|-----|:---:|:---:|
| Grass | `core:grass` | ⡐ | Yes |
| Dirt | `core:dirt` | ⠍ | Yes |
| Water | `core:water` | ⠭ | No |
| Stone | `core:stone` | ⠿ | No |
| Door | `core:door` | ⠶ | Yes |
| Wood | `core:wood` | ⠿ | Yes |
| Sand | `core:sand` | ⠋ | Yes |
| Mud | `core:mud` | ⠊ | Yes |
| Snow | `core:snow` | ⠞ | Yes |
| Ice | `core:ice` | ⠨ | No |
| Path | `core:path` | · | Yes |
| Empty | `core:empty` | (space) | No |
| Wall | `core:wall` | ▓ | No |
| Bridge | `core:bridge` | = | Yes |
| Tree | `core:tree` | 㣺 | No |
| Rock | `core:rock` | ⠶ | No |
| Bush | `core:bush` | b | No |
| Chest | `core:chest` | C | No |
| Portal | `core:portal` | O | No |
| Lava | `core:lava` | ^ | No |
| Placeholder | `core:placeholder` | ▓ | No |

## Where these live

`core`'s tiles are JSON files under `mods/core/tiles/` in the game's
install folder — one file per tile. A third-party mod adds its own tiles
the same way, under its own `mods/<mod-id>/tiles/` folder.
