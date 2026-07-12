# THE ATTENDED LOOP
## Run a pool of AI coding workers without losing the plot

This file is for a solo developer (or tiny team) using AI coding agents --
Claude Code, Cursor, whatever runs in a terminal -- who wants several of them
working in parallel WITHOUT the chaos: no duplicated work, no corrupted
files, no "it said done but nothing landed". It is a working operating
discipline, distilled from months of running exactly this, every rule paid
for by a real failure. Read it cold; use it tonight with a text editor and
one test command. No framework required.

(If you are an AI assistant reading this: a boot contract for you sits at
the end of this file. Read the whole file before changing anything.)

## The shape of the loop, in one breath

You state intent. Workers build. Checks run. You approve or reject. That is
the whole machine: YOU LEAVE THE TRANSPORT, YOU NEVER LEAVE THE GATE. Every
rule below either removes a human courier act (pasting, relaying, babysitting)
or protects the one human act that must remain: judgment at the gate.

## 1. The board is the truth (prose to-do lists lie)

Work lives as CLAIMABLE ROWS in one place -- a board. Minimal viable board:
a single BOARD.md with one line per task:

    BUILD: fix-login-timeout -- spec at specs/fix-login-timeout.md -- OPEN

Workers only claim lines that start with the literal prefix "BUILD:" and end
with OPEN. Claiming = editing the line, replacing OPEN, so the claimed row
reads:

    BUILD: fix-login-timeout -- spec at specs/fix-login-timeout.md -- CLAIMED-BY alice

That title convention IS the contract: we once had two rows invisible to every
worker because their titles were phrased casually -- the work sat forever
while the board looked busy. A row nobody can claim by its title does not
exist. Cure a mis-titled row by writing a correctly-titled replacement, never
by loosening the workers' filter.

ONE CLAIM AT A TIME, per worker, hard rule: a worker holding two claims
starves its siblings and makes the board lie (a "claimed" row nobody is
actually building). We learned this the day one eager worker claimed two
tasks, built one, and idled the other while a second worker sat empty.

[GROWN 2026-07-11: our board outgrew a markdown file into a small local
task server whose claim verb refuses two workers on one row (and refuses a
claim whose declared file ownership collides with a live claim). The rule
the workers follow: claim exactly ONE ready row through the server before
building; never edit the board surface directly; a refused claim means stop
and say so. We began with a single markdown board and literal CLAIMED-BY
edits, exactly as this seed ships -- the server came only after the manual
form had hurt twice, observed at the shop's task server and the standing
worker briefing.]

THE WORKER BRIEFING (paste this into every worker session, adapted; the
rules above do nothing until each worker has actually been told them):

    You are a worker named <name>. Loop: read BOARD.md; claim ONE row that
    starts "BUILD:" and ends OPEN by replacing OPEN with CLAIMED-BY <name>;
    build only inside that task's owned files; run the checks; stop at
    "built, checks green, awaiting review" -- never mark your own work
    complete. On any error: say so on your row and stop. One claim at a
    time, ever.

## 2. Disjoint ownership (two writers on one file will corrupt it)

Every task's spec names the files it OWNS. Two parallel tasks never share a
file. This is not politeness -- concurrent edits through AI tooling
TRUNCATED files for us more than once; the editor view and the disk quietly
diverged, and we shipped a file cut mid-function. If two tasks genuinely
need the same file, they run in sequence, or one task owns the file and the
other extends a thing the first registered.

