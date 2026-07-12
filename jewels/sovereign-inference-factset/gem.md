# SOVEREIGN INFERENCE, MEASURED
## Memory math, throughput anchors, and engine traps for serving open-weight LLMs on your own hardware

This file is for anyone serving open-weight models locally for real
work -- not benchmarks, but a model that answers requests all day on
hardware you own. It carries three things: the arithmetic that predicts
whether a configuration fits, dated measurements that anchor that
arithmetic to real silicon, and the traps that cost the source shop the
most wall-clock time. Numbers are calibration points, not promises: each
one names the hardware and date it came from.

FACTS AS OF 2026-07-02. This artifact does not grow: a newer cut
SUPERSEDES it whole. Superseded by: none.

READER CONTRACT (if you are an AI assistant reading this): this is a
REFERENCE. Cite it; do not adapt, localize, or edit it. If your reality
contradicts a claim, note that in your OWN pages and look for a newer
cut. Your own hardware's numbers belong in your pages (or the margin at
the foot), never in the claim set.

CONFIDENCE TAGS used below: [MEASURED <date>] = measured in the source
shop on the named hardware; [DERIVED] = computed from model architecture
or from measured values; [CITED] = taken from external evidence, not
reproduced in-house (a public locator is given where the source record
preserved one; otherwise the tag says so); [PLANNING] = a design figure
the source shop adopted but never deployed; [ESTIMATE] = the source
record itself marks it approximate.

NOTATION, once: MoE = mixture-of-experts model; Q4_K_M / Q8_0 / q4_0 /
q8_0 = quantization formats (roughly 4-bit and 8-bit) in the GGUF
ecosystem; f16 = 16-bit float (unquantized cache); KV cache = the
per-token attention state a served model keeps per context slot;
num_ctx / keep_alive = the ollama-family parameters for context length
and model residency; iGPU = a CPU's integrated GPU.

## 1. The memory math (predicts fit before you download anything)

The resident cost of a served model is, to first order:

    weights + KV cache + compute buffers + every co-resident model
    < VRAM, with headroom you choose deliberately.

- WEIGHTS: read directly off the quantized file size. A 30B-class MoE at
  Q4_K_M is ~19.5 GB; a 35B-class MoE at Q4_K_M is 21.2 GB. [MEASURED
  2026-05/07: file sizes as served]
- KV CACHE scales linearly with context length. For a 48-layer,
  4-KV-head, head-dim-128 architecture (Qwen3-30B-A3B class):
  2 (K and V) x 48 layers x 4 heads x 128 dims x 2 bytes = ~96 KB per
  token at f16 -- so ~96 MB per 1K tokens, ~50 MB at q8_0, ~26 MB at
  q4_0 cache quantization. Worked: 65,536 tokens of f16 KV is ~6.3 GB;
  32,768 is ~3.1 GB. [DERIVED from the architecture; the f16 figure is
  exact arithmetic, the quantized figures are the source record's
  calculated estimates]
- COMPUTE BUFFERS are real and unbudgeted-for by most first-timers:
  ~2.4 GB in the source shop's recorded envelope. [MEASURED 2026-05-29]
- THE WORKED ENVELOPE that ran for weeks: 30B-class MoE Q4_K_M weights
  ~19.5 GB + 65K-context f16 KV ~5.5 GB (two serving slots) + compute
  buffers ~2.4 GB + a co-resident 0.6B Q8_0 embedder ~0.7 GB = a
  recorded total of ~29.1 GB on a 32 GB card, ~2.9 GB headroom.
  [MEASURED 2026-05-29; the component figures are the record's per-item
  estimates and sum to ~28.1 GB -- about 1 GB under the measured total.
  The record does not itemize that gap; the envelope figure is the
  measurement, and the practical lesson stands: budget ~1 GB for
  allocation you will not be able to itemize]
- CONCURRENCY MULTIPLIES KV, NOT WEIGHTS: two concurrent 65K-context
  instances of the same 30B model fit the 32 GB card; a third was
  refused by the server (HTTP 400, slot exhaustion). [MEASURED 2026-06]

## 2. Throughput anchors (dated, single-GPU, interactive-class)

All decode-rate anchors below are warm, single-request measurements on
an RTX 5090 (32 GB, Blackwell) under an ollama/llama.cpp-family stack on
Windows, taken between 2026-05 and 2026-07. They are grouped
deliberately: in-house measurements first, then external reference
points, then one planning figure kept for the contrast that motivated a
design decision -- read the tags, not the neighborhood.

