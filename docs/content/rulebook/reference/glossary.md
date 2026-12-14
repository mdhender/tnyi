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

## Hex

One cell of the map's hexagonal grid.
See [Map]({{< relref "/agents/map" >}}) in the agent reference.

## Land cover

What is actually in a [hex](#hex), such as forest, grassland, farmland, bare rock, or settlements.
See [Map]({{< relref "/agents/map#hexes" >}}) in the agent reference.

## Location

A place in a [hex](#hex), such as a [city](#city) or a [settlement](#settlement).
Every location is a [container](#container).
See [Map]({{< relref "/agents/map#locations" >}}) in the agent reference.

## Master seed

The [seed](#seed) the game uses to resolve turns.
The game master sets it, can change it from one turn to the next, and players never see it.
It need not match the seeds used to build the world.
See [PRNG]({{< relref "/agents/prng#seeds" >}}) in the agent reference.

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
