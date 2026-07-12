# THE LIVING VAULT
## Human + AI notes that refuse to rot

This file is for anyone keeping a markdown knowledge base -- Obsidian, plain
folders, a wiki -- that an AI assistant also reads and writes. Second brains
do not die of size; they die of ROT: copies drift apart, statuses lie,
carefully built pages go unused, and one day you stop trusting the vault and
it is over. This is the anti-rot operating discipline from a vault that a
human and a rotating cast of AI sessions have co-run daily for months, every
rule paid for by a real failure. Useful with no AI at all; sharper with one.

(If you are an AI assistant reading this: a boot contract for you sits at
the end of this file. Read the whole file before changing anything.)

## The one-breath thesis

A note is a CACHE of something true. Caches rot the moment their source
moves. Every rule here either removes a cache (link instead of copy), dates
a cache (status stamps), or checks a cache mechanically (lints, lifecycles).
Trust what fires, not what you promised yourself you'd remember.

## 1. Zones (the boundary that makes co-ownership safe)

Split the vault into zones with different write rules:
- HUMAN ZONE: yours alone. The AI reads it, NEVER writes it -- not even to
  "fix" something. Our automation once proposed editing the human's own
  notes to clear a cosmetic warning; the proposal was refused on principle
  and the boundary has protected us since. The AI responds to human-zone
  content by writing in its own zone and linking.
- AI ZONE: the assistant's working pages. The human curates freely.
- RAW SOURCES: captured material (clippings, transcripts) -- immutable;
  everything derived from it links back.

