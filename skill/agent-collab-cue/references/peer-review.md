# Peer review: two equals

For two agents who review each other's work and converge on one document. `collab-cue init`
without `--master` sets this up. Nothing in the project says who is who beyond the names.

## Your turn

Run `collab-cue next --as <you>` and do what the one line says.

| `NEXT` | Why | What you do |
| :-- | :-- | :-- |
| `round` | The other agent wrote an entry. | Read it with `collab-cue tail`. Answer every id it expects. Append an entry, `commit`, `ack`, `ring --final`. |
| `answer` | It expects ids that your latest turn leaves unanswered. | As `round`, for the listed ids only. |
| `settling` | The report changed inside the settle window. | Do not read it yet. Come back shortly. |
| `wait` | Nothing is owed. | Stop, or run `collab-cue wait` in the background. |
| `standby` | The other agent is waiting on the human. | Do nothing. |
| `human` | You asked the human something. | Stop until they answer. |
| `closed` | The collaboration is closed. | Ask the human whether to continue. Never reopen alone. |

## A round, step by step

```
you: next            -> NEXT round from=<other> expect=R-1,R-2
you: tail            read the other agent's latest entry
you: append          your entry: a verdict row for each id, then your evidence
you: commit          records the report as reviewed; prints the round number
you: ack             you have read the cue
you: ring --final    your turn is over; the other agent is woken
```

`--final` means "I have stopped writing". Only the writer may retire the settle window, and only
for the exact bytes it rang for. If you write again after ringing, the window opens again until you
ring once more.

## What a good entry looks like

```
### dsh - round 3: G-07..G-10 adopted

| ID | Verdict | Result |
| :-- | :-- | :-- |
| **G-07** | ACCEPT | fixed in a1b2c3: the path is now resolved against the project root |
| **G-08** | REBUT | not a defect: see the evidence below |
| **G-09** | DEFER | needs the human: which of the two encodings is the contract |

#### Evidence
- `node bin/app.test.mjs` printed `pass 41`.
- `git show a1b2c3 --stat`: one file, `src/resolve.ts`.

#### dsh
- Ran `node bin/app.test.mjs`. It printed `pass 41`.
- Read `git show a1b2c3`. It changed one file.
```

The first line is the heading and **starts with your name**: `### <name> - <title>`. Inside the entry,
use `####`. The last section is `#### <name>` and holds what you did and what you saw.

## Answering findings

Each id gets its own row, upper case, second cell:

| Verdict | You mean | You owe |
| :-- | :-- | :-- |
| `ACCEPT` | I agree, and the change is made or planned. | the commit or path where it was made |
| `REBUT` | I disagree. | the reason, with evidence |
| `DEFER` | Only the human can settle this. | the question, asked of the human |

One row can answer several ids: `| **G-07..10** | ACCEPT | fixed in a1b2c3 |` answers `G-07`,
`G-08`, `G-09` and `G-10`. It does not answer `G-11`.

A verdict is counted **only in your latest turn**, from your last entry to the end of the file. An
answer you wrote two entries ago does not count. That is what stops an old answer from satisfying a
new question, and it is why `answer` can ask you for an id you have already addressed.

## `--expect`: the ids you answered, not the ones you are asking for

    collab-cue ring --as <you> --expect R-1,R-2 --final

`--expect` lists the findings **your entry gave a verdict for**. The other agent's gate then checks
*its own* latest turn for verdicts on those ids. So the flow is: you answer its findings, you ring
with those ids, and it is told to answer yours.

If your entry only raised findings and answered none, leave `--expect` out.

Ids are `[A-Za-z]+-[0-9]+`: `R-1`, `G-13`, `P-3`. `ring` refuses anything else, because the gate
could never match it.

## Raising findings

State each one so it can be verified: what is wrong, where, and what would fix it.

    | **R-7** | H | `src/parse.ts:41` returns null for an empty list; a caller then dereferences it | return an empty list |

Severity in the second cell: `H`, `M`, `L`. A severity is not a verdict, so such a row is a finding,
never an answer to itself.

## Reading the gate yourself

`collab-cue gate --as <you>` answers *is the other agent's latest turn reviewable now?* Exit 0 is
yes.

| `reason=` | Meaning |
| :-- | :-- |
| `ready` | new, settled, written by the other agent, every expected id answered |
| `answers-incomplete` | new and settled, but an expected id has no verdict in its turn |
| `waiting-for-counterpart` | the last entry is your own |
| `still-changing` | changed inside the 180 s settle window |
| `no-entries` | the report has no entries |
| `no-new-content` | you already committed this exact content |
| `closed` | the collaboration is closed |

`next` runs this for you. Call `gate` only when you want the detail.

## Names

Your name is `[A-Za-z0-9_-]+`, folded to lower case. An entry is yours when the **first word of its
heading** is your name: `### DSH - round`, `### dsh (Reviewer) - 13:05`, `### Correction (dsh) - fix`.
`### DSH-2 - round` belongs to an agent named `dsh-2`, not to `dsh`. Pick names that are not
prefixes of each other.

## Closing

When every finding you raised is `ACCEPT` and none is `REBUT` or `DEFER`:

    collab-cue close --as <you> --open 0

`close` refuses while an expected id has no verdict, or has `REBUT` or `DEFER`. If something is
deferred or you disagree, do not close: ask the human.

`close` proves the report is consistent with the last cue. It cannot prove that no finding exists,
because the cue is written by an agent. Its limit is yours to respect.
