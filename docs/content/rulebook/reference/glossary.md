---
title: Glossary
weight: 10
---

The terms used throughout this site, in alphabetical order.

## Account

A sign-in to the game's web site.
An account controls [polities](#polity).

## Actor

An entity in the game that can receive orders.
A [polity](#polity) controls its actors.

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
An [account](#account) controls it, and it controls [actors](#actor).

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

## Temporal data

Data that keeps every value it has had, each tagged with the turn from which it took effect, so the game can tell what was true at any turn.
See [How the game keeps its history]({{< relref "/gamemaster/explanation/temporal-data" >}}).