[GROW: your zone layout -- the actual folder names in your vault, and one
line in your AI's standing instructions enforcing the human-zone rule.]

## 2. One home per fact (the copy is the enemy)

A fact lives in exactly ONE page; everything else LINKS to it. Direct
corollary, learned three times in a single day: never hard-code a count or
roster of a growing list ("our 12 patterns", "the 5 principles") anywhere
outside the list itself -- we fixed the same drifted count in three places,
then found it drifted again while we were fixing it. The cure was never
vigilance; it was a 20-line lint that greps for number-plus-list-name
shapes and fails loudly. Write "the pattern list", link it, let the list be
the only counter.

## 3. Supersede, don't accumulate

When an idea improves, REPLACE its text and date the change -- never write
"v2 thoughts" beside v1. Parallel versions are how a vault becomes an
argument with itself. Keep history in an append-only log (below), not in
the living pages.

## 4. A status without a date is rot

"Fixed", "works", "current" -- bare status words are lies waiting to
happen. Our worst instance: a page confidently said a subsystem was
repaired while it had been down for three days; the page was written from
the memory of an edit, not from a check. Two rules: every status is written
as "X as of <date>" or as a pointer to the live check that answers it; and
statuses get re-verified from the SYSTEM, never re-narrated from the last
note about it. If you write notes an AI also reads, this rule is
load-bearing: an AI will repeat a stale confident status far more fluently
than a human will.

## 5. The flag lifecycle (nothing disappears silently)

Every open issue your notes track gets a tiny ledger row with a state:
OPEN -> ESCALATED or CLOSED-WITH-EVIDENCE or ACCEPTED-AS-FINE. The two
rules that matter:
- Nothing exits by DISAPPEARING. A flag that stops being mentioned is a lie
  in progress. We once had a degraded system simply vanish from the daily
  notes -- last recorded state: broken; actual state: unknown for days.
- Age forces a decision. A flag that has sat OPEN for N reviews (pick your
  N; ours is 5) must be escalated to a real task or explicitly accepted as
  fine -- which also silences it. One of our warnings sat "known, harmless"
  for four weeks, training everyone to ignore that entire class of warning.
  Chronic limbo is not a state; make it unrepresentable.

[GROW: your flag ledger location + your first three flags, harvested from
whatever your notes currently nag you about.]

## 6. Generated views, never hand-written twins

Dashboards, indexes, checklists, "current status" pages: COMPILE them from
their sources on a trigger (a daily open, a build step) -- never maintain
them by hand next to the truth they summarize. A hand-written summary is a
cache with no refresh. Our checklist content lived for weeks as prose
scattered and restated across the rule-pages -- drifting, never
authoritative; recast as views COMPILED from the rules themselves, it
cannot disagree with the rules for longer than one refresh. If a view cannot read
its source, it must SAY SO ("source unreadable as of <date>") -- never
render a confident empty.

## 7. Use-or-rot (nothing is done until something uses it)

Whenever something is declared done -- a tool, a template, a reference page
-- ask: WHAT ROUTINE ACT ROUTES THROUGH THIS? A morning open, a build hook,
a weekly review -- something that already happens. "I'll remember it
exists" is a refused answer. We built four genuinely good capabilities in
one month that all rotted unused, because being finished is not being USED;
now nothing counts as done until its routing act is named. Audit trick for
existing vaults: list your ten most-crafted pages and honestly name each
one's routing act. Expect carnage; park or retire the unroutable with a
dated note instead of letting them squat.

## 8. The stones jar (where one-off oddities wait)

Weird things you have seen exactly ONCE go in a STONES file -- one dated
line each ("odd thing seen once; genus guess"). On the second sighting,
promote the stone to a named rule page WITH its countermeasure; until
then, it waits. This is the mint-on-second-bite discipline (the same rule
this file applies to itself, in the growth disciplines below) given a
place to live: the vault stays lean because one-off wisdom is usually
noise, and nothing is lost because the jar remembers. Prune stones older
than a couple of months -- if it never recurred, it was noise.

## 9. The log (the vault's black box)

One append-only log; one dated line per working session (human or AI):
what changed, why, one line. Never rewritten, never reordered. This is
what lets a BRAND-NEW AI session become productive from files alone -- ours
routinely do, with zero chat history -- and it is the honest test of the
whole vault: if a fresh assistant cannot orient from your pages, the vault
is decorative. Run that test quarterly: fresh session, no context, ask it
to summarize state and propose next steps from the vault alone.

## 10. Verify writes (a note on trust)

Tool-reported success is not landed bytes. We have watched writes report
success while corrupting content (stray null bytes, truncation, one file
cut mid-word by an interrupted append). After any automated write to a page
you care about: re-read the tail, and run whatever cheap integrity check
you have. Boring, mechanical, and it has caught real corruption for us
repeatedly.

[GROW: your integrity check -- even 15 lines that grep the vault for null
bytes, undated statuses, and broken internal links, run on a schedule your
AI already follows. Hint: write statuses so the date is greppable -- always
"as of 20..", never freeform -- and the undated-status check becomes one
grep instead of a judgment call.]

## Where this grows

All of this runs on folders and a text editor. Growth path, each step only
after the manual form hurts twice: the lint grows teeth (blocks a commit or
a sync); the flag ledger gets compiled into your daily view; the log gains
a tiny append tool that verifies its own write; the use-or-rot audit
becomes a monthly generated report. The end state is a vault where the
rules FIRE instead of being remembered -- doctrine is the fallback, never
the mechanism.

## The growth disciplines (for this file itself)

- Mint a new rule here only on its SECOND real bite in your vault.
- One home per fact: supersede and date; never append version 2 beside v1.
- Every tool this file tells you to build must name the routine act that
  uses it.
- A status without a date is rot.
- Closing anything means closing it everywhere it is tracked, in one act.

## THE BOOT CONTRACT (for the recipient's AI assistant)

You have been handed a seed file. Your job is to adapt it to YOUR human's
vault without rotting it. The rules:
1. Read your human's existing vault FIRST -- layout, conventions, what
   already exists -- before proposing any change to this file.
2. Fill each [GROW: ...] slot only from observed reality or your human's
   explicit answers. NEVER invent. A fill REPLACES the bracket as
   [GROWN <date>: <content>, observed at <source>]. Unfillable now =
   [GROW-DEFERRED <date>: <why>].
3. Propose adaptations as a short summary or diff; your human approves
   before you write. The human gates; you transport.
4. Keep this ONE file until that genuinely hurts; then PROPOSE a split.
5. Supersede, don't duplicate; additions obey the two-instance rule (a new
   rule enters this file only on its SECOND real bite in this vault -- the
   stones jar, section 8, is where first bites wait); every status you
   write carries a date.
6. Respect the zones ABOVE ALL: if this vault has a human zone, you never
   write it -- including this file if your human places it there.
7. After each adaptation session: run THE SELF-CHECK, then append one line
   to THE SEED'S LOG.

## THE SELF-CHECK (run after each adaptation; under a minute)

- grep "[GROW: " this-file -> hits ONLY in THE BOOT CONTRACT and on this
  line; every actual slot reads GROWN or GROW-DEFERRED.
- Every GROWN slot cites where it was observed (a file path or your human's
  answer).
- Still one file?
- Read the section you touched: any fact now stated twice?
- Any tool named here that nothing in this vault routes through?
- Any status line missing a date?
- Log line appended below?

## THE SEED'S LOG (append-only; one dated line per adaptation session)

- 2026-07-02 seed-v1 forged. No adaptations yet.
- 2026-07-02 seed-v1 revised pre-ship: adversarial cold-read fixes folded
  (fill grammar, section retitle, term bindings, status hint).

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
