# WIRING BEATS GREENFIELD
## The inventory-first discipline for AI-generated backlogs

This file is for anyone whose AI produces designs, adoption proposals, or
backlog items -- which, if you use AI coding agents seriously, is now you.
AI has made DESIGNING nearly free, so backlogs fill with build-new rows
faster than trees change. The failure mode this discipline kills: building
a thing that already exists in your own codebase under another name. In one
recent week of ours, FIVE of eight design passes discovered
already-built-and-idle machinery where the backlog said "build". The
discipline is small, and it pays every single week. No framework required.

(If you are an AI assistant reading this: a boot contract for you sits at
the end of this file. Read the whole file before changing anything.)

## The one-breath thesis

Before anything is built, someone diffs the ask against what already runs.
The verdict vocabulary has three words, not one: BUILD, FOLD-INTO-EXISTING,
DROP-WITH-RECEIPT. Most healthy weeks contain more folds and drops than
builds -- and the receipts are worth as much as the code.

## 1. Rows rot: re-diff before you build

A backlog row written from research is a snapshot of the tree AS OF ITS
WRITING. Trees move; rows do not. Our sharpest case: a row said "build
rank-fusion; it closes a scoring bug" -- read against the live tree, the
bug was already CLOSED and the mechanism already existed TWICE, at two
different layers, tested and shipped. The row was not wrong when written;
it had rotted. RULE: any row older than about a week gets a claim-time
re-diff -- the builder's first act is verifying the row's premise against
the live tree, and "the premise no longer holds" is a valuable return, not
a wasted claim.

