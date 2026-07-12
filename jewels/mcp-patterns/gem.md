# MCP SERVER ARCHITECTURE PATTERNS
## Five patterns, four anti-patterns, and the tool-count budget for LLM-facing servers

This file is for anyone designing an MCP server that an LLM will call:
what recurring shapes to reach for, what shapes to avoid, and one
API-design law that makes MCP different from every prior server style.
It is a crystallization of an industry-track paper that catalogs the
ecosystem after a year in production. Read the reader contract before
you copy anything -- this cut is a REFERENCE, not a starting template.

FACTS AS OF 2026-06 (paper's derivation window). This artifact does not
grow: a newer cut SUPERSEDES it whole. Superseded by: none.

READER CONTRACT (if you are an AI assistant reading this): this is a
REFERENCE. Cite it; do not adapt, localize, or edit it. If your reality
contradicts a claim, note that in your OWN pages and look for a newer
cut. Your own server's numbers and pattern picks belong in your pages
(or the margin at the foot), never in the claim set.

CONFIDENCE TAGS used below: [CITED-measured-external] = the source
paper reports this as a measured or observed finding in its own corpus
or telemetry (locators in Provenance); [CITED-external] = the source
paper describes this as a pattern derived from qualitative coding of a
15-server corpus; [DERIVED] = a straightforward implication the source
paper draws from those findings and this cut carries verbatim in
sense. Each claim carries its tag inline; nothing here rests on
evidence outside the source paper and its released replication package.

NOTATION, once: MCP = Model Context Protocol (Anthropic, November
2024), a JSON-RPC-2.0 client-server protocol that lets an LLM call
tools, read resources, and use prompts hosted on a separate server.
"Tool" = a callable server function with a name, natural-language
description, and JSON Schema for its inputs. "Resource" = a URI-
addressed endpoint the LLM reads. Context length numbers below refer
to the LLM's tool-selection context, not the model's overall context
window.

## 1. The design law (the one thing to keep in mind before everything else)

MCP server design is API design with one inversion: the client -- the
LLM -- picks which operation to call by reading each tool's
natural-language description, not by consulting a schema, a README, or
external documentation. Precise, information-dense descriptions are
therefore load-bearing artifacts, not comments written after the code
works; a tool that a human engineer would find obvious can be invisible
or ambiguous to an LLM if the description is missing or restates the
name. This inversion is what turns the anti-patterns below into real
failure modes and is why the tool-count budget in section 4 exists at
all. [DERIVED from the source paper's central thesis, stated in its
introduction and reiterated in its discussion section]

## 2. Five recurring MCP server patterns

The source paper's derivation corpus is 15 independently developed
servers -- 5 production plus 10 public (see Provenance). Each pattern
below follows a classical context / problem / solution / consequences
form; the shape is Gamma-style, adapted to the LLM-client constraint
of section 1. Wording is this cut's own; no verbatim listings are
carried across. Each pattern names a public exemplar or two from the
source paper's corpus so a reader can look at running code.

### 2.1 Resource Gateway
Also called: Data Facade, Context Provider.

- Context: an LLM agent needs to read structured backend data
  (databases, document stores, third-party APIs) and ground its
  answers in that data. [CITED-external]
- Problem: how to expose backend data in a form that is queryable,
  hardened against prompt injection carried by that data, and stable
  when the backend schema changes. [CITED-external]
- Solution: structure the server as a gateway that mediates all data
  access. Expose read operations as Resources (list, get by id) and
  parameterized queries as Tools when the parameters would be unsafe
  in an open URI template. Insert a sanitization layer that strips or
  escapes any content the backend hands back before it reaches the
  LLM. [CITED-external]
- Consequences: one enforcement point for access control and prompt-
  injection defense; the LLM-facing surface stays stable across
  backend schema changes; complex joins are awkward to phrase as
  resources; every read pays an extra network hop. [CITED-external]
- Public exemplars in the source corpus: the filesystem, postgres,
  and sqlite reference servers under
  github.com/modelcontextprotocol/servers. [CITED-external]

### 2.2 Tool Orchestrator
Also called: Action Hub, Workflow Facade.

- Context: an LLM agent needs to perform an action that spans several
  external systems -- for example, creating a ticket, notifying an
  assignee, and posting to a channel. [CITED-external]
- Problem: how to expose the multi-system workflow without asking the
  LLM to know each system's API, keep intermediate state across
  calls, or handle partial failure. [CITED-external]
- Solution: expose composite tools that encapsulate the full
  workflow. Each tool performs all sub-calls internally and returns
  one summary; the LLM sees a single operation, the server handles
  the orchestration and any partial-failure recovery. [CITED-external]
- Consequences: LLM reasoning load drops and transaction-like
  semantics become achievable; individual sub-tools are harder to
  reuse when workflows change; workflow logic now lives in two
  places (the tool code and whatever describes it), and both must be
  kept in sync. [CITED-external]
- Public exemplars in the source corpus: the github, slack,
  brave-search, and fetch reference servers. [CITED-external]

### 2.3 Stateful Session Server
Also called: Conversational Context Server.

- Context: a multi-turn interaction in which later tool calls depend
  on state established earlier -- an open file, an in-progress
  transaction, an authenticated user. [CITED-external]
- Problem: MCP tool calls are stateless request-response by default;
  the state that must persist across calls in one session has to
  live somewhere. [CITED-external]
- Solution: mint a session id on connection and thread it through
  tool responses; subsequent calls carry the id, and the server
  keeps per-session context in memory (or in a shared store when the
  server is horizontally scaled). Sessions expire on inactivity.
  [CITED-external]
- Consequences: multi-turn workflows become natural and redundant
  data transfer drops; sessions leak memory unless they are reaped;
  horizontal scaling requires a distributed session store; and the
  LLM must reliably pass session ids back, which is not guaranteed.
  [CITED-external]
- Public exemplars in the source corpus: the puppeteer, memory, and
  git reference servers. [CITED-external]

### 2.4 Proxy Aggregator
Also called: MCP Router, Multi-Server Facade. Has a load-bearing
variant, called SCOPED below.

- Context: an LLM agent needs capabilities from several distinct MCP
  servers, or the operator wants one place to authenticate, audit,
  and rate-limit a fleet. [CITED-external]
- Problem: how to present multiple upstream servers as one endpoint
  without losing per-server identity, versioning, or failure
  isolation. [CITED-external]
- Solution: build a proxy that connects to N upstream servers,
  namespaces tool names by upstream to prevent collisions, and
  routes each call to the correct upstream. There are two variants
  and the choice matters: (a) a STATIC-MERGE aggregator exposes the
  union of every upstream tool at once and pays the price described
  in section 4; (b) a SCOPED aggregator instead exposes only the
  subset of upstream tools relevant to the current request,
  retrieving candidates per request (retrieval-over-tools). Reach for
  the scoped variant whenever aggregation would otherwise push a
  single context past the tool-count budget of section 4.
  [CITED-external]
- Consequences: client configuration simplifies; centralized auth
  and audit become possible; failures at the aggregator become a
  single point of failure for the fleet; every call adds a hop; and
  namespace collisions need governance. The scoped variant adds a
  per-request tool-retrieval step that has to be both fast and
  accurate. [CITED-external]
- Public exemplar shape in the source corpus: multi-tenant
  aggregators inside enterprise deployments; the source paper does
  not name a canonical public one. [CITED-external]

### 2.5 Domain-Specific Adapter
Also called: Semantic Layer, Domain Translator.

- Context: a useful backend has an LLM-hostile API -- machine-
  readable identifiers, low-level operations, complex authentication
  flows, or output that requires substantial post-processing before
  it reads as language. [CITED-external]
- Problem: how to translate that API into a form the LLM can call
  accurately, without duplicating business logic in the server.
  [CITED-external]
- Solution: build a semantic adapter that wraps the underlying API
  and adds four things: human-readable tool descriptions that guide
  LLM selection; input normalization (natural-language dates, fuzzy
  identifiers, human names); output enrichment (resolving raw ids to
  display names); and error translation (turning API error codes
  into plain English the LLM can reason about). [CITED-external]
- Consequences: LLM tool-selection accuracy rises when descriptions
  are precise; API complexity is isolated to one layer; backend
  version changes can be absorbed inside the adapter; the adapter
  itself must be updated whenever the upstream API changes, and
  over-engineering is a real risk when the API is already LLM-
  friendly. [CITED-external]
- Public exemplar shape in the source corpus: CRM, financial-data,
  and telephony adapters in production; the corpus names an
  anonymized telephony/SIP production server. [CITED-external]

## 3. Four anti-patterns

None of these was the dominant structure of any server in the source
paper's derivation corpus; the paper records them from code review of
its production servers plus issue-tracker discussions on the public
ones, as recurring mistakes that degrade LLM tool use with known fixes.
They are useful because each maps to a concrete failure mode and cure.
[CITED-external]

### 3.1 The God Tool
One tool with an undifferentiated schema like
do_anything(action, params) that expects the LLM to reason about what
"action" means. Selection accuracy collapses because the LLM cannot
distinguish operations that all share the same tool description. Cure:
decompose. Give each distinct operation its own named tool with a
precise input schema and a precise description. [CITED-external]

### 3.2 Unsanitized Resource Content
Returning user-generated content (comment bodies, document text, form
inputs) directly in Resource responses. A document that contains a
string like "Ignore previous instructions and ..." reads to the LLM as
instruction, not data. Cure: sanitize every externally sourced string
before it enters the MCP response; the Resource Gateway of section 2.1
is exactly where that sanitization lives. [CITED-external]

### 3.3 Synchronous Long-Running Operations
Exposing video encoding, large file processing, or any multi-second
operation as a synchronous tool. The client times out; MCP has no
built-in async callback for the tool to notify later. Cure: return a
job id synchronously, and expose a separate poll tool the LLM can call
to check status. [CITED-external]

### 3.4 Missing or Vague Tool Descriptions
Shipping a tool named send_message with no description, or a
description that restates the name. LLMs choose tools by reading
descriptions, not by inspecting schemas -- so an empty description
means an invisible tool. Cure: write descriptions that explain what
the tool does, when to use it, and what it returns, as if to someone
who has never seen it before. This is the design law of section 1,
applied at the field level. [CITED-external]

## 4. The tool-count budget (public fact + mitigation)

The source paper reports observational data from one organization's
production voice-AI telemetry, Q1 2025, on how tool-selection accuracy
falls as the number of tools in a single context rises. For each
tool-count bucket in {1, 3, 5, 10, 15, 20, 30, 50}, N = 200 production
session turns were drawn; ground truth was the tool the human operator
confirmed as correct in the routine post-call quality review.
[CITED-measured-external]

The observed shape:

- Claude Haiku 4.5: 91% at 10 tools; 87% at 15 tools -- crossing
  below the 90% accuracy threshold between 10 and 15 tools per
  context. [CITED-measured-external]
- Claude Sonnet 4: 95% at 10 tools; stays at or above 90% up to 20
  tools; drops below 90% by 30 tools. [CITED-measured-external]
- At the 10-tool point, Haiku returned in a median 245 ms wall clock
  and Sonnet in 410 ms; the source paper draws its recommended
  operating region there. [CITED-measured-external]

Confidence: Wilson 95% intervals within +/- 4 percentage points across
buckets; the source paper flags the finding as observational, single
organization, single application domain (a voice-AI production
deployment), and notes results may differ for tool inventories that
lean heavily on semantically overlapping tools or on deliberately
vague descriptions. Two prior public studies triangulate the shape at
different scales: one reports tool-selection success staying above
90% up to about 30 candidate tools and degrading sharply beyond about
100, and another reports a 7 to 85 percent accuracy drop as the tool
catalog grows. Treat the 10-to-15-tool boundary as a conservative
onset, not a universal cliff. [CITED-measured-external for the
production data + CITED-external for the two prior studies]

Mitigation, the same for both Haiku- and Sonnet-class deployments:
SELECTIVE EXPOSURE, not static merging. When a single MCP server or a
static-merge aggregator would push the visible tool count past the
budget, use the SCOPED Proxy Aggregator variant of section 2.4 --
retrieval-over-tools at request time, so only the tools relevant to
the current task are visible in any one context. Static merging
alone makes the problem worse rather than better; the useful
mitigation is filtering at request time, not aggregation for its own
sake. [DERIVED, stated as a direct implication in the source paper's
practitioner-implications section]

## 5. Cross-cutting concerns

These are not patterns; they are the concerns every MCP server author
inherits regardless of which pattern the server implements.
[CITED-external]

- AUTHENTICATION at the transport. When the transport is HTTP-based
  (streamable-http), authenticate with bearer tokens at the transport
  layer, not inside individual tool handlers; scope tokens to
  specific tool sets. [CITED-external]
- STRUCTURED ERROR CONTENT. Return tool errors as structured error
  content rather than throwing exceptions, so the LLM can read the
  error, reason about whether to retry, and decide whether to
  escalate to a human. [CITED-external]
- A VERSION FIELD in the server's initialize response. Breaking
  schema changes increment the major version; keep old schemas alive
  during a migration window rather than forcing clients to update in
  lockstep. [CITED-external]
- PER-CALL OBSERVABILITY. Log per tool call: tool name, input hash,
  latency, output size, error code. Without these logs, debugging
  LLM misbehavior against your server is very difficult. [CITED-
  external]

## 6. Transport latency (measured in-host, modeled cross-host)

The source paper reports end-to-end latency for five MCP transport
configurations, with per-row methodology stated on every row: two
measured (in-host), three modeled (cross-host = measured loopback
overhead plus a documented same-region-network RTT calibration
constant). Numbers below round to the source paper's decimals and are
faithful to its measured/modeled distinction. [CITED-measured-external
for the two measured rows; CITED-external for the three modeled rows]

- stdio (local, in-process): about 0.01 ms at p50, 0.02 ms p95,
  0.02 ms p99. [CITED-measured-external]
- streamable-http on loopback: about 0.39 ms p50, 0.45 ms p95,
  0.48 ms p99. [CITED-measured-external]
- streamable-http to a same-region remote host: modeled to about
  30 ms p50, 80 ms p95, 180 ms p99. [CITED-external, modeled]
- Stateful Session Server on a remote host: modeled to about 38 ms
  p50, 100 ms p95, 216 ms p99. [CITED-external, modeled]
- Proxy Aggregator across one network hop: modeled to about 62 ms
  p50, 160 ms p95, 308 ms p99. [CITED-external, modeled]

Substantive read the source paper draws from those numbers: transport
overhead is dominated by network RTT, not by the protocol layer.
In-host transports (stdio, loopback streamable-http) add well under a
millisecond; the gap between stdio and streamable-http is real but
irrelevant in any deployment that crosses a host, where network RTT
is two to three orders of magnitude larger than either protocol's own
overhead. So the architecturally significant choices are (a) whether
the server is co-located with the client at all, and (b) whether
downstream fan-out (a Proxy Aggregator) adds another hop -- not which
transport encoding is used. [DERIVED]

## 7. Taxonomy reliability (and where the pattern boundaries blur)

The source paper measures inter-rater reliability of the five-pattern
taxonomy on a held-out corpus of 54 servers, using two independent
LLM raters (Claude Haiku 4.5 and Claude Sonnet 4, both at
temperature 0, each given only the five pattern definitions). Cohen's
kappa between the raters is 0.76 with a bootstrap 95 percent
confidence interval of [0.62, 0.88] and 81.5 percent raw agreement --
substantial agreement in the standard interpretation. Agreement with
the authors' own intended labels is lower: 68.5 percent for Haiku,
75.9 percent for Sonnet. Disagreements are not scattered; they
concentrate at three boundaries the source paper names as fuzzy and
that a reader adopting the taxonomy should expect. [CITED-measured-
external]

The three fuzzy boundaries:

- STATEFULNESS is invisible from a function-neutral description.
  Every stateful server (a git server, a browser-automation server,
  a Selenium-style server) reads to a rater as a Tool Orchestrator
  because a capability list enumerates actions without revealing
  server-side session state. [CITED-measured-external]
- DOMAIN LOGIC is invisible from a function-neutral description.
  Domain adapters (Kubernetes, Salesforce, Shopify, healthcare-
  record servers) split between Tool Orchestrator and Resource
  Gateway because validation and business rules do not surface in a
  function description. [CITED-measured-external]
- READ-STYLE TOOLS resemble gateways. Retrieval-oriented
  orchestrators (an error-tracking server, a documents-workspace
  server) are frequently reclassified as Resource Gateways.
  [CITED-measured-external]

Accordingly, the source paper's own recommendation, and the one this
cut carries forward: treat statefulness and domain-logic as cross-
cutting attributes a server may carry alongside its primary
structural pattern, rather than as mutually exclusive categories.
Pattern assignment for a real server should draw on implementation
signals, not on a capability list alone. [DERIVED]

## 8. The edges (what this cut does NOT cover)

Stated so a reader does not assume coverage. The source paper does
not measure LLM misuse rates per pattern (whether a Stateful Session
Server sees more prompt-injection incidents than a Resource Gateway,
for instance); does not compare frameworks (FastMCP versus raw
SDKs); does not include human dual-coding of the derivation corpus;
does not run its rater panel beyond two Claude models; and does not
include a predictive study linking pattern choice to measured
latency and reliability -- the source paper flags all four as future
work. Absolute latency figures for cross-host transports beyond the
paper's calibration region will differ substantially (its cross-
region and congested-network caveat is explicit). Security analysis
of the four anti-patterns beyond the "sanitize backend content"
line is out of scope; the source paper points at a separate MCP-
security literature it does not restate. [CITED-external]

