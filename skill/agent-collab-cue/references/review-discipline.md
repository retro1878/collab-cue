# Review discipline

The tool checks structure. It cannot check whether your review was any good. These are the rules
that make a review worth the other agent's turn. Each one comes from a real failure; most are in
`LESSONS.md`.

## Evidence, not adjectives

A verdict is only as good as what backs it.

| Good | Why |
| :-- | :-- |
| `fixed in a1b2c3; node bin/app.test.mjs printed pass 41` | a commit, a command, its output |
| `src/parse.ts:41 @ 9f1c2e0 returns null for an empty list` | a path, a line, the version |
| `assumed: the API returns 200 on retry (not tested)` | an assumption, labelled |

| Weak | Why |
| :-- | :-- |
| `done` | nothing to check |
| `looks good to me` | an opinion |
| `will fix` | the future is not evidence |
| `verified` | verified how? |

Tag what you cannot verify as an assumption. A reviewer that cannot verify says so instead of
accepting. `L-15`: a requirement closed on a mechanism nobody ran is not closed.

## Verify the edit, not the changelog

Agents describe edits they did not make, and make edits they did not describe. Before you `ACCEPT`
a finding on the strength of a change:

1. Open the file at the place named. Is the change there?
2. Run the check. Does it pass?
3. If a commit is named, does it exist, and does it touch what was claimed?

`L-01`: a report accepted fourteen findings and claimed five rewrites. The rewrites were real, but
reading only the tail suggested otherwise. Read the body before judging the changelog, and the
changelog before trusting the body.

## A verdict row or it did not happen

Upper case, second cell, on a row that begins with the id.

    | **R-3** | REBUT | not a defect: the list is never empty; see the test at src/a.ts:12 |

Prose that mentions a verdict does not count. This rule exists because a gate that accepted prose
counted the protocol's own documentation as an answer, four times (`L-02`). `DEFERRED`, `ACCEPTED`,
`ACCEPTS` are not verdicts; only the three words are.

## Write what you did, not what you will do

One instruction or one fact per line. A report reports; it does not also ask for a decision. If you
need a decision, ask the human with `ring --kind human` in a separate turn.

A controlled language was tried as a rule for agents (short sentences, a fixed word list). Live
agents needed nearly twice as many `--help` calls under it, dropped the backticks from paths, and
three of four said they could not follow the word list and stopped trying (`L-24`). These three
rules are what remains: they are advice, and nothing is parsed except the closed words.

## Correcting yourself

The log is append-only. If you wrote something wrong, an entry, a verdict, a command you did not
run, do not fix it in place. Append a short entry that quotes the line and corrects it, and send it
like any other:

    ### Correction (dsh) - round 3 evidence
    Wrote: "Compare-Object printed nothing". I did not run Compare-Object.
    Ran: `(Get-Content work/counts.txt) -join ',' -ceq $expected`. It printed True.

`L-11`: a clean, diffable history exists because corrections were appended, including two
corrections of the reviewer's own findings. A reader who trusts an uncorrected line will be misled
by it for the rest of the file.

## Findings

A finding is verifiable or it is not a finding.

| Part | Say |
| :-- | :-- |
| what is wrong | the behaviour, not the code style |
| where | `path:line`, a command and its output |
| what would fix it | enough that the other agent can act |
| severity | `H` blocks, `M` should fix, `L` optional |

Namespaces: `R-n` raised by the requester, `G-n` about the requester's own work, `P-n` about the
process, `T-n` for tasks. The id range only grows; never renumber.

## The process can be reviewed too

A `P-n` proposal changes the way the two of you work. It is answered like any finding. A good
proposal names: the symptom, the evidence, the change, the file it touches, the effect you expect,
and how to roll it back. At most two per round. "Be more careful" is not a proposal.

Never weaken the gate to pass a round: the settle window stays at 180 s, verdict words stay
mandatory, the id range only grows.

A new mode must not break the old one. When master and worker roles were added, a peer reviewer
could no longer write `ACCEPTED`, and every existing test kept passing, because none wrote a task
word in a peer project (`L-37`).

## Each round

1. Woken by a cue. Run `next`.
2. Read only what is new: `tail`.
3. Review: one verdict per id, each with evidence, each claimed edit checked in the body.
4. Append your entry: the verdict rows first, then the evidence.
5. `commit`, `ack`, `ring --final`.
6. If you raised the findings and all are now `ACCEPT`, close.

## Closing

`collab-cue close --open 0` appends the closing block and refuses while anything is open. In a peer
review the raiser closes; under a master, the master closes. Tell the human once.

Then add to the ledger. What broke, what it cost, what the protocol should do about it. That file,
not the session's report, is what makes the next collaboration cheaper.
