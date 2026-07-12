# THE HONEST ESCALATION -- start here

One file of operating discipline for AI agent loops: make uncertainty ROUTE
somewhere -- to a human, to a cheaper path, to a recorded null -- instead of
being papered over by a confident best guess. The discipline lives in
`seed.md`. This README is only the front door.

## Is this for you?

Yes, if you build or run anything that samples a model and acts on the
output: a planner, a pipeline, an autonomous-ish agent, even a beefy
prompt-chain. The seed's target failure is not wrong answers -- it is FAKE
CONFIDENCE: the loop that never says "I am not sure" because you gave "I am
not sure" nowhere to go. Any stack, any framework, none required.

## What a "seed" is (one minute)

`seed.md` is not an article; it is a LIVING FILE you plant next to your loop
and grow there:

- Every rule was paid for in a system that runs these loops daily. The war
  stories are true; identifying details are removed.
- The bracketed `[GROW: ...]` slots are INTENTIONAL BLANKS -- your agreement
  predicate, your escalation surface, your newest checker belong there. Your
  AI fills them FROM YOUR CODE AND TELEMETRY, never from imagination; each
  fill is dated and cites where it was observed.
- The seed ends with a BOOT CONTRACT for the adapting AI, a SELF-CHECK, and
  an append-only LOG. Note boot-contract rule 6: the seed applies its own
  medicine to itself -- any checker your AI builds from this file starts
  flag-only too.

## Use it in ten minutes (with an AI assistant -- the intended path)

1. Copy `seed.md` into the repo that holds your loop.
2. Paste this to your AI assistant, verbatim:

       Read seed.md top to bottom, including THE BOOT CONTRACT at the end,
       and follow that contract exactly. Then: read this repo first -- the
       loop's code, its output shapes, where an escalation could land that
       I actually look at daily -- and propose fills for each [GROW: ...]
       slot from what you actually observe, as a diff for my approval. Do
       not invent anything. Ask me only what you cannot observe. Do not
       change the loop itself yet.

3. Review the proposed fills. Approve, or correct and re-ask.
4. Wire ONE thing first: the escalation surface (section 2) -- a file or
   label a human already looks at, plus your first three reason-classes.
   Everything else in the seed routes into that surface.

What done looks like: searching the file for `[GROW: ` finds nothing -- only
dated `[GROWN ...]` fills or `[GROW-DEFERRED ...]` markers -- and your loop
has at least one place where "no majority" arrives as a structured item
instead of a guess.

## Use it without an AI assistant

The three cheapest rules, by hand:

1. ESCALATION IS A FIRST-CLASS OUTPUT (section 2): give "I am not sure" a
   destination you already check daily, with the reason and the best
   candidate attached.
2. CHECKERS EARN THE RIGHT TO REFUSE (section 5): your newest validator or
   filter goes flag-only today; grant it blocking authority only after you
   have reviewed its flags.
3. BOUNDED REPAIR (section 3): pick N (two is sane) self-fix attempts, then
   escalate with the attempts attached. Never infinite retries.

## What is in this folder

- `seed.md` -- the artifact. Self-contained by design: if you received only
  that one file, you have everything, including the license.
- `README.md` -- this front door.

License: MIT -- see the [LICENSE](../../LICENSE) file. The full text is also
embedded at the end of `seed.md`, so the seed stays licensed if you ever lift
that one file on its own.

Companion seeds in this collection (each self-contained; none required):

- [attended-loop](../attended-loop/) -- run a pool of AI coding agents in parallel
- [living-vault](../living-vault/) -- a knowledge base that resists rot
- [wiring-beats-greenfield](../wiring-beats-greenfield/) -- inventory-first for AI backlogs
- [succession](../succession/) -- keep the project alive across sessions and model swaps

The [collection README](../../README.md) maps the whole thing.
