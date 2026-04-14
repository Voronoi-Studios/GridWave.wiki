GridWave uses three distinct tile roles. Each serves a different part of the generation pipeline.

---

## BaseTile

The structural building block. BaseTiles fill the grid via Wave Function Collapse according to their neighbour constraints. Every cell not occupied by a FixedTile will be resolved to a BaseTile during Phase 3.

## FixedTile (POI)

Hard-pinned tiles representing points of interest (e.g. dungeon entrances, treasure rooms, town centres). They are placed **before** WFC runs and act as immovable constraints that WFC must work around.

## FancyTile

Decorative replacements that substitute specific patterns of BaseTiles after WFC completes. FancyTiles add visual richness — such as corner pieces, doorways, or ornamental blocks — without altering the underlying structural logic.

---

## Summary

| Tile type | Phase placed | Purpose |
|---|---|---|
| `BaseTile` | Phase 3 — WFC fill | Structural grid fill via constraint propagation |
| `FixedTile` | Phase 2 — before WFC | Hard-pinned POIs; act as WFC constraints |
| `FancyTile` | Phase 4 — post WFC | Decorative pattern replacements |

---

## Planned tile features

The following are on the roadmap and not yet available:

- **Random rotation for FixedTiles** — orientate POIs randomly at placement time *(part 4)*
- **Random point selection from ListPositionsAsset for FixedTiles** — pick a POI position from a set at random *(part 4)*
- **MultiTile support for baseTileSets** — allow a single logical tile to span multiple grid cells *(wishlist)*

---

*Next: [Node Editor](Node-Editor)*