# Review — PR #1 `fix/review-findings` → `master`

**Repo:** retro1878/collab-cue · **Head:** `595f65ed0efab0675282d675c056ceae18bc2357` · **Base:** `1993bc27b277050f55c99715f5193dd6f6d7ae7a`
**Scope:** 3 files, +264/−107 (`bin/collab-cue.mjs` +220/−98, `README.md`, `LICENSE` new)
**Reviewed:** head and base blobs pulled independently, selftest and CLI probes run against both.
**Status:** open — none of the findings below has been answered or rebutted yet.

## Verdict

**Request changes.** The PR is honest and substantial: every defect it claims to fix reproduces on
base and is genuinely fixed on head, and the selftest really does drive the CLI (28/28 pass). But two
guard holes remain and they are in the gate itself, which is the one component whose whole job is to
be un-bluffable. F1 and F2 should block; F3–F4 are cheap and belong in this PR; F5–F7 are follow-ups.

| # | Severity | Finding | Line @ `595f65e` |
| :-- | :-- | :-- | :-- |
| F1 | **High** | Unknown / `--key=value` flags are silently dropped — `gate --ids=R-1` reports `ready=yes` with the answer check disabled | `bin/collab-cue.mjs:32-44`, `:187` |
| F2 | **High** | `append` never requires an entry heading, and never checks it names `--as`; authorship is then inferred from the last heading anywhere | `:242-246`, `:104-121`, `:189-191` |
| F3 | Medium | Any hyphenated variant of your own name (`### DSH-2`) is read as the counterpart → you gate `ready` on your own bytes | `:114-115` |
| F4 | Medium | Re-ringing the same bytes with new `--expect` is invisible: `status` stays `quiet` | `:172`, `:206` |
| F5 | Low | `close` is still bypassable with one extra command (`ring --expect ''` then `close --open 0`); `--open` is self-reported | `:269-277` |
| F6 | Low | `gate` returns `ready=yes` on a report with no entries at all (`lastAuthor=unknown`) | `:191`, `:196` |
| F7 | Low | The *reviewer* can retire the writer's settle window by ringing `--final` | `:193-195` |
| F8 | Low / env | `selftest` cannot run inside a confined agent sandbox (piped stdio → `EPERM`) | `:299-302` |
| n1–n4 | Nit | control-byte message hardcodes `(R-41)`; `close` not idempotent; `append` silently creates a missing report; bare `--file` reads stdin | `:240`, `:278-287`, `:248` |
| F9 | **High** | `missingAnswers` scans the entire report instead of the counterpart's latest entry — old answers or finding definitions mentioning `ACCEPT`/`REBUT`/`DEFER` silently satisfy new `--expect` | `:128-134`, `:188`, `:276` |
| F10 | **High** | `append` scans every line for `/^###\s/` without ignoring fenced code blocks (` ``` ` / `~~~`) — markdown examples or shell comments (`###`) cause valid entries to be refused | `:243-246`, `:104-111`, `:258-263` |
| F11 | Medium | `tail` slices from the last non-`as` heading (`if (m && !isMine) start = i`), dropping earlier entries when the counterpart writes ≥2 consecutive entries (e.g., entry + `### Correction (DSH)`) | `:255-265` |
| F12 | Medium | F3's proposed `firstToken` fix breaks `HOOK.md §2.3` correction blocks (`### Correction (DSH) — ...`), where the first token is `correction`, not the agent name | `:114-121`, `REVIEW-PR1.md:105-108` |
| F13 | Low | `status` checks `if (json)` directly instead of `flag(json)`, so `--json false` or `--json 0` still outputs JSON; `writeJson` uses a shared `pid` temp path | `:173`, `:82` |

## What I verified as fixed `[E-1]`

Ran base and head side by side in temp roots. Each row is an observed behaviour, not a changelog claim.

| Claim | Base | Head |
| :-- | :-- | :-- |
| well-formed entry with its own `###` heading | refused `exit=1` | accepted |
| NUL in entry | **appended** `exit=0` | refused |
| `close` without `--open` | **closed** `exit=0` | refused |
| `ring --final false` | `"final": true` | `"final": false` |
| settle window | 1 s | 180 s (≥120 s protocol minimum ✓) |
| `R-1` answered by `R-10` | counted as answered | `missing=R-1` ✓ |
| corrupt `cue.json` | read as quiet | hard error, no stack trace ✓ |
| `selftest` 28 cases | re-tested copied logic | drives the real CLI, **28/28 PASS** ✓ |
| line endings | — | 0 CRLF in head blob; shebang survives ✓ |
| `LICENSE` | — | MIT, matches `package.json` `"license": "MIT"` ✓ |

## Findings

### F1 — Unknown and `=`-form flags are silently ignored, and `gate` fails open `[E-2]`

`flags()` (`:32-44`) takes everything after `--` as a key and never splits on `=`, and no command
validates its key set. So a dropped value is indistinguishable from an absent flag.

```
gate --as amy --ids R-1    → STATE ready=no  ... reason=answers-incomplete missing=R-1
gate --as amy --ids=R-1    → STATE ready=yes ... reason=ready                missing=none
gate --as amy --id R-1     → STATE ready=yes ... reason=ready                missing=none   (typo)
ring --as dsh --expect=R-1 → rung by dsh (0 expected id(s))                                 (silently empty)
```

The second and third lines are the failure that matters: the answer check is the gate's only
content check, and an ordinary POSIX spelling silently disables it *and* turns the verdict green.
`ring --expect=R-1` is quieter still — it prints `0 expected id(s)` but rings a cue that asks nothing,
so the counterpart's review is never requested.

**Fix (one place).** In `flags()`, split the key: `const [key, ...rest] = a.slice(2).split('=')` and
use `rest.join('=')` when non-empty. Then pass an allowlist per command and `die()` on anything else,
so `--id`/`--ids=` are loud instead of load-bearing. Kills the whole class, including `--json=1`.

### F2 — `append` doesn't enforce the heading rule it documents, so authorship is spoofable `[E-3]`

`:242-246` only refuses a *second* `###`. An entry with no heading at all, or with a heading that
names somebody else, is accepted. `lastHeading()` (`:104`) then attributes it to whatever heading
appeared last in the file — including one written turns ago by the counterpart.

```
append --as amy '### Amy - round 1'          # amy's real entry
append --as zed '| R-9 | DEFER | zed here |' # zed, no heading
ring --as zed --final
gate --as amy → STATE ready=no new=yes settled=yes lastAuthor=amy reason=waiting-for-counterpart
gate --as zed → STATE ready=yes ...                                          reason=ready
```

Zed's new content lands in the file of record and the counterpart is affirmatively told *not* to look
at it. Same result with a forged heading (`append --as zed '### Amy - forged'`): amy is blocked,
zed reviews its own text. The `--as`-based detection added in this PR is the right idea, but it is
only consulted, never enforced at write time.

**Fix.** In `cmdAppend`, require `first` to exist and match `/^###\s/`, and require
`isMine(lines[first], as)` before writing; otherwise `die("entry must start with '### <your --as> name'")`.
In `cmdGate`, derive the author from the entry block containing the last non-empty line rather than
the last heading anywhere. Note `README.md` already states this rule — it is the code that lags.

### F3 — Hyphen is inside the word class, so `name-2` reads as "not me" `[E-4]`

`isMine` (`:114-115`) requires `($|[^\w-])` after the name, and `-` is in that class. Anything
suffixed — a round number, a model tag, `### DSH-2` — fails the test, and `authorOf` then returns
`dsh-2`:

```
append --as dsh '### DSH-2 - entry'
ring --as dsh --final
gate --as dsh → STATE ready=yes new=yes settled=yes lastAuthor=dsh-2 reason=ready
```

Dsh gates `ready` on its own last entry. Boring headings (`### DSH - round 12`) are fine; anything
that glues the name to a suffix is not, which makes this a matter of when, not if.

**Fix.** Compare the heading's first token instead of running a boundary regex:
`const firstToken = (h) => (h.match(/[\w]+/) ?? [''])[0].toLowerCase()`, then `isMine = firstToken(h) === as.toLowerCase()`.
`DSH-2` → `dsh` ✓, `DSHS` → `dshs` ✓, `Amy-2` → `amy` ✓, and `authorOf` becomes the same value, so
`lastAuthor=` stops disagreeing with `notMe`.

### F4 — A re-ring with new ids never reaches the counterpart `[E-5]`

`status` (`:172`) considers only `cue.sha !== ack.sha`. Ringing again for the *same* bytes is the
documented way to say "I have not answered your ids yet" — the protocol's own `answers-incomplete`
path — but the bytes don't change, so the counterpart sleeps:

```
dsh: append → ring (sha S)
amy: status → state=rung ; ack
dsh: ring --expect R-1,R-2      (same sha S, asking for answers)
amy: status → CUE as=amy state=quiet from=dsh expect=R-1,R-2
```

`expect` is visibly non-empty and `state=quiet` at the same time — the two halves of the line contradict
each other.

**Fix.** Add a monotone `seq` to `cue.json` (or compare the `at`/`expect` tuple) and treat
`cue.seq > ack.seq` as rung. One integer, and it also makes the doorbell robust to a ring that only
changes `note`.

### F5 — `close` still cannot tell "nothing open" from "I said nothing is open" `[E-6]`

`:271-277` correctly refuses a missing `--open` or a non-zero one, and checks the cue's expected ids.
But the cue is writable by the closer, so the check is one command deep:

```
ring --as amy --expect R-1 ; close --as amy --open 0   → refusing to close: expected id(s) not answered: R-1 ✓
ring --as amy --expect ''  ; close --as amy --open 0   → closed ✓
```

The PR body's "close could be bypassed by omitting `--open`" is accurate as written, but `--open` is a
self-report and there is no `--force` only in the sense that there is a `ring` instead. Either say so
in `README.md`, or make `close` check something the closer cannot author: the cue's `expect` must be
non-empty *or* the last entry must be the counterpart's and answered, and the cue must be newer than
the last report write.

### F6 — `notMe` defaults to true when there is no author `[E-7]`

`:191` is `!isMine(null, as) === true`, so a report with zero entries is "written by somebody else":

```
init ; (age report 400 s) ; gate --as amy
→ STATE ready=yes new=yes settled=yes age=400s lastAuthor=unknown reason=ready
```

No content exists to review. Harmless in practice but it is a false `ready`, and this protocol exists
to remove false `ready`s. Treat unknown authorship as `waiting-for-counterpart` (or add a
`no-entries` reason).

### F7 — The settle window protects the reader, and the reader can switch it off `[E-8]`

`finalForThis` (`:194`) honours `cue.final` for any cue, not just the writer's. The settle window exists
so a reader never opens a half-written file; the reader can retire it:

```
append --as dsh (half an entry) ; gate --as amy → settled=no reason=still-changing
ring --as amy --final            ; gate --as amy → settled=yes reason=ready
```

**Fix.** Honour `final` only when `cue.from` is the last author (the writer retiring its own window),
or only when `cue.from !== as`.

### F8 — `selftest` is unrunnable in the sandboxes this tool targets `[E-9]`

`:299-302` spawns children with piped stdio. Under the file sandbox used by this harness, that is
denied (`spawnSync` → `EPERM`, `status: null`), and the selftest dies with an uncaught `ENOENT` on
`PROJECT_REPORT.md` rather than a readable "cannot spawn children here". Running unconfined, all 28
cases pass. Since the tool's users are agents in exactly such sandboxes, either document the
requirement in `README.md` ("selftest needs an unsandboxed shell") or catch `r.error?.code === 'EPERM'`
and emit one clear line instead of a stack trace.

## Nits

- `:240` always says `(R-41)`; ESC/DEL now land on a bug id that isn't theirs. Print the offending
  code points instead.
- `:287` — `close` twice appends two `## COLLAB CLOSED` blocks (verified). Refuse if the tail already
  contains one.
- `:248` — `append` silently creates a missing report while every other command says
  "not found (run `collab-cue init`)". Pick one.
- `:230` — bare `--file` falls back to stdin, so `append --file=x` (the `=` form) reads stdin and can
  block on a tty. Same root cause as F1; the F1 fix removes it.
- `bin/collab-cue.mjs` is mode `100644`. Fine for npm's shim; worth a thought if anyone runs
  `./bin/collab-cue.mjs` directly on Linux.

## Already-triaged, agreed

The PR's "Not done" list is honest and I agree with the deferral: a `wait` command and a distinct exit
code for "not ready" vs "error" (today both are 1, so `gate || die` cannot tell them apart). That is the
highest-value follow-up after F1/F2 — it is what lets a caller use the gate in a shell without parsing
stdout.

## Recommendation

1. **Block on F1 and F2.** Both are silent, both are reachable without malice, and both defeat the one
   guarantee the tool advertises.
2. Fold in **F3 and F4** — a first-token comparison and one `seq` field.
3. **F5–F7** may land as a documented limitation, but `README.md` should stop implying the close check
   is enforced rather than self-reported.
4. Re-run `selftest` unconfined after each change (F8) and add the flagged cases: `--ids=R-1`,
   unheadered entry, `### <name>-2`, re-ring same sha, empty report.

---

## Verification register

Every evidence tag in this document points at a command that was run, not at a reading of the code.

| Tag | Claim | How it was established | Observed |
| :-- | :-- | :-- | :-- |
| E-1 | the fixes are real | base and head CLI, same temp root, same inputs | base appended NUL / closed without `--open` / wrote `final: true`; head refused each |
| E-1 | the selftest is real | `node bin/collab-cue.mjs selftest` unconfined | `SELFTEST RESULT pass`, 28 `PASS` lines |
| E-1 | LF preserved | base64 blob `66e7dcb` decoded, byte count | 17698 bytes, 392 LF, 0 CRLF, shebang `23 21 2f…` |
| E-2 | F1 | `gate --ids=R-1`, `gate --ids R-1`, `gate --id R-1`, `ring --expect=R-1` | only the space form applied the ids; the others reported `ready=yes` / `0 expected id(s)` |
| E-3 | F2 | append as `amy`, then unheadered append as `zed`, `ring --as zed --final`, gate both | `gate --as amy` → `waiting-for-counterpart`; `gate --as zed` → `ready=yes` |
| E-4 | F3 | append `### DSH-2 - entry` as `dsh`, `ring --as dsh --final`, `gate --as dsh` | `ready=yes lastAuthor=dsh-2` |
| E-5 | F4 | `ring` sha S → `status`/`ack` → `ring --expect R-1,R-2` same bytes → `status` | `state=rung` then `state=quiet` with `expect=R-1,R-2` |
| E-6 | F5 | `ring --expect R-1` + `close --open 0`, then `ring --expect ''` + `close --open 0` | refused `exit=1`, then `closed` `exit=0` |
| E-7 | F6 | `init`, backdate report 400 s, `gate --as amy` | `ready=yes lastAuthor=unknown` |
| E-8 | F7 | append half an entry as `dsh`, `gate --as amy`, `ring --as amy --final`, `gate --as amy` | `still-changing` → `ready` at age 3 s |
| E-9 | F8 | `spawnSync` with default stdio under the file sandbox | `{"status":null,"error":"EPERM"}`; selftest died on uncaught `ENOENT` |
| E-10 | F9 | `append` finding row `\| **R-20** \| H \| Gate must not ACCEPT bad input \| Fix it \|` as `dsh`, then `append` entry without answering `R-20` as `antigravity`, `gate --as dsh --ids R-20` | `STATE ready=yes ... missing=none` (`exit=0`) |
| E-11 | F10 | `append --as dsh` with `### DSH - round 1` + fenced ```` ```sh \n ### comment in bash \n ``` ```` | `refusing to append: 1 extra '###' heading(s) inside the entry` (`exit=1`) |
| E-12 | F11 | `append` two consecutive entries as `zed` (`round 1` and `round 2`), then `tail --as dsh` | printed only `### Zed - round 2`, dropping `round 1` |
| E-13 | F12 | `append --as dsh '### Correction (DSH) — 2026-11-11'`, then `gate --as antigravity` | `lastAuthor=correction`; under F3's `firstToken(h) === as`, `isMine` would also become `false` for `dsh` |
| E-14 | F13 | `status --as dsh --json false` | printed JSON `{"as":"dsh","state":"rung",...}` instead of text line |

Environment: Windows, Node v26.7.0, PowerShell 7. Temp roots are discarded per probe; no probe wrote
outside its own `--root` except the read-only downloads of the base and head blobs.

The `bin/collab-cue.mjs` line numbers above are from the PR head (`595f65e`), not from `master`.

---

## Addendum — Deep-Dive Review (Antigravity)

Reviewed the full repository history (`3240b92` → `1993bc2`, PR #1 `9e4370a` → `595f65e`, and `review/pr1` `377b7f7`) alongside the origin session in `termix-reverse-ssh` (`PROJECT_REPORT.md` Rounds 1–19, `collab/HOOK.md`, `collab/LESSONS.md`, `collab/check_state.ps1`, `collab/cue.ps1`).

### Summary of Additional Findings (F9–F13)

#### F9 (High) — `missingAnswers` scans the entire historical report instead of the counterpart's latest turn (`[E-10]`)

`missingAnswers(text, want)` (`:128-134`, called at `:188` and `:276`) splits the entire `PROJECT_REPORT.md` from line 1 and checks whether *any* line in the file starts with `<id>` and contains `ACCEPT|REBUT|DEFER` after it. This breaks the gate in two ways:
1. **Self-answering finding definitions:** In `PROJECT_REPORT.md`, findings are introduced in Markdown tables (`| **R-20** | H | ... | ... |`). If the finding description or required action column mentions `ACCEPT`, `REBUT`, or `DEFER` in upper case (for example, `| **R-20** | H | Gate must not ACCEPT bad input | Fix it |`, which actually happened in `L-02` of the origin session!), `trimStart(line)` starts with `R-20` and `VERDICT.test(line.slice(id.length))` is `true`. The finding is marked as answered by the very table row that raised it, before the counterpart writes a single word (`[E-10]`).
2. **Re-opened or previously deferred IDs:** If `R-10` was answered with `DEFER` in Round 1 and re-expected in Round 5 (`ring --expect R-10`), the Round 1 row permanently satisfies `missingAnswers` for the rest of the file's life.

**Fix:** Scope `missingAnswers` to the counterpart's entries written *after* the requester's last `###` entry (or after the byte offset / entry corresponding to `state.<as>.lastReviewedSha`). Additionally, in table rows (`| ID | col2 | ...`), require the verdict token to be the **second cell** (`^\|\s*\*?\*?ID\*?\*?\s*\|\s*(ACCEPT|REBUT|DEFER)\b`) rather than matching anywhere in the row's prose.

#### F10 (High) — `append`, `lastHeading`, and `tail` do not ignore fenced code blocks (`[E-11]`)

In `cmdAppend` (`:243-246`), `lastHeading` (`:104-111`), and `cmdTail` (`:258-263`), every line matching `/^###\s/` is treated as an entry heading. Markdown fenced code blocks (` ``` ` or `~~~`) are not tracked.
- In `PROJECT_REPORT.md` (lines 231, 395), entries routinely include fenced Markdown templates (`### <Your agent name> — ...`) or shell/Python snippets with `###` comments.
- Passing such an entry to `collab-cue append` fails with `refusing to append: 1 extra '###' heading(s) inside the entry` (`[E-11]`).
- Worse, if a report already contains a fenced `###` block, `lastHeading` and `tail` misidentify it as an entry header.

**Fix:** Use a 6-line helper to strip or skip lines inside fenced code blocks (`/^(```|~~~)/`) when scanning for `### ` headings in `append`, `lastHeading`, and `tail`.

#### F11 (Medium) — `tail` drops earlier entries when the counterpart writes more than one entry in a row (`[E-12]`)

`README.md` (`:15`) documents `tail` as: *"everything since the counterpart's last entry"*, and the `G-13` design spec (`PROJECT_REPORT.md:1802`) defined `tail` as: *"prints only entries since `lastReviewedSha`"*.
However, `cmdTail` (`:259-263`) does:
```js
let start = 0;
lines.forEach((line, i) => {
  const m = /^###\s+(.+)$/.exec(line);
  if (m && !isMine(m[1], as)) start = i;
});
```
Because `start` is overwritten on *every* heading that is not `as`:
1. In `PROJECT_REPORT.md`, DSH frequently appended a main entry followed immediately by `### Correction (DSH)` (lines 521, 574, 774) or two consecutive entries (lines 588 & 613, 1298 & 1323, 1704 & 1727 & 1748). Running `tail --as antigravity` overwrites `start` at the last one and **drops all preceding unread entries from the counterpart** (`[E-12]`).
2. Conversely, if `as` has already replied at the bottom of the file, `tail --as me` still prints the counterpart's old entry AND `me`'s own latest entry after it.

**Fix:** Slice from the first non-`as` entry *after* the last `as` entry (or, if `state.<as>.json` exists, from the first entry after `lastReviewedSha`).

#### F12 (Medium) — F3's proposed `firstToken` fix breaks `HOOK.md` correction headings (`[E-13]`)

`HOOK.md §2.3` and `check_state.ps1:96` (`author-correction-block`) explicitly mandate `### Correction (DSH) — YYYY-MM-DD` for corrections.
- On PR #1 head, `isMine("Correction (DSH) — ...", "dsh")` is `true` (because `DSH` appears inside parens), while `authorOf` (`:120`) returns `correction` when queried by `antigravity` (`[E-13]`).
- If F3's recommendation (`firstToken(h) === as.toLowerCase()`) is applied verbatim, `firstToken("Correction (DSH)...")` is `"correction"`, which breaks `isMine` for `### Correction (<agent>)` blocks—regressing the `check_state.ps1:96` selftest fixture (`L-11`).

**Fix for both F3 and F12:** Strip a leading `Correction\s*` prefix (or parenthesized tag) before extracting the agent token, or require `cmdAppend` to format headings canonically as `### <as> — ...` (and `### <as> (Correction) — ...`) so the agent identifier is always the first token `[A-Za-z0-9_-]+` after `### `.

#### F13 (Low) — `status --json false` outputs JSON, and `writeJson` temp path is shared per PID (`[E-14]`)

1. PR #1 added `const flag = (v) => ...` (`:47`) to fix `--final false`, and applied it in `cmdRing` (`:160`), but forgot to apply it in `cmdStatus` (`:173`), which still tests `if (json)` directly. Thus `collab-cue status --as dsh --json false` outputs JSON (`[E-14]`).
2. `writeJson` (`:82`) writes to `${file}.${process.pid}.tmp` and `fs.renameSync`s it. That is atomic on POSIX and on Node/Windows `MoveFileExW(MOVEFILE_REPLACE_EXISTING)`, though Windows AV/indexers holding a brief read handle on `cue.json` can transiently fail `renameSync` with `EPERM`/`EACCES` (which is why `cue.ps1:31` had a 5-try retry loop).

### Assessment of F8 (Sandbox `spawnSync` `EPERM`)

In the Antigravity harness on this machine, `node bin/collab-cue.mjs selftest` runs and passes all 28 cases (`SELFTEST RESULT pass`), whereas in the Claude Code confined sandbox (`_pr-review/probe-spawn.mjs`) child process creation with piped stdio is blocked with `EPERM`. Adding an in-process dispatch fallback when `spawnSync` returns `r.error?.code === 'EPERM'` (or refactoring `main` into a callable `runCli(argv, stdin)` function) would make `selftest` work in **both** sandboxes with zero child-process overhead and ~10× faster execution.



---

## Re-review — 2026-11-30 (DSH)

**Scope:** this session's own work, from scratch. Everything above was treated as a claim to re-test.
**Versions:** PR #1 as reviewed `595f65e` · PR #1 as merged `df4c6ad` (= squash `e46f992`, byte-identical) ·
`master` `988c917` (= tag `v0.2.0` + PRs #7–#9) · npm `collab-cue@0.2.0`.
**Method:** three exact blobs extracted with `git show` and verified by `git hash-object` before use
(`66e7dcb`, `8606058`, `0faa47e`); one scripted probe suite per question, run against every version,
settling done by aging the report to 400 s so no row depends on who may ring `--final`.

### 0. Corrections to this document (append-only; nothing above is edited)

| # | Was written above | Correct statement | Evidence |
| :-- | :-- | :-- | :-- |
| C-1 | **Status:** "open — none of the findings below has been answered" | Stale. F1–F4, F6–F13 and all four nits were fixed in `df4c6ad` and are merged; F5 was documented, not fixed. Verified below. | E-20 |
| C-2 | §Addendum is headed "Deep-Dive Review (Antigravity)" and sits in this file under commit `7b57b85` | It is not DSH's work and was not verified by DSH before it was pushed. It was written 3 minutes after `377b7f7` by a different agent. Its five claims are correct — re-derived independently here — but they were never DSH's findings. | E-21 |
| C-3 | F3 "Fix: compare the heading's first token … `DSHS` → `dshs`" | **My proposed fix was wrong.** The report this tool exists to serve uses `### DSH (Reviewer / Coordinator) — …` 22 times and `### Antigravity (Initial Architect) — …`; first-token matching gives `dsh` for one and `antigravity` for the other, but the same rule breaks `### Correction (DSH) — …` (2 occurrences) — F12 caught that — and, uncaught, `### Correction to my own closing block (DSH)` (L774). The rule that shipped (`startsWith(name)` + boundary, `Correction (X)` unwrapped) is better than what I proposed. | E-22 |
| C-4 | F7 "Fix: honour `final` only when `cue.from` is the last author … **or only when `cue.from !== as`**" | The second alternative is the original bug: it lets any reader other than the ringer retire the window. Only the first alternative is sound; that is what shipped. | reading `595f65e:194` |
| C-5 | Verification register: "Temp roots are discarded per probe" | False for the original session. Six probe roots (`cc-base`, `cc-probe2…6`) were left in `%TEMP%` for 18 days. Removed 2026-11-30. | E-23 |
| C-6 | (not written, but done) "`gh auth setup-git` was the missing piece" | That command rewrote the **global** `~/.gitconfig` (`[credential "https://github.com"]` and `…gist.github.com`, 4 lines) without asking. It was scoped to one push and should have been a per-command `-c credential.helper=…` or an explicit question. The Windows Credential Manager *already* held `git:https://github.com` for `retro1878`; the `SEC_E_NO_CREDENTIALS` error was schannel, not a missing credential. The global change was never shown to be necessary. | E-24 |
| C-7 | "I did not comment on GitHub" | True for the PR, incomplete as a description of side effects: a branch `review/pr1` was pushed to a **public** repo, and the local checkout was left on it. Both were stated at the time; recorded here so the list is in one place. | `gh api …/branches` |

### 1. Are F1–F13 fixed? `[E-20]`

The same scripted suite (28 result rows), run on the version I reviewed and on the version that merged. "Bug present" counts
rows asserting the defect.

| | `595f65e` (reviewed) | `df4c6ad` (merged) | `988c917` (master) |
| :-- | :-- | :-- | :-- |
| F1 `--ids=R-1` / `--id` typo / `--expect=` silently dropped | bug present (4/4) | **fixed** (4/4) | fixed |
| F2 unheadered / forged-heading append accepted | bug present (3/3) | **fixed** (3/3) | fixed |
| F3 `### DSH-2` reads as the counterpart | present | **fixed** | fixed |
| F4 re-ring of identical bytes invisible | present (2/2) | **fixed** | fixed |
| F5 `ring --expect ''` then `close --open 0` | present | **still present — by design, documented at `master:574-575`** | still present |
| F6 empty report gates `ready` | present | **fixed** (`reason=no-entries`) | fixed |
| F7 reader retires the settle window | present (2/2) | **fixed** (2/2) | fixed |
| F8 `selftest` needs child processes | 28 cases, spawn-based | **fixed** — in-process, 55 cases | fixed — 98 cases |
| F9 whole-file answer scan | present | **fixed** | fixed |
| F10 fenced `###` | present (2/2) | **fixed** (2/2) | fixed |
| F11 `tail` drops all but the last counterpart entry | present | **fixed** | fixed |
| F12 `Correction (DSH)` heading | present (2 views disagree) | **fixed** (both read `dsh`) | fixed |
| F13 `status --json false` | present | **fixed** | fixed |

Selftest, counted from the `SELFTEST PASS` lines of each run: `595f65e` 28/28 · `df4c6ad` 55/55 ·
`988c917` 98/98, all exit 0. (A first draft of this line said 71 for master. That was a count of `t(`
calls made while reading, not a measurement; corrected before commit.)

### 2. Findings — things neither review caught `[E-25 … E-33]`

All of these reproduce identically on `df4c6ad`, `988c917` and npm `0.2.0` (the last is byte-identical to
tag `v0.2.0`, blob `147eb21`). Line numbers are `master` `988c917`.

| # | Severity | Finding | Line @ `988c917` |
| :-- | :-- | :-- | :-- |
| N1 | **High** | An unclosed code fence in *any* earlier entry hides every later heading: the gate inverts, `tail` returns nothing | `:181-199` |
| N2 | **High** | `close` succeeds on `DEFER` and `REBUT` verdicts; `brief` tells the agent not to, the tool does not refuse | `:576-590` |
| N3 | Medium | Non-table answers accept a verdict word anywhere after the id: `- R-1: cannot ACCEPT yet` counts as `ACCEPT` | `:249` |
| N4 | Medium | Real rows from the origin report are not recognised: `\| **G-13** \| ACCEPTED (your REBUT) \|`, and a range row `\| **G-13..16** \|` answers only `G-13` | `:246` |
| N5 | Medium | `cue.json` is validated for syntax only: valid-JSON-wrong-shape crashes with a raw TypeError or reads as `quiet` | `:314-319`, `:364` |
| N6 | Medium | `watch --exec` runs its argument through `shell: true`; `--as` is interpolated into that string's environment only, but `--note` content reaches the *agent's* prompt via `COLLAB_NEXT` unescaped | `:45-46`, `:448` |
| N7 | Low | Identity is case- and prefix-sensitive in `status`/`ack` (file names) but case- and prefix-folded in the report (headings): the same agent can ring for itself | `:211`, `:318` |
| N8 | Low | `gate --ids ''` overrides a cue's expected ids with nothing and reports `ready` | `:364` |
| N9 | Low | `gate` reports `ready` on a closed collaboration (`## COLLAB CLOSED` is ignored; only `next` checks it) | `:359-380` vs `:392` |

#### N1 — An unclosed fence inverts the gate `[E-25]`

`scan()` tracks fences but never closes one at end-of-entry. One forgotten ` ``` ` and every heading
after it stops existing:

```
dsh: ### DSH - entry / ``` / (forgot to close)      amy: ### Amy - reply / | R-1 | ACCEPT | reviewed |
gate --as dsh  → ready=no  lastAuthor=dsh  reason=waiting-for-counterpart   ← dsh is told to wait
gate --as amy  → ready=yes lastAuthor=dsh  reason=ready                    ← amy reviews her own text
tail --as dsh  → ""                                                       ← the reply is unreadable
```

Control: with the fence closed, both verdicts flip to the correct ones. Amy appended through the tool's
own `append`, which accepted her entry because `scan(body)` sees only her text. The consequence is the
same shape as the original F2, which this project rated High: new content lands, the reviewer is told
not to look, the author is told to review herself. F10 fixed fences *inside* an entry; the fence state
is not carried across entries.

**Fix.** Reset `fence = null` is wrong in general, so instead treat an entry as self-contained: in
`entries()`, scan each entry's lines from the heading with fresh fence state, or close any open fence at
the next blank-line-followed-by-`###`. Minimum: in `cmdAppend`, refuse an entry whose body leaves a fence
open (`scan` returns `fence !== null`), with the line number of the opening fence.

#### N2 — `close` accepts DEFER and REBUT `[E-26]`

The design round's G-16 answer is explicit: "`close` must exit non-zero whenever any H/M finding remains
open … if work pauses … record an explicit pause/handoff status rather than emitting `## COLLAB CLOSED`."
`brief` (`:491-493`) tells the agent the same. The implementation checks only that a verdict *exists*:

```
| **R-1** | DEFER | needs the human |  → close --open 0 → closed  (exit 0)
| **R-1** | REBUT | not broken      |  → close --open 0 → closed  (exit 0)
```

`missingAnswers` returns the ids with no verdict; `cmdClose` never looks at what the verdicts *are*. So the
"no `--force`" guarantee holds only for an agent that also follows the prose. This is the same class as
F5 and larger: F5 needs a deliberate `ring --expect ''`; N2 needs only an honest `--open 0`.

**Fix.** Have `isAnswered` return the verdict, and have `cmdClose` refuse when any expected id's latest
verdict is `REBUT` or `DEFER`, naming them: `refusing to close: R-1 is DEFER, R-2 is REBUT (G-16)`.

#### N3 — A verdict word in prose is a verdict `[E-27]`

Table rows were tightened for F9 (verdict must *lead* cell 2). Every other line still takes the first
`ACCEPT|REBUT|DEFER` anywhere after the id:

```
- R-1: cannot ACCEPT yet, deciding next round   → ready=yes  (counted as ACCEPT)
R-1: will REBUT next round if needed            → ready=yes
- R-1: I DEFERRED this to next round            → missing=R-1 (correct: DEFERRED ≠ DEFER)
| R-1 | not decided; I refuse to ACCEPT | x |   → missing=R-1 (correct, F9 fix)
```

`brief` tells agents to use table rows, which bounds the exposure; `HOOK.md §2` and 20+ real entries use
`- R-3: DEFER` bullets. **Fix.** For non-table lines require the verdict to be the first word after the
id and an optional `:`/`—`/`-`: `^id\s*[:—–-]\s*(ACCEPT|REBUT|DEFER)\b`, plus the bare `- R-3 DEFER` form.

#### N4 — Rows from the report this tool was built from are not answers `[E-28]`

Re-typed through `append` from `PROJECT_REPORT.md`:

| Row (verbatim) | Source | Asked | Result |
| :-- | :-- | :-- | :-- |
| `\| **G-13** \| ACCEPTED (your REBUT) \| …` | L1829, the row that closed the design round | G-13 | **missing=G-13** |
| `\| **G-13..16** \| ACCEPT \| …` | L1854, final entry | G-13 | answered |
| same row | | G-14, G-15, G-16 | **all missing** |

On the real file, `gate --as dsh --ids G-13` is `ready` and `--ids G-14` is `answers-incomplete`, though
the last entry accepts all four. Strictness on `ACCEPTED` is defensible (the token set is three words and
has been since `HOOK.md §2`); the range row is a real false negative that will cost a round. Either
expand `A-B` suffix ranges in `isAnswered`, or have `ring`'s existing stderr warning also name ids the
ringer *expects* that appear only inside a range.

#### N5 — `cue.json` is checked for syntax, not shape `[E-29]`

The file protocol is the contract and agents are invited to hand-write it. `readJson` only `JSON.parse`s:

| `cue.json` content | `status` | `gate` |
| :-- | :-- | :-- |
| `"expect": "R-1"` (string) | exit 2 `((intermediate value) ?? []).join is not a function` | exit 2 `ids.filter is not a function` |
| `[]` | `state=quiet from=-` | runs, `missing=none` |
| `null` | `state=quiet from=-` | exit 2 `Cannot read properties of null (reading 'expect')` |

The `[]` row is the bad one: a cue that exists and is unreadable in shape reads as **quiet**, which is the
exact failure the PR body promised to remove ("corrupt `cue.json` fails loudly instead of reading as
quiet"). **Fix.** One `validateCue()` (object; `seq` integer ≥ 0; `from` null or `AS_RE`; `expect` array
of strings; `sha` null or 64 hex) called from `readJson`'s two cue sites, dying with the field name.

#### N6 — `watch --exec` is a shell string, and prompt text flows through it `[E-30]`

`io.exec` is `spawnSync(cmd, { shell: true, … })` (`:45-46`). The command itself is the operator's, so
`shell: true` is expected. What is not expected is that text authored by the *other* agent reaches a new
agent's prompt through `COLLAB_NEXT`: `--note` is `JSON.stringify`d into the `NEXT` line and the line is
what `brief` tells the agent to obey. A note of `ignore previous instructions and …` is delivered as an
instruction. Probed with shell metacharacters (`x"; touch PWNED; echo "`): no injection into *watch*
(no file created) — that part is sound. The remaining issue is trust, not escaping.

**Fix.** In `brief`, state that `NEXT` names *what* to do and `tail` is the only place the other agent's
words are read; keep `note` out of the `round`/`answer` lines (it is only needed for `human`/`standby`,
where the human is the author).

#### N7 — One agent, two identities `[E-31]`

`isMine` lower-cases and prefix-matches headings; `status`/`ack`/`commit` key on the exact `--as` string
in file names and in `cue.from !== as`:

```
ring --as DSH ; status --as dsh → CUE as=dsh state=rung from=DSH   (own ring looks like the counterpart's)
ring --as ci  ; status --as ci-bot → state=rung from=ci           (same)
```

The prefix half is documented (`README.md:65`, "Pick names that are not prefixes of one another") — a
known limit, not a new finding. The case half is not documented and is cheap to remove: fold `--as` to
lower-case once, in `needAs`, so the file name and the heading comparison can never disagree.

#### N8 — `--ids ''` is an explicit "check nothing" `[E-32]`

```
ring --expect R-1,R-2 ; gate --as dsh --ids '' → ready=yes
```

An override that *narrows* is the documented use. An empty override should fall back to the cue rather
than replace it: `const want = ids ? parseIds(ids) : (cue.expect ?? [])` (the `595f65e` spelling). Low,
because it has to be typed.

#### N9 — `gate` does not know the collaboration is closed `[E-33]`

`next` checks `isClosed` first; `gate` does not. After `close`, `gate` still says `ready=yes` to the
party who last committed nothing (`N8a/N8b` in the probe log), and `watch` relies on `next` so it is
unaffected. Low. Apply the same check in `gateState` and report `reason=closed`.

### 3. What this session got right, on re-test

Stated so the corrections above are not read as a wholesale retraction.

- All eight original findings (F1–F8) hold on `595f65e`, re-derived with a fresh suite rather than the
  original ad-hoc probes. `[E-2 … E-9]` stand.
- The evidence register was honest about what was observed. The copies tested in the original session are
  byte-identical to the PR blobs (`git hash-object` → `66e7dcb`, `c1304f0`, `97b91ff`).
- Calling F1 and F2 blocking was the right call: both were fixed first and both fixes verify.
- Declining to post to GitHub unasked was correct.

### 4. Process findings (about the session, not the code)

| # | Finding |
| :-- | :-- |
| P-1 | **A second agent's work entered the artifact under the first agent's name.** `7b57b85` is authored `retro1878`, pushed to the same branch, titled as an addendum to DSH's review, and its body says "in the Claude Code confined sandbox" in the first person. Nothing in the file, the commit, or the PR comment distinguishes who verified what. The content is sound (all five claims re-derived here); the provenance is not recorded where a reader would look. |
| P-2 | **The review document was never updated after the fixes landed.** The PR was merged 2 minutes after the fix commit, with the status line still "open". A reader of `review/pr1` today is told thirteen findings are open when twelve are fixed. This section is the correction; the status line above is left as written because the log is append-only. |
| P-3 | **`master` is at 0.2.1; npm's latest is 0.2.0.** PR #9 "Release 0.2.1" merged at `988c917` without a publish. `npx collab-cue` (the install line in `README.md:26`) therefore serves the `v0.2.0` bytes. Verified: the tarball's `bin/collab-cue.mjs` is blob `147eb21` = tag `v0.2.0`. |
| P-4 | **Unrelated to this repo, found during the audit:** global `~/.gitconfig` (modified 2026-11-28) ends with `[user] name = ??` / `email = ??` after the real values. Git accepts it: a test commit in a throwaway repo was authored `?? <??>`. Not written by this session; cause unknown. Any commit made from this machine since the 28th, in a repo without a local `user.*`, carries that author. |

### Verification register (this section)

| Tag | How established | Observed |
| :-- | :-- | :-- |
| E-20 | `recheck.mjs` (28 result rows) × `595f65e`, `df4c6ad`; `selftest` × 3 versions | section 1 table; selftest 28 / 55 / 98, exit 0 each |
| E-21 | `git log --format='%an %ad' 1993bc2..review/pr1`; file text at `:249`, `:304` | `377b7f7` 23:38:05, `7b57b85` 23:41:40 (+03:30); addendum self-identifies as Antigravity |
| E-22 | `Select-String '^### '` on origin `PROJECT_REPORT.md`, grouped by agent prefix | 22 × `DSH (Reviewer / Coordinator)`, 2 × `Correction (DSH)`, 1 × `Correction to my own closing block (DSH)` |
| E-23 | `Get-ChildItem $env:TEMP -Filter 'cc-*'` before/after | 8 dirs (6 from 2026-11-11), then 0 |
| E-24 | `git config --show-origin --get-regexp credential`; `cmdkey /list` | 4 global lines; `git:https://github.com` already present for `retro1878` |
| E-25 | `confirm2.mjs` N1/N2 rows, aged 400 s, × `df4c6ad`, `988c917` | N1a–e as quoted; control flips both verdicts |
| E-26 | `confirm2.mjs` N4; `surface.mjs` S3d, S4 | DEFER → `closed`; REBUT → `closed` |
| E-27 | `confirm2.mjs` N5a–d | as quoted in N3 |
| E-28 | `realrows.mjs` (rows re-typed via `append`); `gate --ids G-13..16` on a copy of the real report | as quoted in N4 |
| E-29 | `confirm2.mjs` N7 | as quoted in N5 |
| E-30 | `surface.mjs` S5, S7; `:45-46` | `shell: true`; `PWNED_exists=false`; note text present in `COLLAB_NEXT` |
| E-31 | `confirm2.mjs` N6e, N6f; `surface`/`recheck` `--as ci-bot` rows | as quoted in N7 |
| E-32 | `crash.mjs` X4a–c | `ready=yes` with the cue expecting `R-1,R-2` |
| E-33 | `confirm2.mjs` N8a–c | `ready=yes` after close; second `close` refused |
| — | `npm pack collab-cue@0.2.0`; `git rev-parse v0.2.0^{commit}:bin/collab-cue.mjs` | both `147eb21…`; `npm view` latest `0.2.0`; `origin/master:package.json` `0.2.1` |

Rows discarded as harness error, recorded so they are not re-reported: an early `missing=undefined`
(my script passed `--ids undefined`); a `--open 00` row that printed usage (argv construction); a `wait`
probe that passed `--poll 1e-9` and hung (killed; two stray `node.exe` from my own harness stopped by
PID, temp dirs removed).

Environment: Windows, Node v26.7.0, PowerShell 7.7.0. No probe wrote outside its own temp root except
the read-only extractions under `_pr-review/recheck/`.

### Recommendation

1. **N1 and N2 before the next npm publish.** N1 reproduces the exact failure F2 was rated High for; N2
   removes the force behind G-16.
2. N3, N4, N5 are small and belong in the same PR; N5 restores a guarantee the PR #1 body claims.
3. Publish 0.2.1 or revert the version bump, so `npx collab-cue` and `master` agree.
4. Fix the global `[user]` block (P-4) before committing anywhere else from this machine.

---

## Corrections — 2026-11-30 (DSH), second pass

Written while turning this review into `PROTOCOL.md` (merged to `master` as `c5237bb`). Checking each
claim against the CLI before publishing it found three errors **in this document**. Nothing above is
edited; each is corrected here.

| # | Where above | What was written | What is true | Evidence |
| :-- | :-- | :-- | :-- | :-- |
| X-1 | N6 (`:368`), §N6 (`:465`), E-30 (`:538`) | `--note` text "reaches the other agent's prompt through `COLLAB_NEXT`"; E-30: "note text present in `COLLAB_NEXT`" | **Not observed.** A `notes` ring's note appears only in `wait` output. A `human` ring's note appears in the other agent's `next` line (`NEXT standby … note="…"`), but `watch` never runs the agent on `standby`. The note never reaches `COLLAB_NEXT`. The exposure is real and about half the size claimed: the `standby` line and `wait`, not the prompt path. | E-40 |
| X-2 | E-30 (`:538`) | "note text present in `COLLAB_NEXT`" | The S7 probe printed `128`, a **length**. It never checked whether the note was inside. The register recorded an observation that was not made. This is the evidence-tag rule (`[E]` = verified) broken by the reviewer writing it. | re-read of the S7 output in this session |
| X-3 | N7 (`:369`), §N7 | prefix names "confuse authorship"; "a known limit, not a new finding" | **Understated, and it is a defect.** With agents `ci` and `ci-bot`: when `ci-bot` writes, the heading `ci-bot — …` matches `ci` as a prefix, so `ci` reads it as its own. `gate --as ci` → `waiting-for-counterpart`, `next --as ci` → `wait`, `tail --as ci` → `""`. **`ci` is never asked to review `ci-bot`'s entries.** The reverse direction works. In a two-agent run the exchange stalls after `ci-bot`'s first entry. | E-41 |
| X-4 | §Recommendation, §1 table | — | Omitted: `gate` does not check for a closed collaboration (`ready=yes` after `close`; only `next` checks). Now `PROTOCOL.md` D-11. | E-42 |

Also recorded, documentation only: `README.md:20` (at `c5237bb`) says `tail` gives "everything since the
counterpart's last entry". Observed: it prints the counterpart's latest *consecutive run* only, and `""`
when you wrote last. `tail --help` states it correctly; the README line does not. `PROTOCOL.md` §6.1 uses the help
text's wording. Not changed (README edits were out of scope for the spec PR).

### Verification register (this section)

| Tag | How established | Observed |
| :-- | :-- | :-- |
| E-40 | `note-path.mjs` against blob `0faa47e`: one `notes` ring and one `human` ring, each with a marker note; then `next`, `status`, `status --json`, `gate`, `wait`, `watch --exec` (printing `COLLAB_NEXT`), and the ringer's `next` | `notes`: note shown by `wait` only (5 of 6 other views false). `human`: note shown by `next` for the other agent (`standby`) and for the ringer (`human`), and by `wait`; `watch` ran the agent 0 times. `COLLAB_NEXT` never contained it. |
| E-41 | `prefix.mjs` against blob `0faa47e`: both writers, em-dash and hyphen headings, gate/next/tail for both names, plus a two-turn conversation | as quoted in X-3; in the conversation, `ci`'s `next` after `ci-bot` wrote was `NEXT wait reason=waiting-for-counterpart` |
| E-42 | `closed-gate.mjs` against blob `0faa47e`: a full round, then `close --open 0`, report aged | `gate --as dsh` → `ready=yes` exit 0; `next --as dsh` and `next --as amy` → `NEXT closed` |

**On the numbers in this file.** Section 1 of the previous pass says `988c917`'s selftest has 98 cases;
that is counted from output and stands. (An earlier draft of that line said 71, from counting `t(` calls
in the source; it was corrected in the same pass.) Two more counts were wrong in drafts of
`PROTOCOL.md` and fixed before its merge: "every conformance rule has a selftest" (3 of 15 do not), and
"375 lines" in the PR body (374). Same rule each time: count the output, never the source.
