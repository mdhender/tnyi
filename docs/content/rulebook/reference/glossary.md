---
title: Glossary
weight: 10
---

The terms used throughout this site, in alphabetical order.

## Master seed

The [seed](#seed) the game uses to resolve turns.
The game master sets it, can change it from one turn to the next, and players never see it.
It need not match the seeds used to build the galaxy.
See [PRNG]({{< relref "/agents/prng#seeds" >}}) in the agent reference.

## PRNG

Pseudo-random number generator.
It produces numbers that look random but are fixed by its [seed](#seed), so under one version of the game, the same seed and the same orders always give the same turn.
See [PRNG]({{< relref "/agents/prng" >}}) in the agent reference.

## Seed

The number a [PRNG](#prng) starts from.
See [PRNG]({{< relref "/agents/prng#seeds" >}}) in the agent reference.

## Temporal data

Data that keeps every value it has had, each tagged with the turn from which it took effect, so the game can tell what was true at any turn.
See [How the game keeps its history]({{< relref "/gamemaster/explanation/temporal-data" >}}).
