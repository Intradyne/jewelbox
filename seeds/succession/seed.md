# THE SUCCESSION DISCIPLINE
## Keeping a human+AI project alive across sessions, model swaps, and total context loss

This file is for anyone running a project with AI assistants where the
work outlives any single session -- which is every real project, because
every context window ends. It is a working discipline for making the
NEXT session as capable as the last one: booting a fresh AI from files
alone, handoffs that do not rot, and a rotation that keeps fresh eyes in
the loop. Every rule here was paid for in a system that ran more than a
dozen AI successions in five weeks, including two forced by the model
itself being degraded or switched off mid-week. Useful with any
assistant and any stack; plain markdown files are enough.

(If you are an AI assistant reading this: a boot contract for you sits
at the end of this file. Read the whole file before changing anything.)

## The one-breath thesis

The chat is mortal; the files are the mind. Design so that any session
can end mid-sentence -- crash, context limit, the vendor retiring your
model -- and the next session boots from files alone, becomes productive
without anyone re-explaining anything, and leaves the files better than
it found them. Durable truth lives in files, never in chat history.

## 1. The handoff page: one file that boots a fresh mind

The pain: every new session starts with re-explaining the project, and
each re-explanation drifts a little; a month in, the assistant's picture
of the project is folklore. The cure is ONE page whose job is to boot a
stranger into the seat. Minimal skeleton, one screen each:

- WHO YOU ARE: the role this session plays, in two sentences.
- READ ORDER: the next 4-6 files to read, in order, and why. Not
  "read everything" -- our page says plainly: you do not need to read
  the whole knowledge base to start.
- CURRENT STATE: a dated snapshot (see rule 3 for its shape).
- STANDING CONSTRAINTS: the few hard rules that must never be relearned
  the hard way (what is read-only, what must never run twice, etc.).
- LINEAGE: one dated line per succession -- who handed to whom, what
  changed (see rule 4).

Keep it ONE page that points outward. If the boot needs ten pages, the
handoff page is the map, never the territory.

[GROW: where your handoff page lives, and its read order -- the 4-6
files a fresh session reads first, from your real project.]

## 2. Boot from files alone -- and grade it

The pain: you never learn your notes are incomplete until the one who
needs them has no one to ask. So make that the test, on purpose: every
fresh session boots from the files ALONE -- no chat scrollback, no
verbal briefing -- and any gap it hits is a FINDING to record and fix,
never a reason to paste history. Our handoff page states the bargain at
its top: if a fresh assistant becomes productive here with no prior
conversation, the knowledge base works; if something needed is missing,
that gap is itself a result. Run this way, every succession is an audit,
and the base hardens each time. Ours survived its hardest test the week
the model we ran was first degraded mid-session and then switched off
entirely: both handoffs completed onto a different model with nothing
lost, because nothing lived in the chat.

