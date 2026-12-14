---
title: Movement
weight: 35
---

Rules for moving between hexes.

{{< callout type="warning" >}}
The movement rules are not yet fully defined.
{{< /callout >}}

## Modes of travel

| Mode   |
| ------ |
| walk   |
| ride   |
| wagon  |
| sail   |
| flight |

## Cost

- The engine sets a cost for every combination of terrain, biome, land cover, and mode of travel.
- Every cost is currently 1.
- An [exit]({{< relref "world-model#exits" >}}) in the world model can override this cost.
- Movement into a [hole]({{< relref "world-model#holes" >}}) is not possible.

{{< callout type="warning" >}}
Open questions:
What unit is cost in: movement units?
What are the full lists of terrains, biomes, and land covers, and the cost of each combination?
{{< /callout >}}

## Using an exit

- An entity can use an [exit]({{< relref "world-model#exits" >}}) only if it meets every criterion, including:
  - the exit is not hidden from it.
  - it has enough movement units for the cost.
- The engine enforces these criteria.
  The move order rules will list them in full.
- When the engine refuses a move, the player gets feedback.

{{< callout type="warning" >}}
Open questions:
What feedback does the player get when a move is refused?
What are movement units?
{{< /callout >}}
