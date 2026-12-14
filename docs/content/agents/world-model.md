---
title: World model
weight: 45
---

Rules for the [world model]({{< relref "/rulebook/reference/glossary#world-model" >}}): the output of every [generator]({{< relref "generators" >}}).
Its primary store is a JSON file (see [World model JSON]({{< relref "world-model-json" >}})).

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
- A region has a name.
  Region names need not be unique.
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
- A hex has the attribute controlled-by (see [Control](#control)).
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
- A link to a hex that is not a neighbour, or directly to a location, is a [gate](#gates), not an exit.
- Exits are optional.
- Without an exit, the engine calculates the cost under its own [movement]({{< relref "movement" >}}) rules.
- An exit overrides the engine's cost for its direction and mode of travel.
- An exit gives only the values its author wants to override.
  A field it leaves out keeps the engine's value.
- An exit with `impassable` true makes the move impossible by its mode of travel, and needs no cost.
  A very high cost also makes the move impossible in practice.
- A cost that is not given (null) means the engine calculates the cost.
  A cost of 0 is a cost.
- An exit with `hidden` true is one that actors cannot see exists.
- An exit toward a hole is valid.
  The engine's movement rules still prevent the move.

| Field          | Value | Required |
| -------------- | ----- | -------- |
| Direction      | One of the six [directions]({{< relref "map#directions" >}}) | Yes |
| Mode of travel | One of the [modes of travel]({{< relref "movement#modes-of-travel" >}}) | Yes |
| Cost           | The cost of the move, or null | No |
| Impassable     | True or false | No |
| Hidden         | True or false | No |

Examples: `direction: NE, mode: flight, cost: 15`, and `direction: W, mode: wagon, impassable: true`.

- An entity can use an exit only if it meets the move order rules (see [Movement]({{< relref "movement#using-an-exit" >}})).

{{< callout type="warning" >}}
`hidden` is true or false for now.
It is expected to become a list of requirements, such as an artifact or a skill, where meeting any one entry lets an actor see the exit.
Its form is not yet decided.
{{< /callout >}}

Example: a safe passage through reefs.
Hex W is water, and its NE neighbour, hex L, is land.
W gives these exits for NE:

| Direction | Mode of travel | Impassable | Hidden |
| --------- | -------------- | ---------- | ------ |
| NE | sail   |      | true |
| NE | walk   | true |   |
| NE | ride   | true |   |
| NE | wagon  | true |   |
| NE | flight | true |   |

While `hidden` is true or false, no actor can see the sail exit, so no actor can move NE from W by any mode.
Once `hidden` becomes a list of requirements, an actor that meets one (for example, a sailing skill) will see the exit and can sail NE at the engine's cost.

## Gates

- A gate leads from a hex to a hex that is not its neighbour, or directly to a location.
- A gate is not an exit.

{{< callout type="warning" >}}
Open question: what are a gate's fields, and how does moving through one work?
{{< /callout >}}

## Locations

- A location has a name.
- A location has the attribute controlled-by (see [Control](#control)).
- A location may contain sub-locations.

{{< callout type="warning" >}}
Open question: what other properties does a location have?
{{< /callout >}}

## Control

- Hexes and locations have the attribute controlled-by.
- Its value is a polity or `uncontrolled`.
  A polity's own controller (an account, a game master, or a steward) is set on the polity, not here.
- A hex inherits controlled-by from its region, like terrain.
- A hex with no controlled-by after inheritance is `uncontrolled`.
  The root region need not set it.
- A hex or region may set `uncontrolled` to override a polity inherited from a region above it.
- A location inherits controlled-by from its parent location.
  A location not inside another location inherits it from its hex.
- A world generator never sets controlled-by.
  It has no knowledge of players or polities.
  In its output, every hex and location is `uncontrolled`.

{{< callout type="warning" >}}
Open question: does controlled-by belong in the world model, or is it set only after the world model is loaded, for example from the starting positions generator?
The example below sets it, which no world generator can do.
{{< /callout >}}

Example:

| Item                         | Sets controlled-by | Controlled-by |
| ---------------------------- | ------------------ | ------------- |
| Region R                     | Polity A           | Polity A |
| Hex `(1,0)` in R             | (nothing)          | Polity A |
| Hex `(2,0)` in R             | `uncontrolled`     | `uncontrolled` |
| City C in `(2,0)`            | (nothing)          | `uncontrolled` |
| Inn I in C                   | Polity B           | Polity B |

## Example: an island

A world of seven hexes: one hex of land, defined in sub-region Olly, ringed by the six hexes of coastal waters around it, defined in the root region.
The hex of land holds a city, The City, and an inn, The Inn, inside it.
The names and values are examples, not values for every game.

| Region    | Parent    | Terrain         | Biome               | Land cover  | Controlled-by |
| --------- | --------- | --------------- | ------------------- | ----------- | ------------- |
| The World | (root)    | Coastal shallows | Temperate coastal  | Ocean water |               |
| Olly      | The World | Plains          | Temperate grassland | Grassland   |               |

| Hex       | Defined in | Terrain          | Biome               | Land cover  | Controlled-by  |
| --------- | ---------- | ---------------- | ------------------- | ----------- | -------------- |
| `(0,0)`   | Olly       | Plains           | Temperate grassland | Grassland   | `uncontrolled` |
| `(1,-1)`  | The World  | Coastal shallows | Temperate coastal   | Ocean water | `uncontrolled` |
| `(1,0)`   | The World  | Coastal shallows | Temperate coastal   | Ocean water | `uncontrolled` |
| `(0,1)`   | The World  | Coastal shallows | Temperate coastal   | Ocean water | `uncontrolled` |
| `(-1,1)`  | The World  | Coastal shallows | Temperate coastal   | Ocean water | `uncontrolled` |
| `(-1,0)`  | The World  | Coastal shallows | Temperate coastal   | Ocean water | `uncontrolled` |
| `(0,-1)`  | The World  | Coastal shallows | Temperate coastal   | Ocean water | `uncontrolled` |

| Location | In hex  | Parent | Controlled-by  |
| -------- | ------- | ------ | -------------- |
| The City | `(0,0)` | (none) | `uncontrolled` |
| The Inn  | `(0,0)` | The City | `uncontrolled` |

- No region, hex, or location sets controlled-by, so all are `uncontrolled`.
- The Inn inherits controlled-by from The City, which inherits it from `(0,0)`.
- Every other coordinate is a hole.
