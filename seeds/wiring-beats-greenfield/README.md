# WIRING BEATS GREENFIELD -- start here

One file of operating discipline for AI-generated backlogs: before anything
gets built, diff the ask against what already runs -- because the most
expensive thing your AI can design is a thing you already own under another
name. The discipline lives in `seed.md`. This README is only the front door.

## Is this for you?

Yes, if an AI produces designs, adoption proposals, or backlog rows for you
-- which, if you use AI coding agents seriously, is now everyone. The
symptom this seed treats: a backlog that fills with plausible "build X" rows
faster than anyone checks whether X exists, until one week you catch
yourself rebuilding your own shipped machinery. In one recent week at the
source shop, five of eight design passes found already-built-and-idle
machinery where the backlog said "build".

## What a "seed" is (one minute)

`seed.md` is not an article; it is a LIVING FILE you plant in your repo and
grow there:

- Every rule was paid for by a real failure in a working shop. The war
  stories are true; identifying details are removed.
- The bracketed `[GROW: ...]` slots are INTENTIONAL BLANKS -- your re-diff
  step, your drop-receipt home, your unlock ledger belong there. Your AI
  fills them FROM YOUR TREE AND BACKLOG, never from imagination; each fill
  is dated and cites where it was observed.
- The seed ends with a BOOT CONTRACT for the adapting AI, a SELF-CHECK, and
  an append-only LOG. Note boot-contract rule 6: the seed takes its own
  medicine -- before your AI proposes ADDING anything to the file, it must
  diff the addition against what the file already says.

## Use it in ten minutes (with an AI assistant -- the intended path)

1. Copy `seed.md` into your repo.
2. Paste this to your AI assistant, verbatim:

       Read seed.md top to bottom, including THE BOOT CONTRACT at the end,
       and follow that contract exactly. Then: read this repo and backlog
       first -- where design rows live, where verdicts get recorded -- and
       propose fills for each [GROW: ...] slot from what you actually
       observe, as a diff for my approval. Do not invent anything. Ask me
       only what you cannot observe. Then run the section-2 triage on my
       three oldest open design rows and show me the three verdicts with
       receipts.

3. Review the fills AND the three verdicts. The verdicts are the payoff:
   expect at least one FOLD or DROP -- that is the discipline earning its
   keep on day one.
4. Add the one-line re-diff rule (section 1) to whatever instructions your
   builders already follow. It is the cheapest rule in the file and blocks
   the worst failure.

What done looks like: searching the file for `[GROW: ` finds nothing -- only
dated `[GROWN ...]` fills or `[GROW-DEFERRED ...]` markers -- and your
backlog's design rows start carrying BUILD / FOLD / DROP verdicts with
receipts.

## Use it without an AI assistant

The three cheapest rules, by hand:

1. RE-DIFF BEFORE YOU BUILD (section 1): any design row older than a week
   gets its premise checked against the live tree before code. "The premise
   no longer holds" is a valuable outcome, not a wasted claim.
2. THE THREE-VERDICT TRIAGE (section 2): BUILD / FOLD-INTO-EXISTING /
   DROP-WITH-RECEIPT on every design row. Run it on your three oldest now.
3. THE DROP-RECEIPT (section 2): when you drop, write the small table
   mapping each asked-for piece to where it already lives -- that is what
   stops the idea re-entering the backlog in new words.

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
- [honest-escalation](../honest-escalation/) -- agent loops that route uncertainty
- [succession](../succession/) -- keep the project alive across sessions and model swaps

The [collection README](../../README.md) maps the whole thing.