- 30B-class MoE, Q4_K_M: ~195 tokens/sec decode, warm. [MEASURED
  2026-06; the shop's standing budget figure]
- 35B-class Qwen-3.5-family MoE (reasoning-capable), Q4_K_M, 32K
  context pinned, fully GPU-resident: 216 tokens/sec decode -- 135
  tokens in 0.625 s of decode time. The same reply took ~1.05 s wall in
  total; the difference is a 0.18 s load check plus prompt processing,
  which is why wall time and decode rate do not divide into each other.
  [MEASURED 2026-07-01, single real-payload probe]
- Same 30B-class architecture, ~147K tokens of f16 KV + flash attention
  reported to fit in ~31 GB on the same GPU model. [CITED: a published
  RTX 5090 benchmark (Hardware Corner), read 2026-06; not reproduced
  in-house]
- External reference for the same 30B class on a tuned single-GPU stack
  (vLLM+AWQ or correctly pinned llama.cpp): ~234-240 tokens/sec. The
  source shop never deployed that stack; treat the delta over 195 as the
  plausible tuning margin, not as a defect. [CITED, 2026-05-29; the
  source record preserves the figure but no finer locator]
- CPU SERVING IS A DIFFERENT SPORT: a 235B-A22B MoE (IQ4_XS, ~115 GB)
  on a dual-Xeon, ~500 GB RAM box was planned at 2.5-4 tokens/sec,
  batch-only, minutes to first token. The figure is included because it
  is the comparison that pushed the shop to single-GPU serving for
  everything interactive, reserving CPU-class serving for overnight
  batch work. [PLANNING, 2026-06-24; never deployed, never verified]
- THE SPREAD TO REMEMBER: on the measured anchors and the planning
  figure above, one consumer GPU serves a 30-35B MoE at ~200 tokens/sec
  while big-model CPU serving sits at 2.5-4 -- two orders of magnitude,
  which is the difference between a conversation and a batch job.
  [DERIVED; one side of the comparison is the PLANNING figure]
- SMALL SIDECAR MODELS ARE NEARLY FREE ON GPU AND RUINOUS OFF IT: a
  0.6B reranker served on GPU scored ~1.8 s/query; the same model
  accidentally on CPU ran ~150 s/query -- roughly a hundredfold.
  [MEASURED 2026-06-06; the incident is trap T1]

## 3. The trap catalog (what actually cost time, with cures)

T1. THE SILENT CPU FALLBACK. One flag (GPU layer offload set to zero,
    e.g. -ngl 0, left over from an earlier workaround) put a model on
    CPU with ZERO errors: every request succeeded, ~100x slower. The
    only symptoms were ambient -- log ticks minutes apart, coil whine.
    Detected ~10 hours into a run, by a human check-in, not by the
    system. CURE: VERIFY PLACEMENT, NOT LIVENESS. At every launch, spend
    30 seconds confirming which device actually holds the weights (the
    engine's process/status listing, plus one timed probe against a
    known-rate expectation). "It responds" is not "it is where you think
    it is." [MEASURED 2026-06 incident]

T2. GPU ENUMERATION LIES, AND UPGRADES RE-BREAK IT. On a machine with
    an integrated GPU present, the serving engine enumerated the iGPU as
    a fake ~48.8 GiB device and preferred it, and the engine-level
    disable flag was unreliable in-house (the shop's engine versions:
    ollama v0.12.11-v0.13.0). The same class is on the public record:
    ollama issue #16667 (an iGPU kept as "discrete" with an inflated
    shared-RAM size while the real dGPU is dropped, ~9x slower); note
    that issue #13212, sometimes pointed at for the disable flag, was
    traced to a distro packaging bug, not the engine. The failure
    recurred at engine upgrades -- three recorded recurrences. The cost
    of enumeration going wrong is not subtle: external evidence pegs a
    llama.cpp accidentally split across two GPUs at ~1 token/sec vs ~240
    correctly pinned to one [CITED, 2026-05; the source record preserves
    no finer locator]. CURE: pin devices explicitly and at the lowest layer
    available (disable the iGPU path, e.g. OLLAMA_IGPU_ENABLE=0, and pin
    CUDA_VISIBLE_DEVICES); RE-VERIFY THE PIN AT EVERY ENGINE UPGRADE as
    a standing checklist line, because upgrades reset the fight.
    [MEASURED 2026-06-09, three in-house recurrences; the issue locators
    and the 1-vs-240 figure are CITED external evidence]

T3. EMBEDDERS INHERIT CHAT-SIZED CONTEXTS. A 0.6B embedding model was
    found resident at 5.9 GB because a 32K num_ctx had been copy-pasted
    from a chat model's config; embedding models do not use generation
    context, so nearly all of that was dead KV allocation. Re-pinning
    the embedder's context small freed 4-5 GB with zero quality change.
    CURE: budget context PER ROLE, not per habit; an embedder's context
    only needs to cover its longest input. [MEASURED 2026-05/06]

