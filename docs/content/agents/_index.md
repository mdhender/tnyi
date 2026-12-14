---
title: Agent reference
linkTitle: Agents
weight: 50
---

Terse reference for coding agents implementing T'Nyi: data, invariants, formulas, resolution order, edge cases.
This reference is the authoritative statement of the rules.
The rulebook explains them for players and links back here.

The [PRNG]({{< relref "prng" >}}) page sets the rules for random numbers: determinism, seeds, and the paths that draws come from.
The [Datastore]({{< relref "datastore" >}}) page sets the rules for how the game's state is kept across turns: dated rows, the as-of read, and writing, discarding and releasing a turn.

The [Map]({{< relref "map" >}}) page sets the grid, coordinates, directions, hexes, and locations.
The [Movement]({{< relref "movement" >}}) page sets the modes of travel and the cost of moving between hexes.
The [Generators]({{< relref "generators" >}}) page sets what generators produce and how their output reaches the game.
The [World model]({{< relref "world-model" >}}) page sets the structure of every generator's output: metadata, regions, hexes, edges, exits, and locations.
The [World model JSON]({{< relref "world-model-json" >}}) page sets the layout of the JSON file that stores it.
The [Polities]({{< relref "polities" >}}) page sets who controls a polity and what happens when an account loses one.

{{< callout type="warning" >}}
This reference is still being written.
{{< /callout >}}
