GridWave orchestrates generation in five sequential phases, each building on the last.

---

## Generation pipeline

### Phase 1 — Read positions

GridWave reads all positions delivered by a `ListPosition` node. This defines the spatial footprint available for generation.

### Phase 2 — Place POIs (FixedTiles)

Any fixed points of interest are placed on the grid first, provided a matching position exists. These act as hard constraints for the WFC pass that follows.

### Phase 3 — WFC fill with BaseTiles

The remaining grid is filled using Wave Function Collapse applied to `BaseTiles`. The algorithm:

- Collapses cells one at a time, choosing a tile consistent with its neighbours' constraints.
- **Backtracks** when it reaches an impossible state — stepping back to the most recent decision point and trying a different tile.
- **Starts a new attempt** when too many backtracks accumulate. The threshold is configurable, allowing you to trade generation speed for a higher success rate on complex constraint sets.

### Phase 4 — Pattern matching with FancyTiles

After the base grid is settled, GridWave scans for patterns that qualify for replacement by a `FancyTile`. This adds visual variety without affecting structural correctness.

### Phase 5 — Assemble props

Finally, a `PropDistribution` or `Prop` is assembled from the completed grid and handed back to the Worldgen V2 pipeline.

---

## Backtracking and retries

| Mechanism | Behaviour |
|---|---|
| Backtrack | Steps back to the most recent decision point and tries a different tile |
| New attempt | Triggered when the backtrack limit is reached; restarts generation from scratch |

Both thresholds are configurable via plugin settings.

---

*Next: [Tile Types](Tile-Types)*