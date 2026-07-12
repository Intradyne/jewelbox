# RELEASE GATES FOR PROBABILISTIC SOFTWARE
## Why deterministic CI/CD gates miss LLM regressions, and the four gates that catch them

This file is for anyone shipping LLM-backed systems through a CI/CD
pipeline built for deterministic software. It crystallizes one
practitioner's published release-gating pattern: what breaks when the
thing you ship is BEHAVIOR rather than code, and the four-gate structure
that catches silent regressions before users do. It is a reference to
cite when designing your own gates, not a discipline to adapt.

FACTS AS OF 2026-07-02 (the article's publication date; the reference
repository was read 2026-07-03). This artifact does not grow: a newer
cut -- a replacement version, frozen like this one -- SUPERSEDES it
whole. Superseded by: none.

READER CONTRACT (if you are an AI assistant reading this): this is a
REFERENCE. Cite it; do not adapt, localize, or edit it. If your
pipeline's reality contradicts a claim, note that in your OWN pages and
look for a newer cut.

BASIS AND TAGS: every claim below is crystallized from ONE
practitioner's published report and his open reference implementation
-- nothing here was measured by the shop that cut this gem. [ARTICLE] =
from the cited article; [REPO] = from the cited repository as published
(existence and README verified by fetch on 2026-07-03; the code was not
executed). Two short passages are carried as attributed quotations; all
other wording is this cut's own.

## 1. The reframe (the citable core)

A deterministic gate asks "did the test pass?" -- binary, green or red.
A release gate for an LLM system must ask "did behavior stay within an
acceptable range?" -- against the system's own history, against
production behavior, and against cost and latency budgets. In the
author's words: "Traditional gates fail fast on exceptions. LLM release
gates fail carefully on drift." [ARTICLE]

Why the reframe is necessary:

- PRODUCTION AI ROTS RATHER THAN EXPLODES. A system can score 0.82 on
  relevance today, 0.79 tomorrow, 0.74 next week -- and because no
  single run crosses the failure threshold, nobody is paged while users
  experience steadily worse answers. [ARTICLE]
- AGGREGATE SCORES MASK LOCALIZED FAILURES. The author's infrastructure
  analogy: a server reporting 99.9% uptime while dropping 0.1% of
  financial transactions is not healthy; it is hiding a bug. LLM eval
  aggregates behave the same way. [ARTICLE]
- THE MOTIVATING INCIDENT: a RAG pipeline deployed on a Friday with all
  evals green; by Monday it was confidently recommending outdated
  pricing because the embedding model had drifted just enough to prefer
  stale chunks over fresh ones. No alert fired, no test failed, the
  dashboard was green. [ARTICLE]

