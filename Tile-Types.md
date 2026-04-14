GridWave uses three categories of tile, each serving a distinct role in the generation pipeline. All tile types are backed by a `TileSet` and configured through a corresponding `TileSetAsset`. Each tile's directional constraints are defined by a `RuleSet` with four string keys: **N**, **E**, **S**, **W**.

---

## TileSet types

There are three concrete `TileSet` implementations, each with a matching `Asset` class for configuration in the node editor.

---

### SingleTileSet

A tile that occupies a single grid cell. Defined by one `RuleSet` (four directional connection strings) and a list of weighted prefab paths to spawn.

**Key fields in `SingleTileSetAsset`:**

| Field | Type | Description |
|---|---|---|
| `RuleSet` | `RuleSetAsset` | Four directional connection keys: N, E, S, W |
| `WeightedPrefabPaths` | array | Weighted list of prefab folder paths to pick from when spawning |
| `Weight` | double | Relative selection weight in WFC (≥ 0) |
| `AutoRot` | boolean | If true, generates all four rotations automatically (deduplicating symmetric results) |

**How rotation works:** when `AutoRot` is enabled, GridWave generates up to four rotated variants of the tile's rule set at build time. Duplicate rotations (e.g. for symmetric tiles) are silently skipped so WFC doesn't over-represent them.

---

### MultiTileSet

A tile that spans **multiple grid cells**. Instead of one `RuleSet`, it takes an array of rule sets laid out in a 2D grid defined by `SizeZ`. Each cell in the multi-tile has its own directional constraints and is treated as an independent sub-tile by WFC.

**Key fields in `MultiTileSetAsset`:**

| Field | Type | Description |
|---|---|---|
| `RuleSets` | array of `RuleSetAsset` | One rule set per cell, filled in row-major order (Z increments first, then X) |
| `SizeZ` | int | Number of cells along the Z axis — used to compute each cell's position in the grid |
| `WeightedPrefabPaths` | array | Weighted prefab paths, assigned to the origin (0,0,0) cell only |
| `Weight` | double | Relative selection weight (≥ 0) |
| `AutoRot` | boolean | If true, rotates all cell positions and rule sets together for all four orientations |

`MultiTileSet` is also the base class for `FixedTileSet`.

---

### FixedTileSet (POI)

A tile pinned to a **specific position** in the grid before WFC runs. It wraps any other `TileSet` (typically a `SingleTileSet` or `MultiTileSet`) and locks it to a given coordinate and rotation. WFC must then respect this placement as an immovable constraint.

**Key fields in `FixedTileSetAsset`:**

| Field | Type | Description |
|---|---|---|
| `TileSet` | `TileSetAsset` | The underlying tile type to pin (any `TileSetAsset` subtype) |
| `Pos` | `Vector3i` | Grid coordinate to place the tile at (defaults to `0,0,0`) |
| `Rot` | `Rotation` | One of `None`, `Ninety`, `OneEighty`, `TwoSeventy` (defaults to `None`) |

Internally, `FixedTileSet` extends `MultiTileSet` — it picks the tile entry matching the specified rotation and offsets all its rule sets by `Pos`.

---

### ImportedTileSet

A reference to another tile set registered elsewhere using `ExportAs`. Useful for reusing a named tile set across multiple nodes without duplicating configuration.

**Key fields in `ImportedTileSetAsset`:**

| Field | Type | Description |
|---|---|---|
| `Name` | string | The `ExportAs` name of the tile set to import |

---

## RuleSets

Every tile's connectivity is defined by a `RuleSet` — four string fields representing the connection type on each face:

| Key | Direction |
|---|---|
| `N` | North |
| `E` | East |
| `S` | South |
| `W` | West |

Two cells are compatible neighbours when the connection key on the shared face matches. The `AdvancedRuleSetAsset` extends this with separate **Provider** and **Receiver** rule sets, allowing asymmetric connections: the provider defines what keys the tile exposes, and the receiver defines which provider keys it is willing to connect to.

---

## Common TileSetAsset fields

All tile set assets inherit these fields from `TileSetAsset`:

| Field | Type | Description |
|---|---|---|
| `Skip` | boolean | If true, this tile set is excluded from the build entirely |
| `ExportAs` | string | Registers this tile set under a name so it can be referenced by an `ImportedTileSet` |

---

## How tile types map to the generation pipeline

| Phase | Tile type used |
|---|---|
| Phase 2 — POI placement | `FixedTileSet` — placed before WFC, positions are locked |
| Phase 3 — WFC fill | `SingleTileSet` / `MultiTileSet` via `BaseTiles` |
| Phase 4 — decoration | `SingleTileSet` / `MultiTileSet` via `FancyTiles` (pattern-matched post-WFC) |

---

*Next: [Node Editor](Node-Editor)*