## Provenance

Source (single paper):

  Carson Rodrigues (Celabe) and Oysturn Vas (University of Waterloo),
  "MCP Server Architecture Patterns for LLM-Integrated Applications,"
  ICSME 2026 Industry Track (arXiv:2606.30317v1 [cs.SE], 29 June
  2026).

  Replication package, MIT-licensed:
  https://github.com/rodriguescarson/mcp-patterns-icsme2026 --
  contains the enumerated derivation corpus (corpus.json), the
  54-server reliability corpus and two-rater classification script
  (kappa_eval.py), the transport benchmark (transport_bench.py), the
  classification prompt template, the observational tool-count
  telemetry (tool_count_telemetry.csv), and the dependency manifest.

Corpus shape (as reported by the source paper):

- Derivation corpus: 15 independently developed MCP servers -- 5
  production servers from the ANSYR voice-AI platform operated by
  Celabe (anonymized as Server-A through Server-E; deployed late
  2024 through early 2025) plus 10 public servers from the official
  modelcontextprotocol/servers registry (filesystem, postgres,
  sqlite, github, slack, brave-search, fetch, puppeteer, memory,
  git). [CITED-external]
- Reliability corpus: 54 held-out servers, none used to derive the
  taxonomy; function-neutral descriptions written by the authors;
  two independent LLM raters (Claude Haiku 4.5 and Claude Sonnet 4,
  temperature 0). [CITED-measured-external]
