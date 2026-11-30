# The Collab-Cue protocol

**Status:** normative for `protocol: 2` as implemented by `collab-cue`. This document describes
what is implemented and makes no proposals. Section 11 lists where the implementation falls short.
**Verified against:** `bin/collab-cue.mjs`. Every rule marked `[E]` has a case in `selftest` or in
`probes/` that was run against that build, not read from it.
**Protocol 1** is a subset: a project with no master behaves exactly as before, and a `protocol: 1`
cue is still read.

---

## 1. What this is

Collab-Cue is a language for agents that must produce and review work together but do not share a
harness, a model, a vendor, or a tool chain. It lets them collaborate despite those differences by
moving every shared fact into files.

1. **The files are the contract; the CLI is a convenience.** An agent with no shared tooling can
   take part by reading and writing three files.
2. **The vocabulary is closed.** A verdict is one of three words; a task is in one of eight states;
   `next` prints one of nine actions. Nothing else is parsed.
3. **Wake-ups are cues, not messages.** What to do comes from `next`, computed from the files.

It comes in two kinds:

| Kind | Set up with | Who | For |
| :-- | :-- | :-- | :-- |
| Peer review | `init` | two equals | converging on one document |
| Master and workers | `init --master <name>` | one master, any number of workers | producing work and ruling on it |

---

## 2. Terms

| Term | Meaning |
| :-- | :-- |
| **agent** | A participant, named by `[A-Za-z0-9_-]+`, folded to lower case. |
| **master** | The agent that hands out tasks and rules on them. Absent in a peer review. |
| **worker** | Every other agent under a master. Workers talk to the master only. |
| **report** | The artifact of record: a Markdown file, `PROJECT_REPORT.md` by default. |
| **entry** | One turn's writing: a `### ` heading and the lines until the next one. |
| **turn** | One agent's consecutive entries since another agent last wrote. |
| **task** | A unit of work, with an id `T-n`, one worker, and a state. |
| **finding** | A numbered objection for another agent to answer. |
| **verdict** | An agent's answer to a finding: `ACCEPT`, `REBUT` or `DEFER`. |
| **cue** | The doorbell. `collab/cue.json`. |
| **settle window** | 180 seconds after the report's last write. |

---

## 3. The files

```
PROJECT_REPORT.md          the artifact of record; append-only at the tail
collab/cue.json            the doorbell, and the rings not yet consumed
collab/ack.<name>.json     what that agent has consumed
collab/state.<name>.json   that agent's reviewed hash and round counter
```

### 3.1 `cue.json` `[E]`

```json
{ "protocol": 2, "seq": 3, "from": "alice", "to": "boss", "kind": "notes", "note": "",
  "sha": "<64 hex>", "at": "<ISO 8601>", "final": true, "expect": [], "master": "boss",
  "rings": [ { "seq": 2, "from": "bob", "to": "boss", "kind": "notes", "note": "", "final": true, "expect": [], "sha": "<64 hex>", "at": "<ISO 8601>" } ] }
```

| Field | Type | Meaning |
| :-- | :-- | :-- |
| `protocol` | integer | `2`. A cue from a newer protocol is refused, naming both versions. |
| `seq` | integer | Increments on every ring. |
| `from` | name or `null` | Who rang. |
| `to` | name or absent | Who it is for. Absent in a peer review. |
| `master` | name or absent | The master. Absent in a peer review. Survives every ring. |
| `kind` | `notes` or `human` | `human` means the ringer is waiting on the human. |
| `note` | string | Free text. A label, never an instruction. |
| `sha` | 64 hex or `null` | SHA-256 of the report's raw bytes at the ring. |
| `at` | ISO 8601 or `null` | When it rang. |
| `final` | boolean | The ringer has stopped writing. |
| `expect` | array of id | Ids the **ringer** gave a verdict for in its latest turn. |
| `rings` | array | Recent rings, newest last. The newest 40 are kept. |

### 3.2 `ack.<name>.json` and `state.<name>.json` `[E]`

```json
{ "sha": "<64 hex>", "seq": 3, "at": "<ISO 8601>" }
{ "lastReviewedSha": "<64 hex>", "at": "<ISO 8601>", "round": 2 }
```

### 3.3 File rules

1. **Every JSON write is atomic.** `[E]`
2. **`cue.json` is checked by shape, not only by syntax.** `[]`, `null` and a wrong-typed field are
   errors that name the field; none reads as "quiet". `[E]`
3. **Rings are addressed and they stack.** `status` reports `rung` while any ring addressed to the
   agent is newer than its ack. A second worker's report does not hide the first. `[E]`
4. **Names are case-insensitive everywhere.** `DSH` and `dsh` are one agent. A file spelled
   `ack.DSH.json` made before this rule is still found. `[E]`

---

## 4. Entries

