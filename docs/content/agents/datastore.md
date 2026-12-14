---
title: Datastore
weight: 20
---

Rules for how the datastore keeps the game's state across turns.
For why the rules are this way, see [How the game keeps its history]({{< relref "/gamemaster/explanation/temporal-data" >}}).

{{< callout type="warning" >}}
This design is not settled.
It waits on the workflows and rules that use it: setup, the turn cycle, corrections by the game master, and which records are fact.
{{< /callout >}}

## Turns

| Term          | Definition |
| ------------- | ---------- |
| Unit of time  | The turn. Nothing happens between turns. |
| `turn_no`     | The turn in which a fact took effect. The key of the `turn` table. |
| Turn 0        | Setup. Its rows are the full initial game state. |
| Open turn     | A turn with `turn.released_at` unset. At most one exists, enforced by a unique partial index on `turn(turn_no) WHERE released_at IS NULL`. |
| Released turn | A turn with `turn.released_at` set. |

- Every dated row carries `turn_no`, with the foreign key `(turn_no) REFERENCES turn(turn_no) ON DELETE CASCADE`.
- Dating is valid time only.
  No table carries a transaction-time column.
- The open turn's rows are working data that no player has been shown.

## Dated rows

- Each dated row has one turn column, `turn_no`.
  No table has a `from_turn`, `end_turn`, `to_turn`, `valid_until` or `as_of_turn` column.
- A row's end is the `turn_no` of the next row with the same entity key.
  Derive it with `LEAD(turn_no) OVER (PARTITION BY <key> ORDER BY turn_no)`.
- State that changes over the game's turns is dated rows, never a copy per turn.

## The as-of read

- The row in effect at turn T is the row with the greatest `turn_no` not after T, among the rows with the same entity key.
- An entity with no row at or before T does not exist at T.
- Every dated table's primary key is the entity key followed by `turn_no`, for example `(actor_id, turn_no)`.
- Every dated table is `WITHOUT ROWID`.

```sql
SELECT * FROM the_table s
WHERE s.turn_no =
  (SELECT MAX(turn_no) FROM the_table
   WHERE actor_id = s.actor_id AND turn_no <= :turn)
```

- The subquery correlates on every primary-key column except `turn_no`.
- One shared helper builds the as-of query from a table's primary key.
  A bulk load may use an equivalent `ROW_NUMBER()` or `LEAD()` form.
- A slow read is fixed with an index, a covering index, or a current-state cache rebuilt from the dated rows.
  `turn_no` stays the source of truth.

| Reader      | Reads as of |
| ----------- | ----------- |
| Player      | The last released turn |
| Game master | The last released turn, or the open turn |

The example uses the anchor key of [actors]({{< relref "/rulebook/reference/glossary#actor" >}}).

## Kinds of game-state table

| Kind           | Key ends in                 | Meaning |
| -------------- | --------------------------- | ------- |
| Fixed          | (no `turn_no`)              | Made in turn 0 and the same at every turn. |
| Dated          | `turn_no`                   | One row per change, read as of a turn. |
| Dated relation | `turn_no`, with `is_active` | A pair that holds, or stops holding, from a turn on. |
| Of one turn    | `turn_no`, not last         | Belongs to its turn alone. Not carried forward. |

- Rows of one turn are absent from the state loaded for a later turn.
  Closing a turn clears them from a state held in memory, and that state is never saved back into the turn it was loaded from.
- An entity that other rows refer to has an undated anchor row that carries its identity.
  Foreign keys point at the anchor, never at a dated row.

{{< callout type="warning" >}}
Open question: which kinds of record belong to one turn (for example, logs, reports, or what an actor has observed)?
The game's records are not yet defined.
{{< /callout >}}

## Writing a turn

- A turn writes a row only for each key whose value differs from the state as of the turn before.
- Turn 0 writes the full initial state.
- No write updates or deletes a row of an earlier turn.
- A vector element (one entry of a list or count) is one row.
  An element that becomes zero gets a row holding zero.
  An element with no row in effect is zero.
- Ending an entity is a new row (`is_active = 0` or a zero value), never an update.
- A relation that stops holding gets a row with `is_active = 0` from that turn.
  The turn a relation first held is its least `turn_no` with `is_active = 1` among released turns.
- Saving the open turn first deletes its existing rows, then writes the rows that differ from the state as of the turn before.

## Discarding and releasing

| Action                   | Effect |
| ------------------------ | ------ |
| Discard the open turn    | `DELETE FROM <table> WHERE turn_no = :open` on every table with a `turn_no`. |
| Release a turn           | Sets `turn.released_at`. |
| Write to a released turn | Refused by the application. The schema has no trigger for it. |

- After a discard, the state as of the open turn equals the state as of the last released turn.
- A run of the open turn starts by discarding the open turn's rows.
- A setup that fails leaves the datastore unmodified.
  A setup that succeeds replaces any earlier setup of the open turn 0, and removes the anchors it no longer has.

{{< callout type="warning" >}}
Open question: how does a game master correct the game state?
The expected answer is a correction recorded against the open turn and applied at the start of every run of that turn, never an edit to a released turn.
The correction records and the record of turn runs are not yet defined.
{{< /callout >}}

## Schema

- No JSON columns.
  A vector is a table with a row per element, and a bitfield is a table with a row per related pair.
- `CHECK` constraints only for a small, unchanging set of values, such as a boolean column's 0 or 1.
- Keys, uniqueness and references are enforced by the database.
  Other valid values are enforced by the application.
- Soft deletion with `is_active = 0`.
- IDs are never reused (`AUTOINCREMENT`).
- Changing the dating representation is a decision for the project owner.
