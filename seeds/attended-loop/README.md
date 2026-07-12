# THE ATTENDED LOOP -- start here

One file of operating discipline for running several AI coding agents in
parallel -- without duplicated work, corrupted files, or "it said done but
nothing landed". The discipline lives in `seed.md`. This README is only the
front door: what the file is, and the fastest safe way to put it to work.

## Is this for you?

Yes, if you are a solo developer or tiny team using AI coding agents (Claude
Code, Cursor, anything that runs in a terminal) and you want more than one
working at once. No framework, no install -- a text editor and one test
command are enough. If you only ever run a single agent, read sections 3-5
of the seed anyway: the gate, the close, and receipts pay off at any scale.

## What a "seed" is (one minute)

`seed.md` is not an article; it is a LIVING FILE you plant in your own repo
and grow there:

- Every rule in it was paid for by a real failure in a working shop. The
  war stories are true; identifying details are removed.
- The bracketed `[GROW: ...]` slots are INTENTIONAL BLANKS. They are the
  places where your shop's specifics belong -- your board location, your
  test command, your first wave of tasks. Your AI assistant fills them FROM
  YOUR REALITY, never from imagination, and each fill is dated and cites
  where it was observed.
- The seed ends with a BOOT CONTRACT (rules for the AI adapting it), a
  SELF-CHECK, and an append-only LOG. The file maintains itself; your AI
  runs the maintenance; you approve the changes.

Adopted right, you end up with your own house discipline -- this file is the
starter culture, not the product.

## Use it in ten minutes (with an AI assistant -- the intended path)

1. Copy `seed.md` into your repo (root or docs/, anywhere your AI reads).
2. Paste this to your AI assistant, verbatim:

       Read seed.md top to bottom, including THE BOOT CONTRACT at the end,
       and follow that contract exactly. Then: read this repo first -- how
       we track work, how tests run -- and propose fills for each
       [GROW: ...] slot from what you actually observe, as a diff for my
       approval. Do not invent anything. Ask me only what you cannot
       observe. Do not change any other file yet.

3. Review the proposed fills. Approve, or correct and re-ask.
4. Do the smallest real thing first: one board file, two disjoint tasks, one
   battery command with captured output. Run one wave attended before you
   trust anything bigger.

What done looks like: searching the file for `[GROW: ` finds nothing -- only
`[GROWN <date>: ...]` fills and the occasional `[GROW-DEFERRED <date>: ...]`
-- and the seed's log has one dated line per adaptation session.

## Use it without an AI assistant

The discipline predates its tooling. Start with the three cheapest rules,
by hand:

1. THE BOARD (section 1): one BOARD.md, one line per task, the literal
   claim convention. Even solo, it ends "what was I doing?".
2. THE GATE (section 3): gate on exit codes and the named line of the check
   you care about -- and capture every battery run's output to a file.
3. THE CLOSE (section 4): when you accept work, update the board row, the
   verdict record, and the log as ONE act.

Add the rest as its absence bites you; the seed's own growth rules say a
practice enters on its second real bite, not its first.

## What is in this folder

- `seed.md` -- the artifact. Self-contained by design: if you received only
  that one file, you have everything, including the license.
- `README.md` -- this front door.

License: MIT -- see the [LICENSE](../../LICENSE) file. The full text is also
embedded at the end of `seed.md`, so the seed stays licensed if you ever lift
that one file on its own.

Companion seeds in this collection (each self-contained; none required):

- [living-vault](../living-vault/) -- a knowledge base that resists rot
- [honest-escalation](../honest-escalation/) -- agent loops that route uncertainty
- [wiring-beats-greenfield](../wiring-beats-greenfield/) -- inventory-first for AI backlogs
- [succession](../succession/) -- keep the project alive across sessions and model swaps

The [collection README](../../README.md) maps the whole thing.