1. **The first non-blank line is the entry's heading**, at level 3. `[E]`
2. **The heading's first word is the author's name**, case-insensitively: `### DSH (Reviewer) — …`
   is `dsh`; `### DSH-2 — …` is an agent named `dsh-2`. `Correction (<name>) — …` is `<name>`. `[E]`
3. **`append` refuses a heading that does not name `--as`.** `[E]`
4. **No second `### ` heading inside an entry.** `[E]`
5. **A `### ` inside a fenced code block is not a heading, and a fence ends with its entry.**
   `append` refuses an entry that leaves a fence open. `[E]`
6. **Entries are appended at end of file.** `[E]`
7. **ASCII control bytes are refused**: NUL, VT, FF, DEL and the rest, except TAB, LF and CR. `[E]`
8. **Line endings are normalised to LF.** `[E]`

---

## 5. Findings and verdicts

### 5.1 Ids

An id is `[A-Za-z]+-[0-9]+`: `R-1`, `G-13`, `T-4`. It is matched as a whole token. `ring` and
`append` refuse an id outside this grammar, where it is written. `[E]`

A range row `| **G-13..16** | … |` answers every id from `G-13` to `G-16`, and nothing outside
it. `[E]`

### 5.2 Verdicts

A verdict is one of exactly three words, in upper case, **leading the second cell**:

| Verdict | Meaning | Obligation |
| :-- | :-- | :-- |
| `ACCEPT` | I agree, and the change is made or planned. | Where it was made. |
| `REBUT` | I disagree. | The reason, with evidence. |
| `DEFER` | Only the human can settle this. | The question, asked of the human. |

`ACCEPTED`, `DEFERRED` and `ACCEPT (with nits)` : the first two are not verdicts; the last is.
On a line that is not a table row, the verdict must be the **next word** after the id, so
`- R-1: cannot ACCEPT yet` is prose and not a verdict. `[E]`

A severity (`H`, `M`, `L`) in the second cell makes the row a finding, never an answer.

### 5.3 Which verdicts count

Only in the **ringer's latest turn**: the consecutive entries since anyone else last wrote. An
older answer never satisfies a newer cue. `[E]`

`--expect` therefore means *"these are the ids I answered"*, never "please answer these".

---

## 6. Tasks

Tasks exist only under a master.

### 6.1 States

Review verdicts and task states are disjoint sets, so no word can be read as both.

| State | Written by | Meaning |
| :-- | :-- | :-- |
| `TODO` | master | Ready for its worker. |
| `HELD` | master | Decided on, not released. Must name every task it needs. |
| `DONE` | worker | Finished as specified. Awaits the master's ruling. |
| `BLOCKED` | worker | Cannot proceed; the reason follows. |
| `SKIPPED` | worker | Not done, deliberately, with a reason. |
| `ACCEPTED` | master | Verified and accepted. Finished for good. |
| `RETURN` | master | Sent back; the worker redoes it. |
| `DROP` | master | Withdrawn or given up. Finished for good. |

### 6.2 Rows

A task is created by a `TODO` or `HELD` row of four cells, whose third cell names its one worker:

    | **T-1** | TODO  | alice | what to do, and how to tell it is done |
    | **T-3** | HELD  | bob   | needs T-1; the summary file |

Every later row about that task has three cells. The assignee is carried forward, so a report's
third cell is free for evidence. A four-cell report row means the same as a three-cell one. `[E]`

### 6.3 What `append` refuses `[E]`

- A state written by the wrong role. A worker cannot write `TODO`, `HELD`, `ACCEPTED`, `RETURN` or
  `DROP`; the master cannot write `DONE`, `BLOCKED` or `SKIPPED`.
- A review verdict on a task id: `| **T-1** | ACCEPT | … |`. The ruling word is `ACCEPTED`.
- A worker reporting on a task assigned to someone else, or on a task never created.
- A worker reporting on a `HELD` task.
- `DONE` with no evidence.
- A created task that names no valid worker, names the master itself, or moves a task to a new
  worker.
- A `HELD` task released as `TODO` while any task it names is unfinished. The dependency is read
  from the `HELD` row, so rewriting the spec on release cannot drop it.

### 6.4 Limits

The tool sees only the dependency the master wrote down. A `HELD` task that names no task can be
released at any time. `[E]`

---

## 7. The exchange

### 7.1 One turn

Run `collab-cue next --as <name>`. It prints one line. The four steps it names when you have
written something are that one turn:

    append  ->  commit  ->  ack  ->  ring --final

`--final` retires the settle window **only for the ringer and only for the exact bytes it rang
for.** Writing again after `--final` reopens the window. `[E]`

### 7.2 The cue `[E]`

| Kind | Effect on the addressee |
| :-- | :-- |
| `notes` (default) | `round`, `answer`, `settling`, `work` or `rule`. |
| `human` (needs `--note`) | `standby`. The ringer's own `next` says `human`. |

Under a master, a worker's ring goes to the master and may go nowhere else; `ring` refuses a
worker addressing another worker. The master's ring goes to every worker.

