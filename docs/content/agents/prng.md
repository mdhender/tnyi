---
title: PRNG
weight: 10
---

Rules for the pseudo-random number generator (PRNG) used by the engine and the generators.
For why the rules are this way, see [Seeds and repeatable results]({{< relref "/gamemaster/explanation/seeds" >}}).

## Determinism

| Process   | Same inputs                                   | Result                                     |
| --------- | --------------------------------------------- | ------------------------------------------ |
| Engine    | Engine version, master seed, datastore state, orders | Identical turn                      |
| Generator | Generator, seed, inputs                       | Identical output                           |

- Determinism is required.
  The Go package that provides the PRNG is an implementation detail (see [Expected implementation](#expected-implementation)).
- A random outcome comes only from a draw on a path (see [Paths](#paths)).
  The clock, a process-wide random source, and the iteration order of unordered collections never affect an outcome.
- An engine change that alters the replay of any turn requires a new engine version number, under semantic versioning.
- Replays under different engine versions need not match.

{{< callout type="warning" >}}
Open: which part of the engine version (major, minor, or patch) a change to replays bumps.
{{< /callout >}}

{{< callout type="warning" >}}
Open: how generators are versioned, and whether a new generator version may change its output for the same seed and inputs.
{{< /callout >}}

## Seeds

| Property     | Rule |
| ------------ | ---- |
| Value        | One unsigned 64-bit integer (`uint64`). |
| Text form    | Usually a hexadecimal string with a `0x` prefix. |
| JSON storage | A hexadecimal string or base64. Never a JSON number, which a reader may convert to a 64-bit float and lose bits. |
| Second word  | When a source needs a second `uint64`, it is the first output of SplitMix64 whose state starts at the seed. |
| Owner        | The person running the workflow sets the seed for that workflow. |
| Visibility   | Hidden from players. |

{{< callout type="warning" >}}
Open: whether a seed of zero is allowed.
{{< /callout >}}

### Engine

- The engine draws from the game's master seed.
- The master seed is independent of every generator seed.
  It may equal one, or differ from all of them.

{{< callout type="warning" >}}
Open: where the master seed is stored, and whether it may change during a game.
{{< /callout >}}

### Generators

- Each generator takes its own seed.
- A generator may default its seed to the seed another generator used.
- A generator writes a copy of the seed it used into the metadata of its output.
  The metadata travels with the output into the datastore, so another generator's output can replace it.

## Paths

- A path is an ordered list of labels.
- Each path has its own PCG source, made by hashing the path's labels with the seed.
- Draws on one path never change the draws on another path.
- The rules for each process define the order of draws within a path.

{{< callout type="warning" >}}
Open: how paths are named (for example by turn, phase, and system).
{{< /callout >}}

{{< callout type="warning" >}}
Open: the hash function, how labels are encoded for it so that no two different paths share a source, and how its output becomes the PCG source's two `uint64` seeds.
{{< /callout >}}

## Expected implementation

The Go application is expected to use `math/rand/v2`, with `rand.NewPCG` as the source for each path.
Any implementation that meets the rules above is acceptable.
