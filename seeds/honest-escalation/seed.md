# THE HONEST ESCALATION
## Agent loops that route uncertainty instead of papering over it

This file is for anyone building an AI agent loop -- a planner, a pipeline,
anything that samples a model and acts on the output. The most dangerous
thing such a loop produces is not a wrong answer; it is a CONFIDENT BEST
GUESS where the confidence is not real. This is a working discipline for
making uncertainty ROUTE somewhere -- to a human, to a cheaper path, to a
recorded null -- instead of being papered over. Every rule was paid for in a
system that runs these loops daily. Useful with any stack; no framework
required.

(If you are an AI assistant reading this: a boot contract for you sits at
the end of this file. Read the whole file before changing anything.)

## The one-breath thesis

Design the loop so that "I am not sure" is a FIRST-CLASS OUTPUT with a
destination, not a failure state the loop hides. Everything below is one
mechanism for that: agreement tests that measure real convergence,
escalations that carry their evidence, checkers that earn authority, nulls
that get recorded, and trials that end in a decision either way.

## 1. Sample and agree on STRUCTURE, never wording

When you sample a model K times and look for agreement, compare STRUCTURE:
the shape of the plan, the fields present, the enum values chosen -- never
the prose. Two samples that say the same thing in different words agree;
two that produce different plans in similar words do not. Our planner
samples five times and requires a structural majority before anything
executes; prose similarity is explicitly ignored because models paraphrase
fluently even when they genuinely disagree.

[GROW: your agreement predicate -- for your loop's output shape, what
exactly must match across samples? Write it as a checkable rule, from your
real output schema.]

## 2. Escalation is a first-class output

When agreement fails, the loop does not pick the best guess and press on.
It ESCALATES: a structured item into a place a human actually looks, with
(a) the reason-class (no majority / parse failures / budget exhausted),
(b) its best candidate ATTACHED, and (c) the evidence. The day our planner
split five ways, it escalated with its strongest plan attached; the human
read it, REJECTED it, and rerouted the work through a simpler path. Every
joint of that arc -- detect, escalate, decide, reroute -- was the system
WORKING. An agent that never escalates is not confident; it is unsupervised.

[GROW: your escalation surface -- an inbox file, an issue label, a channel;
wherever your human already looks daily. Name it and the first three
reason-classes your loop will use.]

## 3. Bounded repair, then up

Self-repair is allowed and budgeted: N attempts (ours: two) at fixing a
malformed output, then the loop escalates with the attempts attached. Never
infinite self-fixing -- a loop that retries forever converts uncertainty
into spend, silently. The budget is a dial you tune, not a constant you
hardcode; write it down where the loop reads it.

## 4. The honest null (report when the fancy path was not needed)

If your loop has an expensive path (deep reasoning, multi-step synthesis)
and a cheap one (lookup, retrieval), test the cheap one FIRST and record
when it suffices. "The cheap path answered it" is a PASS for the system and
a data point about the expensive path -- not an embarrassment. We run a
control arm beside every ambitious capability test for exactly this reason:
without the boring control, "the fancy path succeeded" is unfalsifiable
against "anything would have succeeded."

## 5. Checkers earn the right to refuse

A new automated check -- a validator, a quality gate, a safety filter --
starts FLAG-ONLY: it marks what it would have blocked, and a human reviews
the flags. It gains blocking authority only after a measured
false-positive baseline says it deserves it. We learned this three ways in
one week: a claim-checker that flags before it withholds; a retry guard
whose default is refuse-and-ask rather than silently re-fire; a security
gate that lets low-stakes actions ride a weak check while high-stakes
actions wait for a strong one. Same rule each time: AUTHORITY IS GRANTED ON
EVIDENCE, and until then the human is the authority.

[GROW: your newest checker -- put it in flag-only mode today and name the
number of reviewed flags after which you will grant it blocking authority.]

## 6. When the incumbent fails the test, suspect the test

If you build a bar for a new component and your CURRENT, working component
ALSO fails it -- stop before "fixing" anything. Our synthetic floor for a
model swap failed the incumbent that serves production fine every day;
that pointed at floor miscalibration among several possible readings -- and
the honest move was a second run to calibrate the bar before ruling, not a
rush to fix what works. A test that fails everything is not strict; it is
uncalibrated until proven otherwise.

[GROW: your newest pass/fail bar -- run your CURRENT working component
through it once. If the incumbent fails, schedule the calibration run
before you trust the bar on anything new.]

## 7. Trials decide; dials tune; reverting is winning

When you A/B a component swap (a new model, a new prompt, a new path):
- PRIMARY metric: something ATTRIBUTABLE to the component under test.
- GUARDRAILS: your whole-system metrics, with wide bounds -- they inform,
  they do not decide (they measure everything at once, so they cannot
  attribute).
- BASELINE: from telemetry you already collect -- if you keep rolling
  numbers, the trailing week IS the baseline; start tomorrow.
- THE REVERT: always ONE act, tested before the trial starts.
- THE FINISH: the trial ends in a DECISION with the evidence attached --
  and a decided revert satisfies that completely. The trial wants DECIDED,
  not won. A reverted swap with its baseline on record is a success; a
  kept swap nobody measured is a time bomb.

[GROW: your next swap decision -- name the primary attributable metric, the
guardrails with bounds, and the one-act revert, before you flip anything.]

## Where this grows

All of this runs on plain files and discipline. Growth path, each step only
after the manual form hurts twice: reason-classes become an enum your
dashboard counts; the escalation surface gets a staleness rule (an item
nobody answered in N days escalates louder, not quieter); flag-only
checkers get their false-positive counters automated; trial evidence packs
get a template. The end state: uncertainty has plumbing, and the plumbing
has receipts.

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
loop without rotting it. The rules:
1. Read your human's existing context FIRST -- the loop's code, its output
   shapes, where escalations could land -- before proposing any change to
   this file.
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
6. Practice section 5 on yourself: when this file tells you to build a
   checker, your checker starts flag-only too.
7. After each adaptation session: run THE SELF-CHECK below, then append one
   line to THE SEED'S LOG.

## THE SELF-CHECK (run after each adaptation; under a minute)

- grep "[GROW: " this-file -> hits ONLY in THE BOOT CONTRACT and on this
  line; every actual slot reads GROWN or GROW-DEFERRED.
- Every GROWN slot cites where it was observed (a file path or your human's
  answer).
- Still one file?
- Read the section you touched: any fact now stated twice?
- Any tool named here that nothing in this loop routes through?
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
