---
title: Map
weight: 30
---

Rules for the map: its grid, coordinates, directions, hexes, and locations.

## Grid

- The map is a hex grid of pointy-top hexes in horizontal rows: the `OddR` layout of `github.com/maloquacious/hexg`.
- A hex's position is its cube coordinates (q, r, s), with q + r + s = 0.
- The origin, (0, 0, 0), is the centre of the map.
- The first [city](#locations) on the map is at the origin.
- The map's size may change.
  The origin does not.

## Hexes

A hex's attributes include:

| Attribute  | Describes                        | Examples |
| ---------- | -------------------------------- | -------- |
| Terrain    | The shape of the land            | Plains, hills, mountains, valleys, plateaus |
| Biome      | The ecosystem and climate        | Temperate forest, savanna, tundra, desert |
| Land cover | What is actually there           | Forest, grassland, farmland, bare rock, settlements |

- A hex's land cover may change during the game.
  For example, farmland may become settlements.

{{< callout type="warning" >}}
Open questions:
Does a hex have exactly one terrain, one biome, and one land cover?
What other attributes does a hex have?
The full lists of terrains, biomes, and land covers wait on the rules for movement.
{{< /callout >}}

## Locations

- A location is a place in a hex.
- A location has a name.
- A location may contain sub-locations.
  For example, an inn in a city is a sub-location of the city.
- Every location is a container.
- Cities and settlements are kinds of location.
- Entities can enter, leave, attack, defend, and control a city.
- A city can contain other things in the game, such as an inn or actors.

{{< callout type="warning" >}}
Open question: how are locations and containers modelled?
{{< /callout >}}

## Control

- Hexes and locations have the attribute controlled-by.
- Its value is a polity or `uncontrolled`.
  A polity's own controller (an account, a game master, or a steward) is set on the polity, not here.
- A hex whose controlled-by is not set is `uncontrolled`.
- A location inherits controlled-by from its parent location.
  A location not inside another location inherits it from its hex.
- A location may set its own controlled-by.
- The [world model]({{< relref "world-model" >}}) does not hold controlled-by.

Example:

| Item              | Sets controlled-by | Controlled-by |
| ----------------- | ------------------ | ------------- |
| Hex `(2,0)`       | (nothing)          | `uncontrolled` |
| City C in `(2,0)` | (nothing)          | `uncontrolled` |
| Inn I in C        | Polity B           | Polity B |

{{< callout type="warning" >}}
Open question: what sets controlled-by on hexes and locations once a world model is loaded?
When controlled-by was in the world model, a hex inherited it from its region.
Do regions still exist after loading, and does a hex still inherit controlled-by from one?
{{< /callout >}}

## Coordinates

- A hex is displayed as `(q,r)`.
  The s coordinate is not displayed.
- Example: the hex east of the origin is `(1,0)`, and the hex north-east of it is `(1,-1)`.

## Directions

The six directions, clockwise from NE:

| Direction | Vector (q, r, s) | `hexg` direction index |
| --------- | ---------------- | ---------------------- |
| NE        | (+1, −1, 0)      | 1 |
| E         | (+1, 0, −1)      | 0 |
| SE        | (0, +1, −1)      | 5 |
| SW        | (−1, +1, 0)      | 4 |
| W         | (−1, 0, +1)      | 3 |
| NW        | (0, −1, +1)      | 2 |

- The abbreviations in the table are the normal form.
- Input accepts the forms below, ignoring case, and normalizes each to its abbreviation.

| Direction | Accepted forms |
| --------- | -------------- |
| NE        | `ne`, `northeast`, `north-east` |
| E         | `e`, `east` |
| SE        | `se`, `southeast`, `south-east` |
| SW        | `sw`, `southwest`, `south-west` |
| W         | `w`, `west` |
| NW        | `nw`, `northwest`, `north-west` |

- `N`, `S`, `north`, and `south` are not directions.
  `hexg.ParseBearing` accepts `N` and `S`, so input is checked against the table above, not against `ParseBearing` alone.
