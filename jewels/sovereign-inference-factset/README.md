# SOVEREIGN INFERENCE, MEASURED -- start here

A frozen, citable reference for serving open-weight LLMs on your own hardware:
the memory math that predicts fit, dated throughput anchors on real silicon, and
the eight engine traps that cost the most wall-clock time. The reference itself
lives in `gem.md`. This README is only the front door.

## Is this for you?

Yes, if you run (or are about to run) an open-weight model locally for real work
-- a model answering requests all day on hardware you own, not a benchmark. You
cite the memory math to size a config before you download it, and the trap
catalog to skip the failures that already cost someone else their weekend.

## What a "gem" is (one minute)

A gem is a CRYSTALLIZED REFERENCE you cite and never edit -- the opposite of a
seed you adapt.

- It is FROZEN and DATED. Every number carries a confidence tag (MEASURED /
  DERIVED / CITED / PLANNING / ESTIMATE) and the hardware + date it came from.
  Numbers are calibration points, not promises.
- Measured facts AGE, and this gem does not grow to keep up: when the hardware,
  engines, or model classes move on, a NEWER CUT supersedes it whole. Check the
  "Superseded by:" and "FACTS AS OF" lines at the top of `gem.md` before you lean
  on a number.
- It has a MARGIN: a fenced space at the bottom for your OWN dated anchors (your
  GPU, your models). Your numbers live there or in your own pages -- never in the
  frozen claim set. The claim set is complete without them.

## How to use it

1. Read section 1 (the memory math) and redo the arithmetic for YOUR hardware, in
   your own pages. The math transfers; the specific numbers are anchors, not
   your answer.
2. Paste the trap catalog (section 3) into your serving checklist -- eight named
   failures with cures, each one paid for in wall-clock time.
3. Cite the throughput anchors by their tags, not their neighborhood: a MEASURED
   figure and a PLANNING figure sit next to each other on purpose.
4. When a number stops matching reality, that is a supersession signal -- look
   for a newer cut, or open an issue.

## What is in this folder

- `gem.md` -- the reference itself: frozen, tagged, self-contained (license embedded).
- `README.md` -- this front door.

License: MIT -- see the [LICENSE](../../LICENSE) at the collection root; the full
text is also embedded at the foot of `gem.md`.

Part of a browsable collection of seeds (disciplines you adapt) and gems
(references you cite). Companion gems:
[author-error-taxonomy](../author-error-taxonomy/),
[mcp-patterns](../mcp-patterns/),
[release-gates](../release-gates/). See the
[collection README](../../README.md).
