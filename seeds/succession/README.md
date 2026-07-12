# THE SUCCESSION DISCIPLINE -- start here

One file of operating discipline for keeping a human+AI project alive across
sessions -- fresh starts, model swaps, total context loss. The discipline lives
in `seed.md`. This README is only the front door.

## Is this for you?

Yes, if any project you run with an AI assistant outlives a single session --
which is all of them, because every context window ends. If a new session means
re-explaining everything, if your handoff notes drift into folklore, or if a
model has ever been degraded or retired out from under you mid-task, this is the
discipline that makes the NEXT session as capable as the last. Any assistant, any
stack; plain markdown is enough.

## What a "seed" is (one minute)

`seed.md` is not an article; it is a LIVING FILE you plant in your own project
and grow there:

- Every rule was paid for by a real failure in a system that ran more than a
  dozen AI successions in five weeks. The war stories are true; identifying
  details are removed.
- The bracketed `[GROW: ...]` slots are INTENTIONAL BLANKS -- your handoff page,
  your boot test, your live sources belong there. Your AI fills them FROM YOUR
  PROJECT, never from imagination; each fill is dated and cites where it was
  observed.
- The seed ends with a BOOT CONTRACT for the adapting AI, a SELF-CHECK, and an
  append-only LOG. Note boot-contract rule 6: the seed is self-demonstrating --
  the AI adapting it IS a successor, and it boots from your files before asking
  what they already answer.

## Use it in ten minutes (with an AI assistant -- the intended path)

1. Copy `seed.md` into your project (wherever your AI reads).
2. Paste this to your AI assistant, verbatim:

       Read seed.md top to bottom, including THE BOOT CONTRACT at the end, and
       follow that contract exactly. Then: read this project first -- how a new
       session starts today, what notes exist -- and propose fills for each
       [GROW: ...] slot from what you actually observe, as a diff for my
       approval. Do not invent anything. Then draft the skeleton of a handoff
       page (section 1) from what you can already see.

3. Review the proposed fills and the draft handoff page. Approve, or correct.
4. Do the smallest real thing first: write the handoff page (section 1) and run
   ONE boot test (section 2) -- start a fresh session and let it work from the
   files alone. Every gap it hits is your next fix.

What done looks like: searching the file for `[GROW: ` finds nothing -- only
`[GROWN <date>: ...]` fills -- and a fresh session can boot from your files and
start work without anyone re-explaining the project.

## Use it without an AI assistant

The three cheapest rules, by hand:

1. THE HANDOFF PAGE (section 1): one page that boots a fresh session -- who you
   are, what to read first, a dated state snapshot, the hard constraints, and a
   one-line-per-handoff lineage.
2. BOOT FROM FILES, AND GRADE IT (section 2): make the next session start from
   the files alone; every gap it hits is a finding to fix, never a reason to
   paste history.
3. SNAPSHOTS THAT DISTRUST THEMSELVES (section 3): every status carries a date
   and a "query the live sources to refresh" header -- an AI repeats a stale
   confident status more fluently than any human.

## What is in this folder

- `seed.md` -- the artifact. Self-contained by design: if you received only that
  one file, you have everything, including the license.
- `README.md` -- this front door.

License: MIT -- see the [LICENSE](../../LICENSE) at the collection root; the full
text is also embedded at the foot of `seed.md`.

Companion seeds in this collection (each self-contained; none required):

- [attended-loop](../attended-loop/) -- run a pool of AI coding agents in parallel
- [living-vault](../living-vault/) -- a knowledge base that resists rot
- [honest-escalation](../honest-escalation/) -- agent loops that route uncertainty
- [wiring-beats-greenfield](../wiring-beats-greenfield/) -- inventory-first for AI backlogs

The [collection README](../../README.md) maps the whole thing.
