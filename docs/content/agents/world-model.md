---
title: World model
weight: 45
---

Rules for the [world model]({{< relref "/rulebook/reference/glossary#world-model" >}}): the output of every [generator]({{< relref "generators" >}}).

{{< callout type="warning" >}}
The world model is not yet fully defined.
{{< /callout >}}

## Structure

| Level    | Holds |
| -------- | ----- |
| Metadata | The generator's ID, its version, and its seed |
| Regions  | One root region, which may contain sub-regions to any depth |
| Hexes    | Coordinates, attributes, edges, exits, and locations |

## Metadata

| Field   | Value |
| ------- | ----- |
| ID      | A UUID that identifies the generator |
| Version | The generator's version, under semantic versioning (see [PRNG]({{< relref "prng#generators" >}})) |
| Seed    | The seed the generator used (see [PRNG]({{< relref "prng#seeds" >}})) |

## Regions

- The world model has exactly one root region.
- A region may contain sub-regions.
  Regions form a tree of any depth.
- Every hex is defined in a region of the tree.
- A region is the set of hexes defined in it and in all of its descendants.
- A hex in a region is also in every ancestor of that region.
- A region may set values for hex attributes.
- A hex defined in two regions, neither of which is an ancestor of the other, is an error.

## Attribute values

- A hex that does not set an attribute inherits it.
- The value is the first one found searching from the region the hex is defined in, up through its ancestors, to the root.
- After inheritance, every hex has a terrain, a biome, and a land cover.
  A hex without one is an error.

Example:

| Region | Parent | Terrain   | Biome  | Land cover |
| ------ | ------ | --------- | ------ | ---------- |
| R      | (root) | Mountains | Tundra | Bare rock  |
| S      | R      | Valleys   |        |            |
| T      | S      |           |        | Grassland  |

| Hex      | Defined in | Hex sets        | Terrain | Biome  | Land cover |
| -------- | ---------- | --------------- | ------- | ------ | ---------- |
| `(1,0)`  | R          | Terrain: hills  | Hills   | Tundra | Bare rock  |
| `(2,0)`  | S          | (nothing)       | Valleys | Tundra | Bare rock  |
| `(3,0)`  | T          | (nothing)       | Valleys | Tundra | Grassland  |
| `(4,0)`  | (none)     |                 | A hole  |        |            |

{{< callout type="warning" >}}
Open question: when a hex is defined in a region and again in one of its descendants, how do the two definitions combine?
One reading: search the descendant's definition, then its region, then each ancestor's definition of the hex and the ancestor itself, up to the root.
{{< /callout >}}

## Hexes

- A hex is identified by its coordinates, `(q,r)`.
- A hex has the attributes terrain, biome, and land cover (see [Map]({{< relref "map#hexes" >}})).
- A hex may have edges and exits.
- A hex may contain [locations]({{< relref "map#locations" >}}).
  Cities, settlements, and other locations are given this way.

## Holes

- A hole is a coordinate with no defined hex.
- A hole is not part of any region, and does not inherit attributes.
- The engine prevents movement into a hole.

## Edges

- An edge is the border between two hexes.
- Edges are optional.
- An edge describes a feature on that border, such as a river.
- Edges are for software that renders a map of the world.
  The engine does not use them directly.

{{< callout type="warning" >}}
Open questions:
How is an edge identified: by a hex and a direction?
What features can an edge have?
{{< /callout >}}

## Exits

- An exit sets the cost to move from a hex to its neighbour.
- Exits are optional.
- Without an exit, the engine calculates the cost under its own movement rules.
- An exit overrides the engine's cost for its direction and mode of travel.

| Field          | Value |
| -------------- | ----- |
| Direction      | One of the six [directions]({{< relref "map#directions" >}}) |
| Mode of travel | How the move is made, such as flight |
| Cost           | The cost of the move |

Example: `direction: NE, mode: flight, cost: 15`.

{{< callout type="warning" >}}
Open questions:
What are the modes of travel, and what unit is cost in?
Can an exit make a move impossible?
Is an exit toward a hole an error?
The engine's movement rules are not yet defined.
{{< /callout >}}

## Locations

- A location has a name.

{{< callout type="warning" >}}
Open question: what other properties does a location have?
{{< /callout >}}
