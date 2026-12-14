---
title: How the game keeps its history
linkTitle: Temporal data
weight: 20
---

T'Nyi's datastore holds [temporal data]({{< relref "/rulebook/reference/glossary#temporal-data" >}}).
It keeps every value the game has had, each tagged with the turn it changed, instead of overwriting the old value.
So the game can tell you what was true at any turn, not only what is true now.
The rules are in the agent reference's [Datastore]({{< relref "/agents/datastore" >}}) page.

{{< callout type="warning" >}}
The datastore's design is proposed, not settled.
This page explains the idea behind it.
Details may change as the design is decided.
{{< /callout >}}

## Why not keep only the current state

An ordinary table holds the present.
When a value changes, the new value replaces the old one, and the old one is gone.

A turn-based game needs its past.
A player reads an earlier turn's report after later turns are out.
Running a turn again needs the game exactly as it stood before that turn.
Neither can work if each turn erases the one before.

There are two ways to keep the past.
The first is to copy the whole game after every turn.
That keeps everything, but most of the game doesn't change from one turn to the next, so each copy repeats almost everything in the one before it.
The second is to record only the changes, each tagged with the time it applies, and to rebuild the state at any time from them.
The space this takes grows with how much changes, not with how many turns there are.
T'Nyi does the second.

The idea is old and well understood.
Databases call it temporal data, data warehouses call it a slowly changing dimension, and payroll systems have kept effective-dated records for decades.

## The turn is the unit of time

Nothing in T'Nyi happens between turns, so the datastore measures time in turns.
When a value changes, the datastore records the new value with the turn it takes effect from.
Values that don't change take no new space.
A value set during setup and never changed is stored once, for the whole game.

To find a value at a given turn, the game looks for the most recent change at or before that turn.

The datastore records when a value was true in the game, not when it was saved.
For a finished turn the two never disagree, because a finished turn is never written again (see below).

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

## Open and released turns

At any time, the game has at most one [open turn]({{< relref "/rulebook/reference/glossary#open-turn" >}}).
Running it writes its results into the datastore, but those results are working data that no player has seen.
You can look at the game as of the open turn to check a run before anyone else does.

When you [release]({{< relref "/rulebook/reference/glossary#released-turn" >}}) the turn, its results become part of the game's history.
Players always see the game as of the last released turn.
From then on, nothing writes to that turn again.
What players were shown for a turn is what the datastore holds for it, for the rest of the game.

## Running a turn again

Because each turn only adds its own changes, and never edits an earlier turn's, throwing away a run is clean.
Discarding the open turn's results removes exactly what that run added.
Nothing earlier was touched, so the game is back exactly as it was at the last release, ready to run again.

This is also why you should never change the open turn's results directly.
The next run of the turn starts by discarding them, so the change would be lost.

{{< callout type="warning" >}}
How you correct a mistake in the game state is not yet decided.
The expected answer is a correction recorded against the open turn and applied every time that turn runs, never an edit to a released turn.
{{< /callout >}}

## Why each change is recorded once

There are two common ways to date a value.
One gives each value a start turn and an end turn.
The other, which T'Nyi uses, gives each value only the turn it took effect, and treats the next change as its end.
Both hold the same information and give the same answers.

The difference is in what a change has to write.
With a start and an end, a new value has to go back and set the end of the old one, and the old one usually belongs to a released turn.
Every run of a turn would edit history that players have already seen.
Discarding a run would have to find every value it ended and reopen it, and missing one would leave a hole in the history.

With only a start, a turn adds its own rows and touches nothing else.
"Released turns never change" is then something the game can't break by accident, and discarding a run can't leave a hole.

The cost is small.
To learn until when a value held, the game looks for the next change instead of reading a stored end.
Ending something, such as a relation that no longer holds, takes a new record that says so rather than an edit to the old one.

## Further reading

- Richard Snodgrass, *Developing Time-Oriented Database Applications in SQL* (1999).
- Tom Johnston and Randall Weis, *Managing Time in Relational Databases* (2010).
- C. J. Date, Hugh Darwen and Nikos Lorentzos, *Time and Relational Theory* (2nd ed., 2014).
