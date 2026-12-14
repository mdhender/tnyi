---
title: World model JSON
weight: 47
---

The JSON layout of a [world model]({{< relref "world-model" >}}).
It is the primary store for a world model: what a [generator]({{< relref "generators" >}}) writes, and what a game master writes by hand.

- A world model file is one JSON object, in valid UTF-8.
- A field that is not required may be left out.
- A field left out has the meaning the [world model]({{< relref "world-model" >}}) gives an unset value.
- These rules apply to every file, whether a generator wrote it or a game master wrote it by hand.

## Rejection

A reader rejects the entire file, and loads none of it, when:

- the file is not valid UTF-8 or not valid JSON.
- an object has a field this page does not list for it.
- a required field is missing.
- a coordinate appears in more than one hex object.

## Top level

| Field      | Value | Required |
| ---------- | ----- | -------- |
| `metadata` | A [metadata](#metadata) object | Yes |
| `root`     | A [region](#region) object: the root region | Yes |

## Metadata

| Field       | Value | Required |
| ----------- | ----- | -------- |
| `generator` | The generator's ID, a UUID, as a string | Yes |
| `version`   | The generator's version, under semantic versioning, as a string | Yes |
| `seed`      | The generator's seed, as a string in a form the [PRNG]({{< relref "prng#seeds" >}}) allows for JSON | Yes |

- A seed is never a JSON number.

## Region

| Field       | Value | Required |
| ----------- | ----- | -------- |
| `name`      | The region's name, a string | Yes |
| `terrain`   | A terrain, a string | No |
| `biome`     | A biome, a string | No |
| `landCover` | A land cover, a string | No |
| `hexes`     | A list of [hex](#hex) objects: the hexes defined in this region | No |
| `regions`   | A list of region objects: the region's sub-regions | No |

- Region names need not be unique.

## Hex

| Field       | Value | Required |
| ----------- | ----- | -------- |
| `q`         | The q coordinate, an integer | Yes |
| `r`         | The r coordinate, an integer | Yes |
| `terrain`   | A terrain, a string | No |
| `biome`     | A biome, a string | No |
| `landCover` | A land cover, a string | No |
| `edges`     | A list of [edge](#edge) objects | No |
| `exits`     | A list of [exit](#exit) objects | No |
| `locations` | A list of [location](#location) objects: the locations directly in the hex | No |

- The s coordinate is not stored.
  It is −q − r (see [Map]({{< relref "map#grid" >}})).
- A coordinate in more than one hex object is rejected (see [Rejection](#rejection)).

## Edge

| Field       | Value | Required |
| ----------- | ----- | -------- |
| `direction` | A [direction]({{< relref "map#directions" >}}), a string | Yes |
| `tags`      | A list of tags, each a string | Yes |

## Exit

| Field        | Value | Required |
| ------------ | ----- | -------- |
| `direction`  | A [direction]({{< relref "map#directions" >}}), a string | Yes |
| `mode`       | A [mode of travel]({{< relref "movement#modes-of-travel" >}}), a string | Yes |
| `cost`       | The cost of the move, a number, or `null` | No |
| `impassable` | `true` or `false` | No |
| `hidden`     | `true` or `false` | No |

- A `cost` left out or `null` means the engine calculates the cost.
- `impassable` and `hidden` left out mean `false`.

## Location

| Field       | Value | Required |
| ----------- | ----- | -------- |
| `name`      | The location's name, a string | Yes |
| `locations` | A list of location objects: the location's sub-locations | No |

## Example

The [island]({{< relref "world-model#example-an-island" >}}) from the world model page:

```json
{
  "metadata": {
    "generator": "00000000-0000-0000-0000-000000000000",
    "version": "0.1.0",
    "seed": "0x00000000000004d2"
  },
  "root": {
    "name": "The World",
    "terrain": "coastal shallows",
    "biome": "temperate coastal",
    "landCover": "ocean water",
    "hexes": [
      { "q": 1, "r": -1 },
      { "q": 1, "r": 0 },
      { "q": 0, "r": 1 },
      { "q": -1, "r": 1 },
      { "q": -1, "r": 0 },
      { "q": 0, "r": -1 }
    ],
    "regions": [
      {
        "name": "Olly",
        "terrain": "plains",
        "biome": "temperate grassland",
        "landCover": "grassland",
        "hexes": [
          {
            "q": 0,
            "r": 0,
            "locations": [
              { "name": "The City", "locations": [{ "name": "The Inn" }] }
            ]
          }
        ]
      }
    ]
  }
}
```