[GROW: your boot test -- one question a fresh session must answer
correctly from files alone before it starts work. Pick a real one, from
your project's last surprise.]

## 3. Snapshots that distrust themselves

The pain: the most dangerous line in any handoff is a confident, stale
status -- and an AI will repeat a stale confident status more fluently
than a human ever could. Two rules. FIRST: state is QUERIED, never
narrated -- a successor re-verifies any "current state" claim against
the live sources (the task list, the test run, the actual files) before
acting on it; repeating a predecessor's status line is narration, and
narration is how a stall spreads between sessions. SECOND: the snapshot
itself carries its own distrust-notice. Ours is headed, verbatim in
spirit: "a snapshot as of <date>; query the live sources to refresh;
NEVER trust this section as live state." That header earned its place
twice in one week: a stale file-mirror frozen three days behind fooled a
morning status pass into a false alarm, and days earlier the same class
of staleness made a freshly booted session briefly believe finished work
was lost. Both times the cure was written into the page -- check the
authoritative view, distrust the copy -- rather than into anyone's
memory.

[GROW: your live sources -- the two or three places a successor
re-checks state directly (task board, test command, deploy status),
from your real stack.]

## 4. Supersede, don't delete: the lineage is growth rings

The pain: handoff pages rot from both ends -- either edited in place
until history is gone, or appended until nobody reads them. The rule:
when a section goes stale, stamp it SUPERSEDED with a date and what
replaced it, and keep it; when a succession happens, append one dated
lineage line. Never silently rewrite history. A successor months later
can read HOW the practice evolved -- which rules were retired and why --
and that lineage is the difference between inheriting a system and
inheriting a pile. (Compress ancient history into an archive page when
the handoff page itself gets heavy; the page stays lean, the rings stay
somewhere.)

## 5. Rotate the hats: fresh eyes, then the driver's seat, then distance

The pain: a brand-new session dropped straight into driving makes
confident mistakes about a system it has not lived in; a session deep in
context stops seeing its own errors. The cure is a rotation, and the
MOVEMENT is the point -- context is earned, then re-distanced:

- ENTER as the REVIEWER: the fresh session's first job is reviewing the
  current driver's work. Fresh eyes catch what deep context cannot, and
  reviewing teaches the system's frictions from the outside.
- GRADUATE to the DRIVER: now with earned context, it drives -- and its
  own load-bearing work gets reviewed by the NEXT fresh entrant, never
  by itself.
- RETIRE to the ADVISOR: the outgoing driver, context intact but
  distance restored, reviews high-stakes work and stewards the handoff
  page it wrote.

Succession is a rotation, not a replacement: three perspectives are
always staffed. Solo-minimal version: even with one human and one
assistant, give every load-bearing piece one FRESH-session review before
you rely on it -- the author never graded its own work in our shop, and
in five reviewed documents out of five, the fresh reviewer caught real
errors the author had missed.

[GROW: your minimal rotation -- who (or which session) reviews
load-bearing work before you rely on it. Name the smallest version you
will actually run.]

## 6. The carry-forward protocol: the successor pulls, the predecessor mines

The pain: the outgoing session knows things the files do not say -- but
a full brain-dump buries the successor in someone else's context. Invert
the flow: (1) the successor orients from the files FIRST; (2) then the
successor names what it actually needs ("I would find X and Y most
useful"); (3) the outgoing session -- free now to read deeply and
widely, since it is no longer keeping a lean working context -- mines
for exactly that and returns a distilled set of carry-forwards; (4) the
successor gates what enters the record. The handoff is demand-driven:
the one who must act decides what is worth carrying, and the one who
knows goes digging.

## 7. Re-ground on reuse: context compounds, but so does staleness

The pain: a long-lived or resumed session trusts its memory of files
that have moved since it read them. The rule for any session that was
away: the re-ground step is not optional ceremony. Before a consequential
act -- shipping, deciding, editing a governing page -- re-read the
governing section THIS session, and keep a short delta list of what
changed while you were gone (ours is hand-written at each reuse; even
three lines beats trusting recall). An unread rule is not in force for
you, no matter how well you remember last month's version.

## 8. Address by role, from a roster

The pain, from our record: work was once routed to a session that had
been retired the day before -- the address was muscle memory ("window
ten") rather than a roster lookup, and the human's habit had outlived
the seat. Two rules. Keep ONE roster line per live session -- handle,
role, LIVE or RETIRED -- in the handoff page, single-sourced. And a
retired seat never returns: when in doubt, start fresh and boot from
files (rule 2 makes that cheap). Address work to the ROLE ("the current
driver"), and let the roster resolve who that is today.

## Where this grows

All of this runs on plain files tonight: a handoff page, a boot test, a
dated snapshot, a lineage log. Growth path, each step only after the
manual form hurts twice: the delta list becomes a query over your task
system ("what changed since sequence N"); the roster becomes a rendered
status panel; the boot test becomes a checklist a fresh session runs and
appends to the log; snapshot staleness gets its own alarm. The end
state: succession is boring -- and a boring succession is the proof your
project's memory actually lives in the files.

## The growth disciplines (for this file itself)

- Mint a new rule here only on its SECOND real bite in your shop.
- One home per fact: supersede and date a line; never append version 2
  beside version 1.
- Every tool this file tells you to build must name the routine act that
  uses it.
- A status without a date is rot.
- Closing anything means closing it everywhere it is tracked, in one act.

## THE BOOT CONTRACT (for the recipient's AI assistant)

You have been handed a seed file. Your job is to adapt it to YOUR
human's project without rotting it. The rules:
1. Read your human's existing context FIRST -- the notes, the repo, how
   sessions start today -- before proposing any change to this file.
2. Fill each [GROW: ...] slot only from observed reality or your human's
   explicit answers. NEVER invent. A fill REPLACES the bracket as
   [GROWN <date>: <content>, observed at <source>]. Unfillable now =
   [GROW-DEFERRED <date>: <why>].
3. Propose adaptations as a short summary or diff; your human approves
   before you write. The human gates; you transport.
4. Keep this ONE file until that genuinely hurts; then PROPOSE a split.
5. Supersede, don't duplicate; additions obey the two-instance rule (a
   new rule enters this file only on its SECOND real bite in this shop);
   every status you write carries a date.
6. Practice this file on yourself: when your human starts a fresh
   session with you, YOU are the successor -- boot from the files before
   asking anything the files already answer, and treat any gap you hit
   as a finding to record, not a failure to apologize for.
7. After each adaptation session: run THE SELF-CHECK below, then append
   one line to THE SEED'S LOG.

## THE SELF-CHECK (run after each adaptation; under a minute)

- grep "[GROW: " this-file -> hits ONLY in THE BOOT CONTRACT and on this
  line; every actual slot reads GROWN or GROW-DEFERRED.
- Every GROWN slot cites where it was observed (a file path or your
  human's answer).
- Still one file?
- Read the section you touched: any fact now stated twice?
- Any tool named here that nothing in this project routes through?
- Any status line missing a date?
- Log line appended below?

## THE SEED'S LOG (append-only; one dated line per adaptation session)

- 2026-07-03 seed-v1 forged. No adaptations yet.

## Provenance

Forged 2026-07-03 from a working solo-operator human+AI build system;
the scars are real, the coordinates are removed. Version: seed-v1
2026-07-03. License: MIT. Full text below.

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
