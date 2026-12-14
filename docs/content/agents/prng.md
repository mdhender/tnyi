---
title: PRNG
weight: 10
---

Rules for the pseudo-random number generator (PRNG) used by the engine and the generators.
For why the rules are this way, see [Seeds and repeatable results]({{< relref "/gamemaster/explanation/seeds" >}}).

## Determinism

| Process   | Same inputs                                                  | Result           |
| --------- | ------------------------------------------------------------ | ---------------- |
| Engine    | Engine version, master seed, datastore state, orders         | Identical turn   |
| Generator | Generator, generator version, seed, inputs                   | Identical output |

- Determinism is required.
  The Go package that provides the PRNG is an implementation detail (see [Expected implementation](#expected-implementation)).
- A random outcome comes only from a draw on a path (see [Paths](#paths)).
  The clock, a process-wide random source, and the iteration order of unordered collections never affect an outcome.
- A change that alters the replay of an engine turn or a generator's output requires a new version number for the engine or that generator, under semantic versioning.
  Agree the new version number with the project owner before making the change.
- Replays under different versions need not match.

## Seeds

| Property     | Rule |
| ------------ | ---- |
| Value        | One unsigned 64-bit integer (`uint64`). |
| Zero         | Rejected. |
| Text form    | Usually a hexadecimal string with a `0x` prefix. |
| JSON storage | A hexadecimal string or base64. Never a JSON number, which a reader may convert to a 64-bit float and lose bits. |
| Second word  | When a source needs a second `uint64`, it is the first output of SplitMix64 whose state starts at the seed. |
| Owner        | The person running the workflow sets the seed for that workflow. |
| Visibility   | Hidden from players. |

### Engine

- The game has one master seed, stored in the datastore with the game data.
- The master seed may change during a game.
  The datastore records each change with the turn number from which it takes effect.
- A turn draws from the master seed in effect at that turn.
- The master seed is independent of every generator seed.
  It may equal one, or differ from all of them.

### Generators

- Each generator takes its own seed.
- A generator may default its seed to the seed another generator used.
- Generators are versioned with semantic versioning, using `github.com/maloquacious/semver`.
- A generator writes a copy of the seed it used and its version number into the metadata of its output.
  The metadata travels with the output into the datastore, so another generator's output can replace it.

## Paths

- A path is an ordered list of labels that keys a stream of draws.
- A path's source is seeded from the SHA-256 hash of the input below.
  All integers are big-endian.

  | Part           | Bytes |
  | -------------- | ----- |
  | Seed           | 8, the `uint64` seed |
  | For each label, in path order | 4, the `uint32` length of the label's UTF-8 bytes, then those bytes |

- The source takes as many leading bytes of the hash as it needs as seed: 16 for PCG, 32 for ChaCha8.
- PCG's first seed is hash bytes 0 to 7, and its second is bytes 8 to 15, each read as a big-endian `uint64`.
- Draws on one path never change the draws on another path.
- The rules state that each process is deterministic.
  A process draws from more than one path only where its rules say it splits its draws into separate streams, as combat may.
- Path names are set by the implementation, not by the rules.

Example, with seed `0x3c6ef372fe94f82b` and the path `("alpha", "β")`:

| Value        | Hex |
| ------------ | --- |
| Hash input   | `3c6ef372fe94f82b` `00000005` `616c706861` `00000002` `ceb2` |
| SHA-256      | `77259ad5b99884b12bef22cfeca1d963941c28aeae8941f3cc3048990ed4059e` |
| PCG seeds    | `0x77259ad5b99884b1`, `0x2bef22cfeca1d963` |

## Expected implementation

The Go application is expected to use `math/rand/v2`, with `rand.NewPCG` as the source for each path.
Any implementation that meets the rules above is acceptable.
