---
title: Seeds and repeatable results
linkTitle: Seeds
weight: 10
---

Every random result in T'Nyi, from where a star lands to how a battle goes, comes from a [PRNG]({{< relref "/rulebook/reference/glossary#prng" >}}) started from a seed.
The same seed and the same inputs always give the same result.
The rules are in the agent reference's [PRNG]({{< relref "/agents/prng" >}}) page.

## Why results repeat

A PRNG produces numbers that look random but follow from its seed.
Start it from the same seed and it produces the same numbers again.

That makes the game checkable.
If a player questions a turn, you can run it again from the same state, orders, and master seed and get exactly the same report.
If a generator builds a galaxy you like, the same version of that generator and its seed let you build that galaxy again.

The guarantee holds within one version of the engine or generator.
A new version may give a different result for the same seed and inputs, and its version number tells you when it does.

## One seed for building, another for playing

The generators and the engine take separate seeds.
You might build the galaxy and starting positions with one seed, then play the game from a different [master seed]({{< relref "/rulebook/reference/glossary#master-seed" >}}).
The choice is yours: whoever runs a generator or a game sets its seed.

The master seed is stored with the game, and you can change it during the game.
A change takes effect from a given turn.
Earlier turns keep the seed they were played with, so running one of them again still gives the same result.

Each generator takes its own seed, and some can borrow the seed another generator used.
Whatever seed a generator uses, it records a copy, with its own version number, in the metadata of what it produces.
That record stays with the output, so you can see later which seed and version built it, and replace one generator's output with another's.

## Where random draws come from

Random draws come from paths.
Each path is a stream of numbers derived from the seed, and drawing from one path never changes another.
Where a rule splits its draws into separate paths, as combat may, the rule says so.

## Keep seeds secret

Players must never see a seed.
A player who knew the master seed could work out the result of a turn before submitting orders.

## Writing seeds down

A seed is a single 64-bit number, usually written in hexadecimal with a `0x` prefix, such as `0x3c6ef372fe94f82b`.
It can't be zero.
Keep it in that form, as text.
Some tools convert long numbers to a less precise format and silently change them.