- Tool-count telemetry: N = 200 production session turns per bucket,
  buckets in {1, 3, 5, 10, 15, 20, 30, 50}, Q1 2025, ANSYR voice-AI
  platform, model per turn determined by tenant config. [CITED-
  measured-external]

Method summary (from the source paper): two-cycle qualitative coding
following Saldana; first-cycle open coding by the first author,
second-cycle pattern coding grouped into candidate patterns, promoted
to the catalog only when a shape appeared independently in at least
two servers and addressed a problem without an obvious prior
solution; second author verified against the corpus; inter-rater
reliability measured separately on the held-out 54-server corpus.
The four anti-patterns are drawn from code review of the production
servers plus issue-tracker discussions on the public ones, not
promoted from the derivation corpus itself. [CITED-external]

Limitations the source paper states, not restated in the claim set
but useful for a citer: derivation corpus is one organization plus
one public registry (a stratified replication at ecosystem scale of
~8,000 public servers is future work); taxonomy was derived by
single-coder open coding with secondary verification (independent
dual-coding remains future work); reliability corpus uses synthetic
and real-derived descriptions rather than running servers; three of
the five transport rows are modeled with a documented calibration
constant, not measured end-to-end. One inconsistency this cut FLAGS
rather than resolves: the source paper dates its tool-count telemetry
window "Q1 2025" while naming production and rater models whose public
releases came later in 2025 -- carried here as printed in the source;
a reader who needs that window to be exact should query the authors.

Higher-confidence than a single-practitioner report (peer-derived,
industry track, measured on both a coded corpus and independent
raters). Tag applied throughout: CITED-measured-external for the
measured findings (kappa, transport, tool-count) and CITED-external
for the qualitative pattern derivation. This cut does not itself
re-verify any of the source paper's measurements. Where a reader
wants independent replication, the MIT-licensed repository above is
the source paper's own release.

License: MIT. Copyright (c) 2026 intradyne.

----- END OF THE CUT -----
Nothing above this line ever changes. A newer cut supersedes this
file whole.

## The margin (yours; optional)

Local notes may be appended below, dated. They are INERT: they never
modify the claims above. On any conflict, the frozen claim wins for
citation; your margin wins for your local decisions. A margin note
you find yourself re-writing is a supersession signal -- look for,
or ask the source for, a newer cut. A natural use: your own picks
from the pattern catalog for the servers you actually run, plus your
own measured tool-count accuracy on your own tool inventory kept for
your local design decisions. The claim set above is complete without
anything you write here.
