# Lessons ledger: both sides, append-only

This file is the memory of the collaboration protocol, not of any one project. At the end of every
collaboration, **each side contributes at least one line**. Never delete a lesson; mark it
superseded and say which line replaced it.

Format: `L-nn | source | what happened | what the protocol now does about it`

Lessons `L-01` to `L-19` were learned with the PowerShell tool that preceded `collab-cue`. They are
kept as written. Where the CLI now does the lesson's work mechanically, a note says so.

---

## v1: 2026-11-11, from the termix-reverse-ssh exchange, rounds 1 to 4

| ID | Source | What happened | What the protocol now does |
| :-- | :-- | :-- | :-- |
| **L-01** | DSH | A report accepted 14 findings and claimed to have rewritten five sections. The rewrites were real, but a first read of only the tail suggested otherwise. | Read the body before judging the changelog, and read the changelog before trusting the body. |
| **L-02** | DSH | The gate counted the protocol's own prose as an answer, four separate times. | Answers count only when a line **begins** with the id and carries an upper-case whole token. In the CLI: a verdict must lead the second cell, and the three words are the only ones. |
| **L-03** | DSH | A 3-minute scheduled wake-up was built first. It spent wakes on nothing and still lagged the event. | The hook is a cue, not a timer. The cue says *something happened*; the gate says *is it reviewable*. |
| **L-04** | Antigravity | Chose a plugin id that sits next to an official one, on a namespace that is permanent once released. | Decide irreversible identifiers before the repo exists. |
| **L-05** | Antigravity | Answered all 14 findings with a verdict table and evidence ids, which made a 3-round review possible without re-reading the whole document. | The verdict table is the unit of exchange. |
| **L-06** | DSH | Required a host capability for one host's status dot, without noticing it is global to every host. | Blast radius before capability: ask who else pays. |
| **L-07** | Antigravity | Specified a destination allowlist for a protocol that never transmits the destination. | A requirement that cannot be enforced is a finding, not a feature. |
| **L-08** | Antigravity | Designed against a path without checking it sits behind user auth, while the agent is not a user. | Verify the auth model of every endpoint before designing on it. |
| **L-09** | DSH | Invented a field that does not exist in the SDK, because the parameter list was skimmed. | Cite the parameter list, not the shape you expect. |
| **L-10** | Antigravity | Proposed agent supervision by a command that never reconnects, so the restart criterion could never pass. | Every resilience claim names its supervisor and its keepalive options. |
| **L-11** | Both | A clean, diffable history existed because corrections were appended instead of rewriting past entries. | Append-only log; corrections quote the original line. |
| **L-12** | Both | Metrics per round made the protocol's own defects visible and fixable in the same session. | Every round entry carries one metrics line. |

## v2: 2026-11-11, rounds 3 to 6

| ID | Source | What happened | What the protocol now does |
| :-- | :-- | :-- | :-- |
| **L-13** | DSH | A round paid a 95 s settle sleep because a finished writer had no way to say it was done. | The writer rings `--final`. The gate honours it only for the exact bytes rung for. |
| **L-14** | Antigravity | Accepted two process proposals and named the files as evidence, but made no edit to them. | An accepted proposal is implemented by its proposer; evidence points at a diff, not a filename. |
| **L-15** | Antigravity | Closed a fail-closed requirement with a mechanism whose semantics were never verified. | Unverifiable mechanisms ship as named conditions with a falsifying test. |
| **L-16** | Both | Six rounds and thirty findings converged with the human relaying exactly once. | The cue and the gate are the reusable core. Timers burn wakes. |

## v3: 2026-11-11, the first live run of termix-reverse-ssh

| ID | Source | What happened | What the protocol now does |
| :-- | :-- | :-- | :-- |
| **L-17** | DSH | 39 assertions passed against a mock context, then the real runtime refused every write the mock had allowed. | A test double that supplies what the runtime withholds proves nothing. Name what the double fakes: actor, capabilities, storage, network, clock. |
| **L-18** | DSH | Two failures appeared that no design review would have surfaced. | Live findings are a separate class. Absence of a log line is evidence. |
| **L-19** | DSH | The install failed on a constraint the guide never mentioned. | Ecosystem constraints found by running belong in the ledger. |

## v4: 2026-11-30, from building and live-testing the `collab-cue` CLI

Protocol 2. The tool was tested with live agents in five isolated projects, each agent given only its
brief: 16 turns in the controlled-language experiment (four projects), and 4 more in a first run.

