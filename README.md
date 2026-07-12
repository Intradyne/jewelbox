# Living Knowledge

A small kit for running a human+AI knowledge practice: a set of DISCIPLINES you
adapt to your own work, and a set of REFERENCES you cite. Two kinds of file, one
idea -- keep what you know alive instead of letting it rot. Every file is
self-contained; take one or all.

Every discipline here was paid for by a real failure in a working human+AI build
system; every reference is dated, sourced, and frozen. The war stories are true
and the identifying details are removed.

## Two kinds of knowledge

Some knowledge has to LIVE in your hands and change as your work changes; other
knowledge has to STAY PUT so you can cite it. This collection ships both, and
labels which is which -- because the failure mode of a knowledge base is mixing
them up.

- **Seeds** -- living disciplines you ADAPT. A seed is a single markdown file you
  plant in your own project; your AI grows it to fit your reality (it has
  intentional blanks your AI fills from what it observes) and it maintains itself
  under the discipline it teaches. Seeds are the operating system of the
  practice: how to run parallel AI agents, keep notes that do not rot, route
  uncertainty, and stop rebuilding what you already own.
- **Gems** -- crystallized references you CITE. A gem is frozen: dated facts,
  sourced claims, no blanks, nothing to adapt. You cite it; when it goes stale a
  newer cut supersedes it whole. Gems are the knowledge itself: taxonomies,
  fact-sets, findings you want to quote and trust.

You grow the seeds, you cite the gems, and you browse the whole thing as one
collection that accretes new cuts over time.

## Why "living"

A second brain does not die of size -- it dies of ROT: copies drift apart,
statuses lie, references quietly go stale, and one day you stop trusting it. The
split above is the cure, drawn along the line of honesty. Knowledge that must
change with your shop ships as a SEED, so changing it is the whole point and it
carries the rules to change it safely. A fact that must not be quietly edited
ships as a GEM, so it stays citable and ages by honest replacement instead of
silent drift. Nothing here assumes you already run a particular vault, app, or
framework -- you adopt the pieces that fit and grow your own system from there.

## How the pieces compose

The two kinds are halves of one practice. The seeds are its operating system
-- the disciplines an AI can execute: run parallel agents without collisions,
keep notes that do not rot, route uncertainty somewhere honest, check what
already runs before building, hand off clean when the session dies. The gems are
the knowledge that operating system earned while doing real work -- the
taxonomies, budgets, and measured numbers that crystallized out of the practice.

The connective tissue is a trust layer you can inspect rather than take on
faith. Every item passed the same gate it teaches, and the gate leaves visible
marks: a gem opens with a "facts as of" date and a "Superseded by:" line you can
check before you rely on it, and every claim carries a tag naming what it stands
on; a seed carries a dated, append-only log of every change, starts its rules
flag-only, and demotes a rule when the log shows it stopped paying. That shared
discipline -- authored against a real record, dated, provenance kept, with an
explicit condition under which each item dies -- is why a stranger can trust
frozen facts from people they have never met.

One line for the whole box: this is what a knowledge practice that paid for
itself looks like -- every discipline bought by a real failure, every fact dated
and frozen, every claim gated by the same trust it teaches. (Paid how? In one
recent week at the source shop, five of eight AI design passes turned out to
propose machinery that already existed -- the check that caught them is
seeds/wiring-beats-greenfield/.)

## What is here

Each line names the item, its KIND, and how fresh it is.

### Seeds -- adapt these

- **[attended-loop](seeds/attended-loop/)** -- run a pool of AI coding agents in
  parallel without duplicated work or corrupted files. *seed, v1.*
- **[living-vault](seeds/living-vault/)** -- keep a markdown knowledge base an AI
  also writes, without it rotting into drift and lies. *seed, v1.*
- **[honest-escalation](seeds/honest-escalation/)** -- agent loops that route
  uncertainty somewhere instead of papering over it. *seed, v1.*
- **[wiring-beats-greenfield](seeds/wiring-beats-greenfield/)** -- diff the ask
  against what already runs before anything gets built. *seed, v1.*
- **[succession](seeds/succession/)** -- keep a project alive across sessions,
  model swaps, and total context loss. *seed, v1.*

### Gems -- cite these

- **[author-error-taxonomy](jewels/author-error-taxonomy/)** -- the five classes
  of factual error that review actually catches. *gem, facts as of 2026-07-02.*
- **[mcp-patterns](jewels/mcp-patterns/)** -- five recurring MCP server patterns,
  four anti-patterns, and the tool-count budget that shapes LLM tool-selection
  accuracy. *gem, facts as of 2026-06.*
- **[release-gates](jewels/release-gates/)** -- the reframe and four gates that
  catch what deterministic CI/CD gates miss when the thing you ship is behavior,
  not code. *gem, facts as of 2026-07-02.*
