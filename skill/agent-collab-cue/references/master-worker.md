# Master and worker: one orchestrator, one or more workers

`collab-cue init --master <name>` sets this up. The master hands out work and rules on it; each
worker does its own tasks and reports to the master.

**Hub and spoke.** Workers talk to the master only. A worker never addresses, reviews, or reports on
another worker. A worker who finds a problem in another worker's work raises it to the master as a
finding. `ring` refuses a worker addressing anyone but the master.

A worker's `DONE` is a claim. Only the master's `ACCEPTED` makes it a fact.

## Your turn

Run `collab-cue next --as <you>` and do what the one line says.

| `NEXT` | Who | Why | What you do |
| :-- | :-- | :-- | :-- |
| `work tasks=T-1,T-2` | worker | tasks assigned to you are ready | do them, report each with a task row, send the entry |
| `rule tasks=T-1,T-2` | master | workers have reported | verify each claim yourself, then rule on each |
| `dispatch` | master | no task is open, or a held task can be released | dispatch the next tasks, or release the held one |
| `round` | either | the other side raised a finding or a question | read it, answer each id |
| `answer` | either | ids you were expected to answer are missing | as `round`, for those ids only |
| `settling` | either | the report changed inside the settle window | do not read it yet |
| `wait` | either | nothing is yours to do | stop, or run `collab-cue wait` in the background |
| `standby` | either | the other side is waiting on the human | do nothing |
| `human` | either | you asked the human something | stop until they answer |
| `closed` | either | closed | a worker stops; the master asks the human |

## The task table

Tasks are rows in the report. The master creates a task with one of two rows:

    | **T-1** | TODO  | alice | add the health endpoint; done when curl /health prints 200 |
    | **T-3** | HELD  | bob   | needs T-1; the summary file |

The third cell names the one worker who owns the task. Every later row about that task has three
cells: the assignee is carried forward, so the third cell is free for evidence.

| State | Written by | Meaning |
| :-- | :-- | :-- |
| `TODO` | master | ready for its worker |
| `HELD` | master | decided on, not released: it needs another task's result, and must name every task it needs |
| `DONE` | worker | finished as specified. Awaits the master's ruling |
| `BLOCKED` | worker | cannot proceed; the reason follows |
| `SKIPPED` | worker | not done, deliberately, with a reason |
| `ACCEPTED` | master | verified and accepted. Finished for good |
| `RETURN` | master | sent back; the worker redoes it |
| `DROP` | master | withdrawn, or given up. Finished for good |

How a task moves:

```
TODO -----> DONE ------> ACCEPTED        finished
  |  \       |
  |   \      +--------> RETURN ---> DONE (again) ...
  |    \     |
  |     +--> BLOCKED --> RETURN (with the human's answer) or DROP
  |     +--> SKIPPED --> ACCEPTED or RETURN
  |
 HELD --> TODO (released) or DROP       DROP anywhere it is not finished
```

### `HELD`: a task that must wait

Give a task `HELD` when it needs another task's result first, and **name every task it needs** in
its spec: `needs T-1; the summary file`. The tool reads the dependency from that row.

- A `HELD` task is not offered to its worker.
- `close` refuses while any task is `HELD`.
- You cannot release it as `TODO` until every task it named is `ACCEPTED` or `DROP`.
- When that happens, `next` tells you: `NEXT dispatch release=T-3`. Write it again as `TODO` with
  the same worker.

The tool sees only the dependency you wrote down. A `HELD` task with no task named in its spec can
be released at any time, because as far as the tool knows it needs nothing.

## For the worker

When `next` says `work tasks=T-1,T-2`:

1. Find your rows: `collab-cue tail` prints the entries that hold the task table. Read each spec.
2. If a task was `RETURN`ed, read the master's reason first. Fix any review finding it names.
3. Do the work.
4. Report each task with one row, in your own entry. Then `commit`, `ack`, `ring --final`.

```
### alice - T-1 and T-2

#### Tasks
| **T-1** | DONE | work/a.txt; (Get-Content work/a.txt).Count printed 3 |
| **T-2** | BLOCKED | need the staging key; asked the master |

#### alice
- Ran (Get-Content work/a.txt).Count. It printed 3.
- Did not start T-2: it needs a credential I do not have.
```

- **`DONE` needs evidence you checked yourself.** A path, a command and its output. `append`
  refuses `DONE` with an empty third cell.
- **`BLOCKED` when you cannot start or cannot proceed.** Say what stops you.
- **Never write `ACCEPTED`.** `append` refuses it from a worker.
- **Do not touch a task assigned to another worker.** `append` refuses that too.

## For the master

### Dispatch

A spec is verifiable: name the file, the shape, and the check you will run. A worker can satisfy a
weak spec wrongly. "Exactly 3 lines" is met by three copies of the same line; say "3 lines, each a
greeting in a different language".

Give the next unused `T-n`. One row per task. Each task names exactly one worker.

### Rule

When `next` says `rule tasks=T-1,T-2`:

1. Read the reports: `collab-cue tail`.
2. **Verify each claim yourself.** Open each file. Run each check. Do not accept on the worker's
   word.
3. Rule on each task with one row, in your own entry. Then `commit`, `ack`, `ring --final`.

```
### boss - rule on T-1 and T-2

| **T-1** | ACCEPTED | verified: (Get-Content work/a.txt).Count printed 3; the lines are Hello, Bonjour, Hola |
| **T-2** | RETURN | the test does not cover the empty list; add it and report DONE |
```

- **`ACCEPTED` only what you verified.** Write the command you actually ran, and what it printed.
- **`RETURN` with exactly what to change.** The worker reads it and redoes the task.
- **`DROP` when it is no longer needed.**

A `BLOCKED` task usually needs the human. Ask with `ring --kind human`, then stop. When you have
the answer, `RETURN` the task with it, or `DROP` it.

### Close

When every task is `ACCEPTED` or `DROP` and nothing remains to do:

    collab-cue close --as boss --open 0

`close` refuses while any task is unfinished, naming each one and its state. A worker cannot close.

## What each side sees

| You wrote | You are told | The other side is told |
| :-- | :-- | :-- |
| worker: `DONE` report, then ring | `wait ... await the master's ruling` | master: `rule tasks=T-n` |
| master: `ACCEPTED`, then ring | `dispatch` or `wait` | worker: `wait`, no task left |
| master: `RETURN`, then ring | `wait` | worker: `work tasks=T-n` |
| worker: `BLOCKED`, then ring | `wait ... await the master's ruling` | master: `rule tasks=T-n`, told to ask the human |
| worker: `ring --kind human` | `human`: you asked; stop | master: `standby`. Do not start a round. When the worker has its answer it rings normally |

Rings stack. Two workers can report before the master reads either one; the master sees
`rule tasks=T-1,T-2` and rules on both in one turn.

Usually it is the master who asks the human, on a `BLOCKED` task. A worker may ask directly, but the
master then waits too, with nothing to do until the worker returns.

## More than two workers

The protocol is one master and any number of workers. In a live run, two workers reported at almost
the same moment and both reports reached the master intact.

- `collab-cue brief --as <name>` gives each worker the same brief with its own name.
- Run one watcher per agent if you use `collab-cue watch`.
- A worker with no task is told `NEXT wait ... no task is assigned to you. Run ack, then stop`.

## If you find a problem in another worker's work

Do not address that worker. Raise it to the master as a finding:

    | **R-4** | H | `work/counts.txt` skips seven; line 7 reads eight | fix it, then report DONE again |

The master decides whether to `RETURN` the task.