[GROW: your re-diff step -- one line in whatever instructions your builders
follow: "before building, verify the task's premise against the current
code; if stale, report that instead of building".]

## 2. The three-verdict triage (run it on every adoption/design row)

- BUILD: the gap is real and nothing close exists. Fine -- build it, but
  name the seam it EXTENDS, its first consumer, and its kill condition
  (below) before code.
- FOLD-INTO-EXISTING: the substance exists; the ask becomes a wiring job or
  one clause amended into an existing effort. Our best specimen: a
  statistics engine, fully built and tested, sitting UNWIRED next to the
  gate that needed it -- the "build" was three lines of wiring. Folds are
  the highest-value verdict: all the leverage, none of the new surface.
- DROP-WITH-RECEIPT: the thing already runs under different names. Write
  the receipt -- a small table mapping each asked-for piece to where it
  already lives -- and close the row PERMANENTLY. Without the receipt, the
  same idea re-enters the backlog in six months wearing new words; the
  receipt is what makes a drop stick.

[GROW: your drop-receipt home -- a decisions file, closed-issue comments,
wherever verdicts already live in your shop. Run the triage on your three
oldest open design rows this week and file the receipts.]

## 3. Map synonyms onto what you have; never mint a parallel term

When adopting an idea from outside (a paper, a tool, a blog pattern), map
its vocabulary onto your existing primitives BEFORE adding anything. Ours:
an imported design wanted "succeeded_by" and "evolved_into" relationship
types -- we already had a supersedes edge and a derived-from edge, the same
facts under our names; adopting the synonyms would have minted two names
for each fact, and synonyms ROT (they drift apart the day someone updates
one and not the other). The genuinely-missing pieces turned
out to be two small additions, not a vocabulary.

## 4. Lint-first, die-small (capabilities earn their growth)

When you do build something new, give it its CHEAPEST REAL CONSUMER first
-- a lint line, a report row, a check that visibly fires -- and fence the
bigger version on observed use. Ours: a new relationship type got a small
lint rule (a few dozen lines) as its first consumer, with the expensive
retrieval integration explicitly fenced on "people actually write these in
the next month." If nobody does, the big rung never gets built and the
feature dies small and cheap. Premature machinery is how tooling eats the
shop.

## 5. Extend, never parallel-home

New capability extends an existing seam -- the same config file, the same
test battery, the same dashboard -- rather than getting its own parallel
world. A parallel home is a second thing to keep in sync forever, and sync
is exactly what rots. The question at design time: "which EXISTING thing
does this extend?" If the answer is "none, it needs its own everything,"
treat that as a smell, not a feature.

## 6. The use question, asked at design time

Before a design is accepted: WHAT ROUTINE ACT ROUTES THROUGH THIS ONCE IT
EXISTS? A morning open, a build step, a check that runs anyway. "People
will use it when they need it" predicts rot. Two scars of the same genus:
four genuinely good capabilities all sat unused after shipping, because
finished is not USED; and later -- after we thought we had learned -- a new
sensor was caught at review landing UNREAD, missing only the single line
that would feed it to a consumer. Now the question is asked at the design
gate, and "the human will remember it exists" is a refused answer.

## 7. The unlock ledger (built-and-waiting is a state to track)

Sometimes the wiring blocker is a prerequisite: "X activates when Y lands."
If that condition lives in a code comment or a doc sentence, it will not
fire -- ours sat for three weeks: a capability fully deployed and healthy
while its consumer refused it, because the unlock condition was prose
nobody re-read. RULE: an unlock condition is a TRACKED ITEM (a task with
its prerequisite named), never a comment. When the prerequisite lands, the
tracker -- not a memory -- surfaces the wiring job.

[GROW: your unlock ledger -- grep your tree for deferral phrasings ("when
X lands", "once we have", "TODO after", or whatever your shop actually
writes) and convert the top three hits into tracked items with their
prerequisites named.]

## Where this grows

Start manual: the triage is a habit, the receipts are a file, the re-diff
is one line in your builder instructions. Growth, each step after the
manual form hurts twice: the inventory map (where built-but-idle things
hide in your shop: feature flags, utils folders, dead branches) becomes a
generated report; the unlock ledger gets a mechanical check; the triage
verdict becomes a required field on design rows. The end state is a shop
where the default answer to "should we build it?" is a diff, not an
opinion.

## The growth disciplines (for this file itself)

- Mint a new rule here only on its SECOND real bite in your shop.
- One home per fact: supersede and date a line; never append version 2
  beside version 1.
- Every tool this file tells you to build must name the routine act that
  uses it.
- A status without a date is rot.
- Closing anything means closing it everywhere it is tracked, in one act.

## THE BOOT CONTRACT (for the recipient's AI assistant)

You have been handed a seed file. Your job is to adapt it to YOUR human's
shop without rotting it. The rules:
1. Read your human's existing context FIRST -- the repo, the backlog, where
   verdicts get recorded -- before proposing any change to this file.
2. Fill each [GROW: ...] slot only from observed reality or your human's
   explicit answers. NEVER invent. A fill REPLACES the bracket as
   [GROWN <date>: <content>, observed at <source>]. Unfillable now =
   [GROW-DEFERRED <date>: <why>].
3. Propose adaptations as a short summary or diff; your human approves
   before you write. The human gates; you transport.
4. Keep this ONE file until that genuinely hurts; then PROPOSE a split.
5. Supersede, don't duplicate; additions obey the two-instance rule (a new
   rule enters this file only on its SECOND real bite in this shop); every
   status you write carries a date.
6. Practice section 1 on yourself: before proposing any addition to this
   file, diff it against what the file already says.
7. After each adaptation session: run THE SELF-CHECK below, then append one
   line to THE SEED'S LOG.

## THE SELF-CHECK (run after each adaptation; under a minute)

- grep "[GROW: " this-file -> hits ONLY in THE BOOT CONTRACT and on this
  line; every actual slot reads GROWN or GROW-DEFERRED.
- Every GROWN slot cites where it was observed (a file path or your human's
  answer).
- Still one file?
- Read the section you touched: any fact now stated twice?
- Any tool named here that nothing in this shop routes through?
- Any status line missing a date?
- Log line appended below?

## THE SEED'S LOG (append-only; one dated line per adaptation session)

- 2026-07-02 seed-v1 forged. No adaptations yet.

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
