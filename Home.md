# Veil Wiki

Player-facing reference for Veil — what's actually in the game right
now, not design aspirations. This is separate from the repo's `docs/`
folder, which covers contributor-facing material (architecture, testing,
releases) instead.

## Pages

- [Classes](Classes) — playable classes and their base stats
- [Items](Items) — equipment and items, their effects, and how mods add them
- [Player Stats](Player-Stats) — what each attribute does and how derived
  combat stats are calculated
- [Tiles](Tiles) — terrain types, the tile JSON schema, and how mods add
  their own

## Keeping this wiki accurate

This wiki is kept in sync with the code as part of the project's
documentation step (Step 7 of the development workflow): any change to a
class's base stats, a new class, a new attribute, or similar player-facing
data must update the matching page here in the same change, not later.
