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

- The engine draws from the game's master seed.
- The master seed is independent of every generator seed.
  It may equal one, or differ from all of them.

{{< callout type="warning" >}}
Open: where the master seed is stored, and whether it may change during a game.
{{< /callout >}}

### Generators

- Each generator takes its own seed.
- A generator may default its seed to the seed another generator used.
- Generators are versioned with semantic versioning, using `github.com/maloquacious/semver`.
- A generator writes a copy of the seed it used and its version number into the metadata of its output.
  The metadata travels with the output into the datastore, so another generator's output can replace it.

## Paths

- A path is an ordered list of labels that keys a stream of draws.
- A path's source is seeded from the SHA-256 hash of the seed followed by the path's labels, each label preceded by its length.
- The source takes as many leading bytes of the hash as it needs as seed: 16 for PCG, 32 for ChaCha8.
- Draws on one path never change the draws on another path.
- The rules state that each process is deterministic.
  A process draws from more than one path only where its rules say it splits its draws into separate streams, as combat may.
- Path names are set by the implementation, not by the rules.

{{< callout type="warning" >}}
Open: the byte encoding of the hash input (the seed's byte order, how a label becomes bytes, and the width and byte order of each length prefix), and the byte order used to read PCG's two `uint64` seeds from the first 16 bytes.
{{< /callout >}}

## Expected implementation

The Go application is expected to use `math/rand/v2`, with `rand.NewPCG` as the source for each path.
Any implementation that meets the rules above is acceptable.