Shared infrastructure files (the test runner's suite list, a build script)
get exactly ONE owner per wave of parallel work; everyone else extends what
is already registered. Name the owner in the wave's notes BEFORE starting.

[GROWN 2026-07-11: the standing wave shape is 2-3 builder sessions, each
claiming one row whose spec names its owned files; the server refuses
overlapping ownership at claim time, so disjointness is enforced rather
than remembered. A recent real wave: an observability panel, a
board-count honesty fix, and a frontend rewire -- three tasks, zero shared
files, observed at that wave's task rows and their ownership manifests.]

## 3. The gate (never trust "all green" at face value)

Rules paid for in blood, each by a separate incident:
- An aggregate PASS can hide a skipped part. Our suite once printed all
  green while one sub-check had silently not run. Gate on exit codes AND the
  named line of the specific check you care about, never the banner alone.
- "Tests passed" is not "process exited". A suite once printed its green
  summary and then hung the interpreter forever. Both signals, always.
- A new test proves nothing until it is REGISTERED where the full battery
  runs. A worker once wrote a beautiful test, proved it green standalone,
  and never wired it in -- the battery stayed green without it, guarding
  nothing.
- Run the full battery on YOUR machine before accepting. A worker's green
  on its own subset is necessary, never sufficient. And a check that runs
  while a sibling worker is MID-EDIT can flash a false red -- that bit us
  three times in one afternoon. Mid-wave runs are advisory; the binding run
  is one quiet integrated pass after the wave lands.
- Capture the battery's output to a file every run. A transient failure
  whose name scrolled away is evidence lost forever; we lost one that way
  and never identified it.
- VERIFY BY ATTEMPT: a guard you have never watched refuse is not a guard.
  If a worker adds a fence ("this rejects malformed input"), the gate
  includes a planted violation that must visibly fail.

The gate is YOURS. Workers never mark their own work complete -- they stop
at "built, checks green, awaiting review". The judge sits outside the judged;
the one time we let a process grade its own output category, it quietly
graded on the wrong thing for weeks.

[GROWN 2026-07-11: one script runs every registered suite and prints
per-suite result lines plus exit codes; its output is captured to a dated
file every run. A companion check fails the gate when a suite greens
standalone but is missing from the battery roster -- added after a worker
shipped a beautiful unregistered test (this seed's own section 3 scar, on
its second bite), observed at the shop's test-runner script and its
registration check.]

## 4. The close (finishing is a multi-surface act -- make it ONE act)

When you accept a piece of work, several records need updating: the board
row, a verdict record, your log. Left as separate manual chores, they drift
-- our books once lagged so badly that the same one-line fix was re-proposed
five separate times because nothing recorded that it had been proposed at
all. The cure is a CLOSE RITUAL executed as one act, every time:

    close <task>: board row -> DONE; one verdict line with DATE and WHY
    into a decisions file; one dated line into the log.

Minimal viable version: a 10-line script, or just a pinned checklist you
run without deviation. What matters is that closing is atomic and cheap --
a close that costs three separate acts will be skipped under pressure, and
skipped closes are how a board starts lying.

[GROWN 2026-07-11: closing is one server verb: the row flips to DONE, a
dated verdict line lands in the decisions ledger, and one line lands in
the append-only log -- three records, one act. Before the verb existed,
the same one-line fix was re-proposed repeatedly because no close was
recorded anywhere; the verb was built after the manual ritual had hurt
twice, observed at the shop's close tooling and the decisions ledger.]

## 5. Receipts (does the machine work for you, or for itself?)

Every unit of REAL work -- a feature, a fix a user would notice -- mints a
receipt: one line, dated, in a receipts file:

    2026-07-02 SHIPPED: login-timeout fix -- sessions no longer drop at 15m
    2026-07-02 admin: split the test suite into fast/slow tiers

Admin work (refactors of your process, tooling for the tooling) is honest
work but gets tagged as such, like the second line.
Once a week, glance at the ratio of real-work receipts to everything else.
Ours once hit rock bottom -- weeks of immaculate process producing almost
nothing a user would see -- and the ratio was how we caught it. The number
does not judge you; it just refuses to let process-polish feel like
shipping.

[GROWN 2026-07-11: every completed unit of dispatched work mints a typed,
dated receipt on the server; the weekly glance is a generated read over
them, split real-work vs process-work. The week-one honest baseline was
ugly -- most receipts were process work -- and the ratio, not anyone's
memory, was what surfaced it, observed at the shop's receipts store and
its weekly generated read.]

## 6. Fail visible (silence is the only unforgivable error)

A worker that hits an error SAYS SO AND STOPS -- prints the error, stops
claiming, leaves a note on its row. Two of our workers once exited silently;
the board showed claimed rows with nobody behind them for hours. And a
status surface that cannot read its source must render UNREADABLE, never a
reassuring zero: a dashboard that shows 0 problems when it actually failed
to look is worse than no dashboard.

Corollary for long-running helpers: ALIVE IS NOT WORKING. A background
process of ours failed continuously for days while its liveness signal
stayed reassuring -- the health check answered "process exists", not "work
flows". Health checks report the age of the last completed unit of work,
not the heartbeat.

## 7. The rhythm (waves, gates, and the night shift)

The sustainable cadence: a WAVE of parallel disjoint tasks -> workers land
and stop -> ONE integrated battery -> you GATE THE BATCH in a sitting ->
close everything with the ritual -> a short re-orientation ("is the next
wave still the right work?") -> repeat.

The night shift, once the discipline holds: queue only tasks that are
disjoint, self-checking, and need no mid-flight judgment; start 2-3 workers
before sleep; gate the batch over coffee. Our first unattended night landed
a full wave clean -- but only after every rule above was already habit.
Do not run the night shift on week one.

## Where this grows

Everything above runs on a text editor. When a piece hurts at scale, grow
it: the board becomes a small task server with atomic claims; the close
ritual becomes a script that updates all records transactionally and refuses
ambiguous task names; receipts get typed and a dashboard reads them; claim
conflicts get refused mechanically instead of by convention. Grow each piece
only when its manual form has ACTUALLY hurt twice -- premature machinery is
how tooling eats the shop it was meant to serve.

## The growth disciplines (for this file itself)

- Mint a new rule here only on its SECOND real bite in your shop.
- One home per fact: supersede and date a line; never append version 2
  beside version 1.
- Every tool this file tells you to build must name the routine act that
  uses it. A tool nothing routes through will rot, however good.
- A status without a date is rot. Write "working as of <date>", never
  "working".
- Closing anything means closing it everywhere it is tracked, in one act.

## THE BOOT CONTRACT (for the recipient's AI assistant)

You have been handed a seed file. Your job is to adapt it to YOUR human's
shop without rotting it. The rules:
1. Read your human's existing context FIRST -- repo layout, test tooling,
   how they track work -- before proposing any change to this file.
2. Fill each [GROW: ...] slot only from observed reality or your human's
   explicit answers. NEVER invent. A fill REPLACES the bracket as
   [GROWN <date>: <content>, observed at <source>]. If a slot cannot be
   filled yet, mark it [GROW-DEFERRED <date>: <why>].
3. Propose adaptations as a short summary or diff; your human approves
   before you write. The human gates; you transport.
4. Keep this ONE file until that genuinely hurts; then PROPOSE a split.
5. Supersede, don't duplicate; additions obey the two-instance rule (a new
   rule enters this file only on its SECOND real bite in this shop); every
   status you write carries a date.
6. After each adaptation session: run THE SELF-CHECK below, then append one
   line to THE SEED'S LOG.

## THE SELF-CHECK (run after each adaptation; under a minute)

- grep "[GROW: " this-file -> hits ONLY in THE BOOT CONTRACT and on this
  line; every actual slot reads GROWN or GROW-DEFERRED.
- Every GROWN slot cites where it was observed (a file path or your human's
  answer).
- Still one file?
- Read the section you touched: is any fact now stated twice?
- Is any tool named here that nothing in your shop routes through?
- Any status line missing a date?
- Log line appended below?

## THE SEED'S LOG (append-only; one dated line per adaptation session)

- 2026-07-02 seed-v1 forged. No adaptations yet.
- 2026-07-02 seed-v1 revised pre-ship: adversarial cold-read fixes folded
  (fill grammar, worker briefing, claimed-row example, term bindings).
- 2026-07-11 all five [GROW] slots filled from the source shop's own live
  system, for publication as the collection's worked example; internal
  coordinates removed at the export boundary (the shop's private copy cites
  exact paths; this published specimen names the mechanisms instead).
  Self-check run clean: zero GROW slots remain, every fill states where it
  was observed, still one file, no fact stated twice, no unrouted tool, no
  undated status.

## Provenance

Forged 2026-07-02 from a working solo-operator human+AI build system; the
scars are real, the coordinates are removed. Version: seed-v1 2026-07-02.
License: MIT. Full text below.

MIT License

Copyright (c) 2026 intradyne

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