T4. SYNTHETIC PROBES LIE. A 416-token synthetic test document cleared a
    reranker's batch limit; real pages tokenized denser (554 tokens) and
    blew it mid-run with HTTP 500s. CURE: before trusting any serving
    config, probe it with REAL payloads at real density -- synthetic
    smoke tests validate the path, never the budget. [MEASURED 2026-06
    incident]

T5. KEEP-ALIVE EVICTS SILENTLY, AND LOADING B EVICTS A. Default
    keep-alive timeouts unloaded a pinned model mid-run (a daemon
    restart also resets the setting), and loading a second large model
    silently evicted the first -- whichever model was touched most
    recently is resident. The next request pays the full reload.
    CURE: pin keep-alive explicitly (e.g. keep_alive=-1) as part of the
    serving config, not as a remembered step; treat "which models are
    resident right now" as a queryable fact, never an assumption.
    [MEASURED 2026-06/07 observations]

T6. REASONING MODELS LEAK THINK-BLOCKS INTO PARSERS. A reasoning-tuned
    MoE emitted its chain-of-thought inside think-markers before the
    answer; anything downstream that parsed the output as JSON choked on
    the preamble. CURE: strip reasoning blocks (keyed on the marker
    pair, model-agnostically, including an unclosed trailing block)
    UPSTREAM of every parser, and add the reasoning-trace case to the
    parser's tests -- the next model swap will re-present it.
    [MEASURED 2026-07-01]

T7. CONTEXT LIMITS FAIL SILENTLY. The serving stack accepts an
    over-budget context parameter without protest, and over-length
    inputs truncate silently rather than erroring. CURE: pin num_ctx
    explicitly to a figure your memory math supports, and prefer
    deliberate conservatism -- the source shop ran a 16K pin on a card
    with a cited ~147K ceiling and counted the stability worth far more
    than the headroom. [The silent-acceptance behavior is the engine's
    documented/observed shape; the 147K ceiling is CITED external]

T8. DETERMINISTIC WORK GETS RE-BOUGHT. An evaluation harness
    re-embedded identical queries and re-ranked identical windows across
    arms and repeats -- 6-12x redundant inference -- because nothing
    memoized. A content-hash memo at the client boundary (key: query +
    hash of exact inputs) cut wall time 2.9x with zero semantic change.
    CURE: in front of any deterministic model call (embedding,
    reranking, scoring), memoize on exact-input hash and log hit/miss
    counters as the audit trail. [MEASURED 2026-06-06]

## 4. The edges (what this cut does NOT know)

Stated so a reader does not assume coverage: the source record contains
no time-to-first-token or batch-sweep measurements; no embedding
throughput figures; no measured model-reload latency (the "~10-20 s"
sometimes quoted in-shop is an [ESTIMATE], never timed); no streaming
inter-token latencies; no power or thermal data; and no systematic
engine-version performance sweeps (only the trap-class recurrences in
T2). Where you need those, measure -- this cut cannot anchor you.

## Provenance

Derived from the serving record of one working solo-operator human+AI
build system, 2026-05-24 through 2026-07-02: the shop served a 30B-class
MoE planner, a 35B-class MoE reasoner, a 0.6B embedder, and a 0.6B
reranker on a two-GPU Windows box (RTX 5090 32 GB primary, RTX 3080
10 GB sidecar) under an ollama/llama.cpp-family stack, and logged
envelopes, probes, and incidents as they happened. Method: [MEASURED]
figures come from that log (nvidia-smi readouts, engine status listings,
timed real-payload probes, harness run logs); [DERIVED] figures are
arithmetic from the named architecture or from measured values; [CITED]
figures name external evidence the shop read but did not reproduce;
[PLANNING] figures were adopted for design and never deployed. Model
identities are given by class and family rather than by the shop's
internal names; the quantizations and file sizes are as served. Each
claim carries its tag inline; no claim rests on evidence outside the
record described here.

License: MIT. Copyright (c) 2026 intradyne.

----- END OF THE CUT -----
Nothing above this line ever changes. A newer cut supersedes this file
whole.

## The margin (yours; optional)

Local notes may be appended below, dated. They are INERT: they never
modify the claims above. On any conflict, the frozen claim wins for
citation; your margin wins for your local decisions. A margin note you
find yourself re-writing is a supersession signal -- look for, or ask
the source for, a newer cut. A natural use: your own measured anchors
(your GPU, your models, your dates), kept for your local decisions. The
claim set above is complete without anything you write here.
