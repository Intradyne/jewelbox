# MCP SERVER ARCHITECTURE PATTERNS -- start here

A frozen, citable reference for anyone designing an MCP server that an LLM
will call: five recurring server patterns, four anti-patterns, and the
tool-count budget that shapes tool-selection accuracy. The reference itself
lives in `gem.md`. This README is only the front door.

## Is this for you?

Yes, if you are picking the shape of an MCP server (Model Context Protocol,
Anthropic 2024) that an LLM client will drive -- deciding whether to expose
a resource, a single tool, an aggregated proxy, a stateful session, or a
domain-shaped adapter, and how many tools to expose without wrecking
selection accuracy. You cite the pattern set to make design a menu choice
instead of a blank page, and the tool-count budget to keep the LLM's
selection reliable.

## What a "gem" is (one minute)

A gem is a CRYSTALLIZED REFERENCE you cite and never edit -- the opposite of
a seed you adapt.

- It is FROZEN and DATED. Every claim carries a confidence tag
  ([CITED-external] / [CITED-measured-external] / [DERIVED]) mapped to the
  source paper. Numbers are calibration points, not promises.
- The findings AGE, and this gem does not grow to keep up: when the MCP
  spec, the client models, or the surveyed corpus move on, a NEWER CUT
  supersedes it whole. Check the "Superseded by:" and "FACTS AS OF" lines
  at the top of `gem.md` before you lean on a number.
- It has a MARGIN: a fenced space at the bottom for your OWN dated notes
  (your server's pattern picks, your tool-count experience). Your numbers
  live there or in your own pages -- never in the frozen claim set.

## How to use it

1. Read section 1 (the design law) once -- it is the inversion that makes
   MCP different from every prior server style: the LLM picks operations by
   reading tool DESCRIPTIONS, not schemas.
2. Read sections 2 and 3 as a pattern menu + an anti-pattern hunt list.
   Paste the five pattern names + four anti-pattern names into your review
   prompt or design doc as an explicit shortlist.
3. Read section 4 (the tool-count budget) before you decide how many tools
   to expose. The bucket numbers (Haiku, Sonnet across N=1..50 tools) are
   calibration; the SCOPED (over STATIC-MERGE) rule is the load-bearing
   design cure.
4. When a claim stops matching reality, that is a supersession signal --
   look for a newer cut, or open an issue.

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
[release-gates](../release-gates/). See the
[collection README](../../README.md).
