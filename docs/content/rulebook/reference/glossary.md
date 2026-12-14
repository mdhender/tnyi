---
title: Glossary
weight: 10
---

The terms used throughout this site, in alphabetical order.

## Account

A sign-in to the game's web site.
An account controls at most one [polity](#polity).
See [Polities]({{< relref "/agents/polities" >}}) in the agent reference.

## Actor

An entity in the game that can receive orders.
A [polity](#polity) controls its actors.

## Biome

A [hex](#hex)'s ecosystem and climate, such as temperate forest, savanna, tundra, or desert.
See [Map]({{< relref "/agents/map#hexes" >}}) in the agent reference.

## City

A kind of [location](#location) that entities can enter, leave, attack, defend, or control.
A city can contain other things in the game, such as an inn or [actors](#actor).
See [Map]({{< relref "/agents/map#locations" >}}) in the agent reference.

## Container

A thing in the game that can hold other things.
Every [location](#location) is a container.
See [Map]({{< relref "/agents/map#locations" >}}) in the agent reference.

## Edge

One [hex](#hex)'s side of the border with a neighbouring hex, with tags that name its features, such as `river`.
Edges are for drawing maps.
The engine does not use them directly.
See [World model]({{< relref "/agents/world-model#edges" >}}) in the agent reference.

## Exit

The cost to move from a [hex](#hex) to its neighbour in one direction, by one [mode of travel](#mode-of-travel).
An exit overrides the cost the engine would otherwise calculate, and can make the move impassable or hide it.
See [World model]({{< relref "/agents/world-model#exits" >}}) in the agent reference.

## Gate

A link from a [hex](#hex) to a hex that is not its neighbour, or directly to a [location](#location).
A gate is not an [exit](#exit).
See [World model]({{< relref "/agents/world-model#gates" >}}) in the agent reference.

## Hex

One cell of the map's hexagonal grid.
See [Map]({{< relref "/agents/map" >}}) in the agent reference.

## Hole

A coordinate in the map with no [hex](#hex) defined.
Nothing can move into a hole.
See [World model]({{< relref "/agents/world-model#holes" >}}) in the agent reference.

## Land cover

What is actually in a [hex](#hex), such as forest, grassland, farmland, bare rock, or settlements.
See [Map]({{< relref "/agents/map#hexes" >}}) in the agent reference.

## Location

A place in a [hex](#hex), such as a [city](#city) or a [settlement](#settlement).
Every location is a [container](#container).
A location may contain sub-locations.
See [Map]({{< relref "/agents/map#locations" >}}) in the agent reference.

## Master seed

The [seed](#seed) the game uses to resolve turns.
The game master sets it, can change it from one turn to the next, and players never see it.
It need not match the seeds used to build the world.
See [PRNG]({{< relref "/agents/prng#seeds" >}}) in the agent reference.

## Mode of travel

How a move between [hexes](#hex) is made: walk, ride, wagon, sail, or flight.
See [Movement]({{< relref "/agents/movement#modes-of-travel" >}}) in the agent reference.

## Open turn

The turn being run.
Its results are working data that players have not seen, and running the turn again replaces them.
A game has at most one open turn.
See [Datastore]({{< relref "/agents/datastore#turns" >}}) in the agent reference.

## Polity

A nation, empire, or other state in the game's world.
An [account](#account), a game master, or a [steward](#steward) controls it, and it controls [actors](#actor).
See [Polities]({{< relref "/agents/polities" >}}) in the agent reference.

## PRNG

Pseudo-random number generator.
It produces numbers that look random but are fixed by its [seed](#seed), so under one version of the game, the same seed and the same orders always give the same turn.
See [PRNG]({{< relref "/agents/prng" >}}) in the agent reference.

## Region

A named group of [hexes](#hex) that share attribute values, such as a terrain.
A region may contain sub-regions, which override its values.
Every [world model](#world-model) has one root region.
See [World model]({{< relref "/agents/world-model#regions" >}}) in the agent reference.

## Released turn

A turn whose results the game master has released to the players.
A released turn's results never change.
See [Datastore]({{< relref "/agents/datastore#turns" >}}) in the agent reference.

## Seed

The number a [PRNG](#prng) starts from.
See [PRNG]({{< relref "/agents/prng#seeds" >}}) in the agent reference.

## Settlement

A kind of [location](#location).
See [Map]({{< relref "/agents/map#locations" >}}) in the agent reference.

## Steward

A [polity](#polity)'s controller that is run by the game's code rather than by a person.
See [Polities]({{< relref "/agents/polities" >}}) in the agent reference.

## Temporal data

Data that keeps every value it has had, each tagged with the turn from which it took effect, so the game can tell what was true at any turn.
See [How the game keeps its history]({{< relref "/gamemaster/explanation/temporal-data" >}}).

## Terrain

The shape of a [hex](#hex)'s land, such as plains, hills, mountains, valleys, or plateaus.
See [Map]({{< relref "/agents/map#hexes" >}}) in the agent reference.

## World model

The output of every generator: metadata, [regions](#region), and [hexes](#hex).
See [World model]({{< relref "/agents/world-model" >}}) in the agent reference.