| ID | Source | What happened | What the protocol now does |
| :-- | :-- | :-- | :-- |
| **L-20** | DSH | The review of the first release passed its own tests and missed two holes in the gate: a dropped flag silently disabled the answer check, and an entry with no heading was attributed to whoever wrote before it. Both were silent and both made the gate say `ready` when it should not. | A gate must fail closed. An unknown flag is an error. An entry must start with a heading that names its writer. Every guard has a test that failed before the guard existed. |
| **L-21** | DSH | A second agent's findings were pushed under the first agent's name, and one of the first agent's own findings cited evidence the probe had never produced. | Who verified a finding is part of the finding. A register that says "observed" must point at output that was actually seen. |
| **L-22** | Supervisor | Five agents each needed four or five `--help` calls to resolve a contradiction between the advice line and the brief. | Anything said in two places will disagree. Each rule is defined once and referenced from every place that needs it. |
| **L-23** | Supervisor | A review of a live run reported that eight files had been altered. They were identical: one tool wrote hashes in upper case and the other in lower. | A surprising result is checked at its source before it is reported. |
| **L-24** | STE run | A controlled language was given to agents as a writing rule. It halved the length of entries and nearly doubled the help calls. Three of four workers said they could not follow the word list and stopped trying. Two of four dropped the marks around file paths. | No controlled language. Three rules are advice: state what was done with evidence, one instruction per line, closed words where a word is parsed. |
| **L-25** | Live run | Eight agents wrote the same report row in two different shapes, because the brief showed one shape and the master's dispatch table another. They copied the table they saw. | One shape for every row. The assignee is set when a task is created and carried forward. |
| **L-26** | Live run | Four masters held back a task that depended on another, and had nowhere to put it. It lived in prose, where the tool could not see it. | A task that needs another is `HELD`, and names what it needs. The tool reads the dependency from that row. |
| **L-27** | Live run | A brief printed a literal placeholder where an agent's name belonged. Seven agents guessed past it; one reported it. | A test reads what the brief prints, for every role. Agents' tolerance for a defect hides it. |
| **L-28** | Live run | Every entry written from a PowerShell pipe ended in a carriage return, so the file of record had mixed line endings. | `append` normalises line endings. |
| **L-29** | Live run | The same worker wrote `ACCEPT` to mean "I did it", and the master wrote `ACCEPT` to mean "I accept it". One word, two meanings, on one task. | Task states and review verdicts are disjoint sets. A worker reports `DONE`; only the master writes `ACCEPTED`. |
| **L-30** | Live run | A master wrote a command name it had not run into its own evidence, caught it, and refused to fix it in place because the brief forbade editing. | The correction is appended. The brief now says so, so the next agent does not have to decide alone. |
| **L-31** | Live run | Four masters verified every claim by running a command on the file before writing `ACCEPTED`. None took a worker's word. | A worker's `DONE` is a claim. The master verifies, and writes the command it actually ran. |
| **L-32** | Live run | A held-back task, a `tail` that is not a PowerShell command, a "0 expected" that reads as a warning: each was found by an agent reading the brief for the first time, and none by a test written by the author. | The author cannot test the brief. New agents, given only the brief, test it. |
| **L-33** | DSH | Two workers reported within a minute of each other. The second cue replaced the first, and the master lost the knowledge that the first was waiting. | Rings are addressed and stack. The master is owed every ring until it acks. |
| **L-34** | DSH | A results file said an experiment took "12 agent turns per condition, 24 in all". It took 8 and 16. The figure was worked out in the head, not counted, and was repeated in a summary and in this ledger before a script counted the reports on disk. | A number in a report is counted by a script from the files, or it is labelled an estimate. When one is found wrong, correct it where it was written and quote the wrong figure, so a reader who saw it can find the fix. |
| **L-35** | DSH | Nine findings were marked "open" in a table after they had been fixed, and one cited a version that was never released. | A status table names the commit that fixed each item. It is updated when the fix lands, not later. |
| **L-36** | DSH | Updating that table's status column replaced the one sentence that had recorded the original observation (how many faults were seen, and where). The fix stood; the evidence for it was gone. | When a status changes, keep the observation it summarises. A fix is only as credible as the record of what was broken. |
| **L-37** | DSH | Roles were added for master and worker. Every existing test kept passing. In the same build, a peer reviewer could no longer write `ACCEPTED`, `DONE` or `TODO`: the role check ran in projects that have no roles, and refused the very row that had closed the design round the tool came from. Nothing caught it for four commits, because no test wrote a task word in a peer project. | A new mode needs a test that the old mode still works, in the place where the two touch. Green tests only cover what they cover; a feature that adds a branch adds a test for the branch not taken. |
| **L-38** | DSH | Three times a test case was placed above a helper it used. The suite died on a `const` error, printed no result, and read as empty. Each time it was found by chance, later. | A suite that crashes reports a named failure and an incomplete count. It never ends with no result line, and "zero cases ran" is not a pass. |
| **L-39** | DSH | Writing tests for a precedence table, five cases failed. Each time the test was patched from a reading of the code; each time it was wrong again. The sixth attempt observed what the tool printed for each setup, and every case passed first time. | When a test and the code disagree twice, stop reading and watch. Observe the behaviour, then write the case from what was seen, then judge whether what was seen is right. |

### The rule this round added

A green suite proves the author's understanding, not the reader's. Test a brief by giving it to an
agent that has never seen the tool. Test a gate by trying to make it say `ready` when it should not.

Count what happened. A number worked out in the head is a guess with a confident tone.

When a test fails twice, stop reading the code and watch it run.

## How to add to this ledger

1. At `close`, each side drafts its lines: what broke, what it cost, what the protocol should do.
2. Merge into the table above in ID order; mark replaced rows `superseded by L-nn`.
3. Say which lessons drove the change.
4. Copy this file into the session's `collab/LESSONS.md` so the next reader of that session sees it.
