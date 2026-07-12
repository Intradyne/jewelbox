# RELEASE GATES FOR PROBABILISTIC SOFTWARE -- start here

A frozen, citable reference for anyone shipping LLM-backed systems through
a CI/CD pipeline built for deterministic software: the reframe, the four
gates that catch what deterministic gates miss, and the anti-patterns that
recur. The reference itself lives in `gem.md`. This README is only the
front door.

## Is this for you?

Yes, if you are shipping an LLM feature or an LLM-backed pipeline through
a release process that was designed for deterministic code -- unit tests,
type checks, integration greens -- and you have noticed (or fear) that the
"all green" verdict does not catch drift, distribution shift, or context
poisoning. You cite the reframe to name the failure mode, and the four-gate
structure to add drift-honest checks alongside your existing correctness
gates without ripping them out.

## What a "gem" is (one minute)

A gem is a CRYSTALLIZED REFERENCE you cite and never edit -- the opposite of
a seed you adapt.

- It is FROZEN and DATED. Every claim carries a tag ([ARTICLE] or [REPO])
  mapped to the practitioner's published report or his open reference
  repository -- the two sources are named up front so you know exactly what
  a claim is standing on.
- The findings AGE, and this gem does not grow to keep up: when the
  practitioner publishes a new version, or the ecosystem's default toolset
  moves on, a NEWER CUT supersedes it whole. Check the "Superseded by:" and
  "FACTS AS OF" lines at the top of `gem.md` before you lean on a claim.
- It has a MARGIN: a fenced space at the bottom for your OWN dated notes
  (your pipeline's actual drift observations, your fixed-vs-rolling
  thresholds). Your numbers live there or in your own pages -- never in
  the frozen claim set.

## How to use it

1. Read section 1 (the reframe) first -- it is the citable core: a
   deterministic gate asks "did the test pass?", a release gate for an LLM
   system asks "did behavior stay within an acceptable range?".
2. Read section 2 as a checklist: four gates (fixed threshold, rolling
   baseline, judge-signals-policy-decides, cost/latency) each with its own
   failure it catches. Paste the four gate names into your pipeline design
   as an explicit shortlist.
3. Read section 3 as an anti-pattern hunt list to run against your OWN
   pipeline before you ship any of it.
4. When a claim stops matching your reality, that is a supersession
   signal -- look for a newer cut, or open an issue.

## What is in this folder

- `gem.md` -- the reference itself: frozen, tagged, self-contained
  (license embedded).
- `README.md` -- this front door.

License: MIT -- see the [LICENSE](../../LICENSE) at the collection root;
the full text is also embedded at the foot of `gem.md`.

Part of a browsable collection of seeds (disciplines you adapt) and gems
(references you cite). Companion gems:
[author-error-taxonomy](../author-error-taxonomy/),
[sovereign-inference-factset](../sovereign-inference-factset/),
[mcp-patterns](../mcp-patterns/). See the
[collection README](../../README.md).