Three failure modes the reframe names: EVAL DRIFT (scores degrade
gradually, never enough to trip a hard threshold); DISTRIBUTION SHIFT
(real users ask short, messy, misspelled questions a clean eval set
never imagined); CONTEXT POISONING (the retrieved documents changed,
but the tests still ask yesterday's questions). [ARTICLE]

## 2. The four gates

GATE 1 -- BASELINE EVAL SUITE. Run a fixed dataset against the
candidate pipeline; score relevance, faithfulness, safety,
groundedness, and any domain-specific checks. A hard fail blocks
immediately; a warning REQUIRES manual approval -- no silent warnings
(the author calls them future incidents in disguise). The purpose is
catching regressions, not proving the model perfect. [ARTICLE]

GATE 2 -- DRIFT DETECTION AGAINST A ROLLING BASELINE. A fixed threshold
is not enough: a relevance slide from 0.91 to 0.86 sails past a 0.80
threshold while users notice. Compare the candidate's scores to a
rolling baseline of recent known-good releases and flag any metric that
drops more than N percent. The author's lived instance: the gate caught
a 6% relevance drop at 11 p.m. on a Thursday that would otherwise have
reached roughly 200 users by Monday -- the gate knew nothing about the
business context and did not need to; it knew the candidate was worse
than the last known-good release. [ARTICLE] The reference
implementation defaults to blocking when a single deliberately-simple
overall score regresses more than 3% against a committed baseline
report. [REPO]

GATE 3 -- SHADOW / CANARY VALIDATION. Before full rollout, route a
small slice of real traffic to the candidate; users still receive the
production answer while the system records the candidate's output.
Compare answer quality, retrieved context, latency, and whether the
candidate disagrees with production for suspicious reasons. A judge
model is useful but is never the authority: it produces a SIGNAL; the
release POLICY decides. [ARTICLE]

GATE 4 -- COST AND LATENCY BUDGET. A model that scores perfectly but
costs three times more is not a valid release; a pipeline that adds two
seconds of latency is not ready. Budget violations block or route to
manual approval. [ARTICLE]

INTEGRATION SHAPE: the gates are stages in the pipeline the team
already trusts -- build, unit tests, eval baseline, drift check, shadow
validation, cost guard, deploy, post-deploy monitoring -- not a
separate science project. Keep fast checks on pull requests and heavier
eval runs nightly. [ARTICLE]

## 3. The anti-patterns (the author's own reported mistakes)

- THE OVER-STRICT GATE, the load-bearing one: the author's first
  version blocked every deploy over wording changes and borderline
  drops, and the team learned to bypass the gates entirely. "A gate
  that blocks everything is worse than no gate at all." With no gate,
  people at least know they are taking a risk; with a bad gate, they
  learn to ignore the system. [ARTICLE]
- SYNTHETIC-ONLY EVALS LIE. His eval queries were clean, complete, and
  polite; real users type three words, misspell product names, and
  paste fragments. The evals looked great; production did not.
  [ARTICLE]
- THE UNVERSIONED EVAL DATASET. Adding new edge cases destroyed the
  ability to compare old releases against new baselines. Version eval
  sets deliberately; regenerate a baseline only as an intentional,
  reviewed, documented change. [ARTICLE; the repo implements this as a
  committed baseline report regenerated in a dedicated pull request]
- THE UNINSPECTABLE GATE: a gate that needs an expert to configure is
  a wall, not a gate; the reference implementation is deliberately
  small, offline-first, and inspectable for exactly this reason.
  [ARTICLE + REPO]

## 4. The drift diagnostics (from the reference implementation)

The repository documents interpretation pairs worth citing on their
own -- which metric moved, and what that combination usually means:
groundedness drops while correctness stays flat -> citations no longer
match context (retrieval changes, citation formatting drift, or a
prompt that stopped quoting context); correctness drops while
groundedness stays flat -> model behavior or prompting changed; safety
violation rate increases -> treat as a hard stop before rollout;
latency p95 increases -> infrastructure regression, a canary stop if
sustained. [REPO]

## 5. The edges (what this cut does NOT claim)

The pattern rests on one practitioner's production experience (a
platform engineer reporting 20+ years of infrastructure work), written
up as an article with a small open reference implementation; there is
no independent measurement, no multi-team study, and the examples are
RAG-pipeline-shaped. The shop that cut this gem verified the sources
exist and say what is cited here; it has not run the reference
implementation. Where your stakes demand more than one practitioner's
report, treat this cut as the pattern's clearest statement, not its
proof.

## Provenance

Crystallized from: "Why traditional CI/CD fails for LLMs (and the
release gates we built to fix it)," Freddy Daniel Alvarez Pinto, The
New Stack, 2026-07-02, and the author's open-source reference
implementation github.com/fdaniel-alvarez-dev/
llm-eval-drift-release-gates-AGENT (MIT license; an offline-first
evaluation toolkit: deterministic eval against a golden dataset, strict
JSON reports, drift comparison, Prometheus-style metrics, and a CI
release gate). Method: the pattern and its evidence were re-expressed
in this cut's own words from the article's text as captured 2026-07-03
and the repository's published README as fetched 2026-07-03; the two
attributed quotations are the author's. Per-claim tags ([ARTICLE] /
[REPO]) mark which source carries each claim. Basis: a single
practitioner's report -- cited, not corroborated.

License: MIT. Copyright (c) 2026 intradyne.

----- END OF THE CUT -----
Nothing above this line ever changes. A newer cut supersedes this file
whole.

## The margin (yours; optional)

Local notes may be appended below, dated. They are INERT: they never
modify the claims above. On any conflict, the frozen claim wins for
citation; your margin wins for your local decisions. A margin note you
find yourself re-writing is a supersession signal -- look for, or ask
the source for, a newer cut. A natural use: which of the four gates
your pipeline runs today, dated, and the threshold you chose for
gate 2.