- **[sovereign-inference-factset](jewels/sovereign-inference-factset/)** -- the
  memory math, dated throughput anchors, and eight engine traps for serving
  open-weight LLMs on hardware you own. *gem, facts as of 2026-07-02.*

(A naming note: the gems live in the `jewels/` folder -- the box metaphor won
the folder name; the artifacts themselves are called gems throughout.)

### The worked example -- see one grown

- **[examples/attended-loop-grown](examples/attended-loop-grown/)** -- the
  attended-loop seed as it actually grew in the source shop: every
  `[GROW: ...]` blank filled from a real running system, coordinates removed.
  Read it to see what a finished adaptation looks like before you plant your
  own. It is a SPECIMEN, not a template -- your fills must come from your
  shop, not from ours.

### For machines

- **[index.json](index.json)** -- a generated catalog of the collection:
  every artifact's kind, dates, supersession state, and per-file hashes.
- **[llms.txt](llms.txt)** -- a generated, denser companion for AI readers:
  the catalog plus each artifact's thesis, section map, and evidence shape,
  in one file an assistant can read instead of crawling the tree.

Both are emitted from the artifacts themselves and never hand-edited; if one
disagrees with a source file, the source file wins and the catalog is stale.

## Where to start

If you build with LLMs today: [mcp-patterns](jewels/mcp-patterns/) and
[sovereign-inference-factset](jewels/sovereign-inference-factset/). If you
ship or review their output: [release-gates](jewels/release-gates/) and
[author-error-taxonomy](jewels/author-error-taxonomy/). Then the seeds,
starting with [wiring-beats-greenfield](seeds/wiring-beats-greenfield/) --
the one that pays for the whole box the first time it stops you rebuilding
something you already own. (Optional order; every item stands alone.)

## One day in the life, told twice

Both stories below happened on the SAME real day at the source shop --
2026-07-09 -- which says something about how often a working practice fires.

**The day the system caught itself, five times.** The overnight
automation was found dark (a config that armed nothing -- found by checking
the live state, not the docs: living-vault's "statuses lie" rule). Before
building the fix, a what-already-exists pass (wiring-beats-greenfield) caught
THREE would-be rebuilds -- including an entire operator dashboard that
already existed under another name. The planning agent, asked to decompose
the work, produced a plan in the wrong language -- and ESCALATED it instead
of shipping it (honest-escalation: the loop had somewhere for "this is wrong"
to go). A fresh reviewer with no context on the change then found two issues
the cheap reviewer had missed (the review ladder working as designed). By
midnight a sweep had found and closed sixty-six open loops. Nothing in that
day is impressive alone; the point is that every error was caught by a NAMED
mechanism before it shipped -- the self-correction is the product.

**The same day, and the answer was "no".** A faster local
model was staged to replace the incumbent, and everything said yes: it was
served, licensed, warm on the GPU -- and the swap had been the plan all week,
so saying no was the expensive-feeling move. The discipline said: measure
first (release-gates: green is not a release signal). Two matched trials
later the numbers said the new model was worse at the job that mattered and
five times slower -- and stale claims about what had already been fixed were
hunted by their dates, not their confidence (author-error-taxonomy's
stale-claim class). The swap was refused, the blocker named, the re-test
condition written down (honest-escalation again: a recorded, reasoned "not
yet" instead of a hopeful flip). The expensive mistake never happened. That
is what the gems are FOR.

## How to adopt

Each folder's README is the front door and says exactly how to use its
artifact: a SEED is copied into your repo and grown by your AI assistant
under the boot contract at its foot; a GEM is cited as-is and checked against
its "FACTS AS OF" and "Superseded by:" lines before you lean on it. Every
artifact is self-contained by design -- if you take only one file, you have
everything, including the license.

## What you can check, and what you are trusting

An honest note on the trust layer above. The GEMS' external citations are
public: you can -- and should -- verify them yourself before relying on a
number. The SEEDS' war stories are real and dated, but de-identified:
"the coordinates are removed" means you are trusting the source shop's
record, not checking it. The form (dates, tags, logs, kill conditions) makes
the honesty INSPECTABLE; it does not make the anecdotes REPRODUCIBLE. The
difference matters to a careful reader, so we say it here ourselves.

## The door

This collection grows by PULL and is pruned by SILENCE: a new cut enters when
real readers ask for it, and an item nobody uses gets retired rather than
left to rot. Field reports are the fuel -- what you adapted, what bit you,
what a seed's log looks like after a month in your shop. Open a GitHub issue
on this repository for reports, corrections, or requests. A factual
correction to a gem earns a SUPERSEDING CUT, never a silent edit -- that is
the whole point of the freeze.
