---
title: Generators
weight: 40
---

Rules for generators: the processes that build a game's starting data.
Random draws in a generator follow the [PRNG]({{< relref "prng#generators" >}}) rules.

## Inputs

- Each generator defines its own inputs.
- A seed is one input, and the generator decides what it uses the seed for.
- Creating a generator's inputs is not part of any workflow.

## Output

- A generator's output is a [world model]({{< relref "world-model" >}}), which holds metadata and world data.
- Every generator's output conforms to the same world model, whatever its inputs.
- The world model is independent of the generator that writes it, and of how it is stored (for example, JSON or SQLite tables).
- A world model a generator writes is the same as one a game master could write by hand.
- The world model's metadata holds the generator's seed.
- The primary store for a world model is a JSON file (see [World model JSON]({{< relref "world-model-json" >}})).
- Loading a world model into the datastore is a separate step from generating it.
- Starting positions come from their own generator, in a workflow separate from generating the world.

{{< callout type="warning" >}}
Deferred: the workflow that loads a world model file into the datastore the engine uses is not yet defined.
{{< /callout >}}

## In the application

- A generator in the application may write its output directly to the datastore.
- The game master then reviews the data and publishes it to the game, as a separate step.

{{< callout type="warning" >}}
Open question: where does unpublished generated data live, and what does publishing it do in the datastore?
See [Datastore]({{< relref "datastore" >}}).
{{< /callout >}}

## World generators

| Generator | Inputs | Output |
| --------- | ------ | ------ |
| First world generator | A seed, and a file of valid UTF-8 text that describes the world | A world model |

- Other world generators may take other inputs, or build the world procedurally.

{{< callout type="warning" >}}
Open question: what are the rules for the content of the first world generator's input file?
{{< /callout >}}
