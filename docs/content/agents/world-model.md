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
- Every hex is defined in exactly one region of the tree.
  A hex defined in more than one region is an error.
- A region is the set of hexes defined in it and in all of its descendants.
- A hex in a region is also in every ancestor of that region.
- A region may set values for hex attributes.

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

## Hexes

- A hex is identified by its coordinates, `(q,r)`.
- A hex has the attributes terrain, biome, and land cover (see [Map]({{< relref "map#hexes" >}})).
- A hex has the attribute controlled-by: the actor that controls it.
- A hex may have edges and exits.
- A hex may contain [locations]({{< relref "map#locations" >}}).
  Cities, settlements, and other locations are given this way.

## Holes

- A hole is a coordinate with no defined hex.
- A hole is not part of any region, and does not inherit attributes.
- Movement into a hole is not possible (see [Movement]({{< relref "movement#cost" >}})).

## Edges

- An edge is a hex's side of the border with a neighbouring hex.
- Edges are optional.
- A hex gives an edge as a direction and a list of tags.
- A tag is short text that names a feature of the hex on that side, such as `canyons`, `river`, or `cliffs`.
- Edges are directional.
  The hexes on either side of a border each give their own edge, and their tags are not combined.
  For example, `(0,0)` may tag its E edge `river` while `(1,0)` tags its W edge `cliffs`.
- Edges are for software that renders a map of the world.
  The engine does not use them directly.

| Field     | Value |
| --------- | ----- |
| Direction | One of the six [directions]({{< relref "map#directions" >}}) |
| Tags      | A list of short text tags |

{{< callout type="warning" >}}
Open question: what is the full list of tags?
{{< /callout >}}

## Exits

- An exit sets the cost to move from a hex to its neighbour.
- Exits are optional.
- Without an exit, the engine calculates the cost under its own [movement]({{< relref "movement" >}}) rules.
- An exit overrides the engine's cost for its direction and mode of travel.

| Field          | Value |
| -------------- | ----- |
| Direction      | One of the six [directions]({{< relref "map#directions" >}}) |
| Mode of travel | One of the [modes of travel]({{< relref "movement#modes-of-travel" >}}) |
| Cost           | The cost of the move |

Example: `direction: NE, mode: flight, cost: 15`.

{{< callout type="warning" >}}
Open questions:
Can an exit make a move impossible?
Is an exit toward a hole an error?
{{< /callout >}}

## Locations

- A location has a name.
- A location has the attribute controlled-by: the actor that controls it.
- A location may contain sub-locations.

{{< callout type="warning" >}}
Open question: what other properties does a location have?
{{< /callout >}}

## Control

{{< callout type="warning" >}}
Open questions about controlled-by, for hexes and locations:
Is the controller an actor or a polity?
Can it be empty, for a hex or location that no one controls?
Does a hex inherit it from its region, like terrain?
{{< /callout >}}