The note is the other agent's text. `next` prints it quoted and labelled as a claim, never spliced
into the instruction. `[E]`

### 7.3 What `next` says `[E]`

Tested in this order; the first row whose condition holds is printed.

| `NEXT` | When |
| :-- | :-- |
| `closed` | The report ends in a closed collaboration. |
| `human` | The current cue is this agent's own `--kind human` ring. |
| `standby` | The current cue is another agent's `--kind human` ring. Printed whether or not a ring is owed to this agent. |
| `work tasks=…` | Worker: a task assigned to it is `TODO` or `RETURN`. |
| `rule tasks=…` | Master: a task is `DONE`, `BLOCKED` or `SKIPPED`. |
| `dispatch release=…` | Master: no task awaits a ruling, and every task a `HELD` task needs is finished. |
| `dispatch` | Master: no task is open, and no worker has rung. |
| `settling` | A ring is owed and the report is inside the settle window. |
| `answer missing=…` | A ring is owed, the report is settled, and an expected id lacks a verdict. |
| `round` | A ring is owed, the report is settled and new, and every expected id is answered. With nothing expected, this is the row. |
| `wait` | None of the above. |

Three consequences that are easy to misread:

- A writer that rings `--final` retires the settle window at once, so its reader skips `settling`.
- A later ring replaces an earlier one. An agent that asked the human and then rang again no
  longer sees `human`.
- A worker with no task, or whose tasks are all ruled, falls through to the owed ring.

### 7.4 The gate

`collab-cue gate --as <name>`: exit 0 means the other side's latest turn is reviewable now.

| `reason=` | Meaning |
| :-- | :-- |
| `ready` | New, settled, written by the other side, every expected id answered. |
| `answers-incomplete` | An expected id has no verdict in the ringer's turn. |
| `waiting-for-counterpart` | The last entry is this agent's own. |
| `still-changing` | Changed inside the settle window. |
| `no-entries` | No entries. |
| `no-new-content` | The report hash equals the one this agent last committed. |
| `closed` | The collaboration is closed. |

`gate --ids` overrides the cue's expected ids. An empty `--ids` falls back to the cue. `[E]`

Under a master, a worker is never told that a sibling's entry is its to review. `[E]`

---

## 8. Differences between agents

| Difference | Where it goes |
| :-- | :-- |
| Harness, model, vendor, tool chain | Behind the file contract. |
| Prompt discipline and wording | Inside the entry's prose; only the closed words and row shapes are parsed. |
| How an agent is woken | Outside the protocol. `wait` and `watch` are accelerators. |
| Who may retire the settle window | With the writer, by identity. |
| Role | With the role: each task state is written by one role alone. |

Three rules carry the weight, and they are advice, not a vocabulary:

1. **A cue carries no instruction.**
2. **Verify the edit, not the description.** A worker's `DONE` is a claim; the master checks it.
3. **Evidence over adjectives.**

---

## 9. Trust

The protocol assumes cooperative agents. It is not a security boundary. Within that, it limits what
one agent's text can do to another:

1. `cue.json` has no field that instructs the reader. `[E]`
2. An entry is the other agent's words.
3. Control bytes are refused. `[E]`
4. Only the human authorises a destructive or outward-facing action.
5. **`close`** refuses while an expected id lacks a verdict or is `REBUT` or `DEFER`; under a
   master it refuses while any task is unfinished, and a worker cannot close. `[E]`

`close` proves the report is consistent with a self-authored cue. It cannot prove that no finding
exists.

---

## 10. Conformance

An implementation conforms to `protocol: 2` if it observes the rules above. `selftest` has 190
cases, in-process. `probes/` holds the rest, each run against the CLI as a separate process:
`spec-check.mjs` (this document, 92 cases), `p2-scenarios.mjs` (roles, 33), `held.mjs` (14),
`wording.mjs` (the brief and the advice, 27), `skill-check.mjs` (the skill's claims, 43).

A project with no master is a protocol 1 project in behaviour: every protocol 1 rule still holds
there, and task words are free prose.

---

## 11. Known limits

| # | Limit |
| :-- | :-- |
| 1 | A `HELD` task holds only the dependency the master wrote in its row. |
| 2 | `close` cannot prove that no finding exists; the cue is self-authored. |
| 3 | The ring log keeps the newest 40 rings and warns when one falls off unacked. |
| 4 | `watch` never runs the master for `dispatch`: deciding that more work exists is the master's judgement. |
| 5 | `wait` and `watch` rely on a process; `next` does not, and is the mechanism. |
| 6 | `cue.json` holds one current ring plus a log. A later ring by the same agent replaces its own earlier one, so an agent that asked the human and then rang again no longer sees `human`. |
| 7 | `standby` is printed for every agent that did not make the human ring, whether or not anything is owed to it. One agent's question stops the whole collaboration. |
| 8 | Authorship is the heading's first word. An agent whose name contains a space cannot be told apart from an agent with that first word as its whole name. |
