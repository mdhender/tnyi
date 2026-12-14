---
title: How the game keeps its history
linkTitle: Temporal data
weight: 20
---

T'Nyi's datastore holds [temporal data]({{< relref "/rulebook/reference/glossary#temporal-data" >}}).
It keeps every value the game has had, each tagged with the turn it changed, instead of overwriting the old value.
So the game can tell you what was true at any turn, not only what is true now.

{{< callout type="warning" >}}
The datastore's design is proposed, not settled.
This page explains the idea behind it.
Details may change as the design is decided.
{{< /callout >}}

## Why not keep only the current state

An ordinary table holds the present.
When a value changes, the new value replaces the old one, and the old one is gone.

A turn-based game needs its past.
Running a turn again, for example, needs the game exactly as it stood before that turn.
That can't work if each turn erases the one before.

Copying the whole game after every turn would keep the past, but most of the game doesn't change from one turn to the next.
Each copy would repeat almost everything in the one before it.

## The turn is the unit of time

Nothing in T'Nyi happens between turns, so the datastore measures time in turns.
When a value changes, the datastore records the new value with the turn it takes effect from.
Values that don't change take no new space.

To find a value at a given turn, the game looks for the most recent change at or before that turn.

## An example: the master seed

The [master seed]({{< relref "/rulebook/reference/glossary#master-seed" >}}) is stored this way.
Suppose you start a game with one master seed and change it from turn 5.
The datastore then holds two values: the first, from the start of the game, and the second, from turn 5.

| Turn | Master seed in effect |
| ---- | --------------------- |
| 1 to 4 | The first |
| 5 and later | The second |

Turns 1 to 4 still read the first seed, so running one of them again gives the same result as before.
See [Seeds and repeatable results]({{< relref "seeds" >}}) for why that matters.
