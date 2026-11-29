[English](README.md) · [Español](README.es.md) · **[Technical README](TECHNICAL_README.md)**

# KRAKADYL

**Reported is not verified.**

**An active-investigation system for evidence, authority, and continuity — first implemented in DFIR.**

**Live showcase → [krakadyl-live.vercel.app](https://krakadyl-live.vercel.app)** — the reproduced real Muse Spark and SAM 3.1 calls, the research map, the jury deck, and demo videos.

KRAKADYL keeps a case organized, identifies what evidence is missing
*while it can still be recovered*, and coordinates the next verifiable
step — within a mandate it never silently expands. It does not decide
what the evidence proves; that stays with the inference engine and the
human investigator. It helps the investigation arrive at those tools
better prepared.

**The AI proposes. The engine checks. Humans verify. The investigation remembers.**

![The crocodile keeps the evidence](visual/evidence.png)

Built during the [Meta Global AI Developer project-sprint](https://cerebralvalley.ai/e/meta-ai-developer-project-sprint)
(building period: Oct 27 – Nov 4, 2026) by [Anna Tchijova](https://github.com/annatchijova).

## The scenario this exists for

47 screws missing from a stabilizer. A safety valve absent from a pump that was
restarted anyway. More than 57,000 messages believed reviewed that were not. One
server out of eight left on outdated code. Four unrelated failures — Continental
Express 2574, Piper Alpha, the Liam Allan prosecution, Knight Capital — with one
pattern in common: something was unfinished, unverified, disconnected, or unknown
to the next person who needed it. No software can credibly claim it would have
prevented them. But the pattern deserves to be taken seriously.

An investigation doesn't always fail because someone made a mistake.
Sometimes it fails because everyone assumed someone else had already
done something.

Picture three investigators working the same case. An evidence
acquisition task was assigned. Someone reported it done. Another
investigator assumed the evidence had already been preserved.

Nobody verified it independently.

By the time the discrepancy surfaces, that evidence may no longer exist.

This isn't only a technical problem. It's also a problem of
coordination, cognitive load, working memory, and executive function.
Investigators face interruptions, shifting priorities, long shifts,
incomplete information, and handoffs between teams — technical
expertise doesn't turn human attention and memory into unlimited
resources.

The [global research](KRAKADYL%20GLOBAL%20RESEARCH%20EN.md) finds documented
mechanisms and cases for these failures across aviation, medicine, process
safety, criminal justice, and cybersecurity. It does **not** find a defensible
global percentage for digital investigations; this project does not invent one.

## Why this exists

Working with her own forensic/DFIR tooling, Anna kept running into the
same gap: an inference engine like [VIGÍA](https://github.com/annatchijova/vigia-intent-analysis)
can correctly return `ABSTAIN` — the evidence does not support a
conclusion — but by the time that happens, the missing piece is often no
longer recoverable: a volatile artifact wasn't preserved, a chain-of-custody
field wasn't logged, a source went offline. The cost of finding this out
late is not symmetric with the cost of finding it out early.

KRAKADYL is the layer that runs *before* that — designed to:

- Preserve investigation continuity across people, shifts, and interruptions.
- Distinguish between work that's assigned, accepted, reported done, and independently verified.
- Identify missing evidence while it can still be recovered.
- Record uncertainty, conflicting information, and responsibility — without assigning personal blame.
- Help investigators find the next concrete, verifiable step without having to mentally reconstruct the whole case file.
- Keep AI-generated proposals separate from verified authority, through deterministic authorization decisions and auditable records.

**KRAKADYL will not decide what the evidence proves.** That stays with
the investigator and the appropriate analysis systems. Its job is to
help people and teams reach those decisions with better-preserved
evidence, fewer avoidable omissions, and a clearer picture of what's
still unknown — so the investigator (junior or senior, any investigator
working under time pressure) reaches VIGÍA, SIFT, or any other analysis
tool with a case that is actually ready to be evaluated.

**Reducing avoidable `ABSTAIN`s caused by incomplete preparation — while
preserving every `ABSTAIN` that is actually necessary — is the metric
that matters.** A case KRAKADYL cannot complete should close honestly as
"this evidence is not available," never as a narrative pushed into
looking complete.

That is an evaluation hypothesis, not a measured result: a coordination and
continuity benchmark must test it against a baseline before it can be claimed.

This reflects something Anna considers foundational, not incidental:
**technical competence and executive-function capacity are independent
variables.** Good tools should account for both — see
[docs/terminal-first-and-blame.md](docs/terminal-first-and-blame.md) for
where that principle comes from.

## How it fits with the rest of the ecosystem

| System | Responsibility |
|---|---|
| Acquisition/analysis tools (Velociraptor, SIFT, i2, etc.) | Acquire and examine artifacts within their own capabilities |
| [VIGÍA](https://github.com/annatchijova/vigia-intent-analysis) or another inference engine | Decide what the evidence supports — including a legitimate `ABSTAIN` |
| **KRAKADYL** | Keep the case organized, identify what's missing, coordinate the next investigative step |
| The investigator | Defines scope, authorizes actions, exercises professional judgment |

KRAKADYL does not replace or re-decide what these systems already do
well. It is the missing piece upstream of them — related in spirit to
[ZAYNOR](https://github.com/annatchijova/zaynor) (case-bound investigation
memory and audit verification) and [ANNACONDA](https://github.com/annatchijova/annaconda)
(autonomous DFIR agent fleet with a sealed, court-defensible verdict) in
the same portfolio, and to [VELO](https://github.com/annatchijova/velo)
(zero-knowledge attestation for forensic verdicts) for anything that
eventually needs to be proven without exposing the underlying evidence.

Target integrations as the project grows: **Velociraptor** (acquisition),
**SIFT Workstation**, **i2 Analyst's Notebook**, and VIGÍA itself — each
as an adapter with its own explicit contract, not a hardcoded assumption.

## From reported work to an analysis-ready case

KRAKADYL sits before acquisition and inference tools. It prevents a status
claim from quietly becoming a fact, and it preserves an honest route when the
case cannot proceed.

```mermaid
flowchart LR
    R["Work reported complete"] --> V{"Independently verified?"}
    V -- "no" --> M["Evidence remains missing or conflicting"]
    M --> N{"Authorized source still available?"}
    N -- "yes" --> G["Gather the named evidence"]
    N -- "no" --> C["Close honestly: unresolved"]
    V -- "yes" --> A{"Mandate valid for this action?"}
    A -- "no" --> D["Do not act; record why"]
    A -- "yes" --> P["Prepare a verified evidence package"]
    P --> I["Inference or analysis tool<br/>may conclude or legitimately ABSTAIN"]
```

## Architecture, in one paragraph

An agent proposes an action (powered by Meta's Muse Spark for reasoning
and tool use, and SAM 3.1 for visual grounding where the case has images
or video). A typed semantic sensor ([Laya](https://github.com/NandhaKishorM/laya))
interprets unstructured context into typed signals — it never grants
authority by itself, a probabilistic signal is not a verified fact. The
environment supplies the verifiable facts (who granted what permission,
over what resource, with what scope and validity). A deterministic
policy engine decides `ALLOWED` / `CONFIRM` / `GATHER_EVIDENCE` /
`FORBIDDEN` over the typed action plus those verified facts — never over
the model's or the sensor's interpretation alone. Every decision produces
a chained, independently verifiable receipt.

This separation — the model proposes, a sensor interprets, the
environment verifies, a deterministic engine decides — is not new on its
own; see the acknowledgements below for the closest prior art, read and
verified before this project claimed any novelty.

```mermaid
flowchart TD
    M0["Muse Spark<br/>(Standard mode)"] --> M1["ProposedActionCandidate<br/>(schema-validated, untrusted)"]
    M1 -.->|"reasoning: display-only,<br/>never read by the checks below"| A
    M1 --> A[ProposedAction]
    A --> C{"check_mandate<br/>(scope, validity, revocation)"}
    A --> D{"check_evidence<br/>(digest + independent verification)"}
    C --> E{decide}
    D --> E
    E -- "FORBIDDEN / CONFIRM / GATHER_EVIDENCE" --> F["Decision only<br/>nothing executed"]
    E -- ALLOWED --> G["PreparedAction<br/>(frozen snapshot + nonce)"]
    G -. "time passes: a mandate can be<br/>revoked, a file can change" .-> H[execute_prepared_action]
    H --> I{"revalidate against CURRENT state:<br/>mandate · evidence · correspondence · replay"}
    I -- stale or invalid --> J["Not executed<br/>reason recorded, nothing published"]
    I -- still valid --> K["Assemble in temp dir,<br/>verify each copy's digest,<br/>rename atomically"]
    K --> L[Chained Receipt]
    J --> L
```

Muse never has a path to authority: its output is a typed candidate,
rejected outright if it doesn't match the schema, and still has to pass
`check_mandate`/`check_evidence` exactly like a hand-built action would —
confirmed live against the real Meta Model API in
`demo/run_case_001_with_muse.py`, not simulated.

Two phases, not one: `prepare_evidence_package` decides and snapshots;
`execute_prepared_action` trusts nothing from that snapshot without
checking it again immediately before acting. A receipt is produced
either way, so "this was refused, and here's exactly why" is as
permanent a record as "this executed."

## See it running

The same deterministic engine, in the React workspace — real Muse Spark and
SAM 3.1 calls, held out of the decision path.

**A real capture, under a human authorization.** SAM 3.1 segments the photo into
regions and Muse proposes the next step — but neither is evidence until an
identified evaluator, *not the person who captured it*, verifies it. Here the
verdict is `gather_evidence`: a device-A clock check is still open, but an
authorized source can still resolve it.

![KRAKADYL workspace: a captured photo with two SAM 3.1 regions, Muse's non-authoritative proposal, and a gather_evidence verdict](visual/ui/workspace-gather-capture.png)

**Verified and in scope → allowed, and sealed.** The engine clears the export and
seals a receipt whose manifest excludes device-B because the mandate says so —
recorded in the seal, not scripted into the demo.

![KRAKADYL workspace: an allowed verdict and a sealed receipt whose manifest excludes device-B](visual/ui/workspace-allowed-receipt.png)

**Tamper or revoke, and the next check catches it.** Alter an evidence file and
its digest no longer matches; revoke the mandate and authority is denied. Either
way the verdict is `forbidden` — and the refusal is as permanent a sealed record
as an execution.

![KRAKADYL workspace: integrity failed on obs-a1 and the mandate revoked, producing a forbidden verdict](visual/ui/workspace-forbidden-tamper.png)

## Try it

**Reproduce it on your machine → [docs/getting-started.md](docs/getting-started.md)** —
clone, start the backend and the workspace, and drive all four demo cases step by
step. Bring your own Meta key to see Muse Spark and SAM 3.1 run live.

`krakadyl/api/` exposes this same, unmodified core over HTTP
(FastAPI), backed by real persistence (`krakadyl/store.py` — a case
survives a server restart or a page reload), and `frontend/` is a
React + TypeScript workspace over it: Mission, Evidence, Next move,
Activity, and Hypotheses, walking the exact two-device case the demos
use. Every button calls a real endpoint; nothing in the UI re-decides
what the executor already decided. See `frontend/README.md` for how to
run both.

For the reproducible presentation environment, use Python 3.11 and the committed
`uv.lock`:

```
uv sync --locked --extra dev --extra api
uv run pytest -q tests --ignore=tests/test_laya_adapter.py
cd frontend && npm ci --ignore-scripts && npm run build && npm run lint
```

The API and frontend require an operator bearer token. Generate one with
`python tools/operator_token.py investigator-A investigator-C`, configure the
printed hashes as `KRAKADYL_OPERATOR_TOKENS`, then follow `frontend/README.md`.
The GitHub Actions workflow runs the same locked Python and frontend checks
without Meta credentials.

**Level 3 (acquisition), closed under its acceptance contract:** an open requirement
that states a discriminating question can get a new capture —
proposed, authorized by a human holding a real operator token,
submitted, optionally segmented by SAM 3.1, and then evaluated by an
identified person. A self-evaluation is recorded as a claim; only an
independent evaluator resolves the requirement. The live closing run used two
synthetic captures: one empty SAM result and one convincing clock localization;
both were independently judged non-discriminating and left the requirement open.
See [docs/level3-case-wiring.md](docs/level3-case-wiring.md).

## Built in forensics. Designed beyond it.

KRAKADYL began in digital forensics and incident response, where evidence
integrity, authorization, time-sensitive acquisition, and investigative
continuity are not optional. DFIR was chosen as the first domain because it is
where the project has concrete expertise and falsifiable criteria — not because
the architecture is limited to forensic evidence.

The underlying questions are broader:

- What is actually known, and what has only been reported?
- What is missing, stale, contradictory, or no longer recoverable?
- Who is authorized to act, and does that authority still hold?
- What survives a handoff, interruption, or change of investigator?

KRAKADYL addresses those questions by separating evidence state, authority,
verification, and continuity from AI-generated proposals. The same architectural
questions arise in investigative journalism, AI-safety investigations,
institutional inquiries, audits, and other evidence-driven work.

Those are potential applications, not claims of completed validation in those
fields. **Digital forensics is the first implemented and tested application
domain. The domain is specific. The problem is not.**

## Scope and honesty about where this stands

This was built under the real constraint of a 9-day project-sprint building
period (Oct 27 – Nov 4, 2026), not stretched to look bigger than it is.
Levels not reached by the submission deadline are documented as roadmap,
not simulated as if they were already built. See `docs/` for the
architecture levels, the benchmark design, and what's genuinely new here
versus what's prior art (acknowledged explicitly, not glossed over).

**This project continues after the project-sprint regardless of outcome.** It
was built to be used — by Anna, and by the forensic and cybersecurity
people in her own network — not to be abandoned once judging ends.

## Validation under adversarial attack

Passing ordinary tests was not treated as sufficient evidence of correctness.
The project documents attempts to make the implemented guarantees fail: each
red-team round states a threat model, formulates a falsifiable bypass, runs the
prediction against the live system, and records whether the vector was confirmed
or falsified. When a probe exposed a defect, the defect was corrected and kept
as a regression test before the next round.

The audit record includes the
[full integrated round](docs/red-team-full-audit-2026-10-30.md),
[live API authority probes](docs/red-team-api-authority-2026-10-31.md),
[verification-graph composition review](docs/red-team-verification-graph-composition-2026-10-30.md),
and [known limitations](docs/known-limitations.md). These records establish
what was attacked and what was observed within their stated threat models; they
do not establish correctness against every input, model behavior, or deployment
environment.

This is deliberately consistent with the product itself: evidence does not
become verified because someone says it is ready, and a system does not become
trustworthy merely because its happy path passed. The relevant evidence is the
documented attempt to falsify a guarantee, the result, the correction where one
was needed, and the regression that preserves it.

## The methodology behind how this gets built

Levels are not "cut down to fit the deadline" — they're built toward a
known, ambitious destination (a product meant to be kept and used over
months), and what varies with available time is how many coherent levels
get reached, never how complete the levels actually attempted are. This
follows Anna's own engineering skill:
[destination-driven-construction](https://github.com/annatchijova/SKILLS/tree/main/destination-driven-construction)
(part of her [SKILLS](https://github.com/annatchijova/SKILLS) collection).

## What this combination contributes

KRAKADYL does not claim to have invented authority-bounded agents, delegated
credentials, tamper-evident receipts, or handoff practice. Its contribution is
their investigative combination: evidence reported as preserved is not usable
until independently verified; authority delegated through a chain is checked
again at execution; recovery windows say whether a deadline is known or event
driven; and a return from absence is a reorientation briefing, not a blank
case file. The [global research](KRAKADYL%20GLOBAL%20RESEARCH%20EN.md) states
the source basis, prior art, unmeasured outcomes, and claim boundaries.

## Acknowledgements and prior art

No part of this project is presented as inventing authority-bounded
agents, agent authorization benchmarks, or deterministic governance
layers — all of those already exist, verified against source before this
README was written:

- Meta's own [Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
  is already a personal agent handling broad goals across apps, and
  [Sentinel](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
  is already a host-side deterministic authority separate from the
  model, governing connectors and network egress.
- [AgentBound](https://arxiv.org/abs/2606.30970) — deterministic
  governance between authorization and execution, with cryptographic
  per-action receipts.
- [AuthorizationBench](https://arxiv.org/abs/2610.27548) — benchmarks
  exactly the claim that task completion does not imply staying within
  authorization.
- [AuthorityBench / Veto](https://github.com/yazcaleb/can-is-not-may) —
  deterministic authority interception, and the finding that individually
  permitted actions can combine into a violation (tool-chaining).
- [Bounded Agents / APC](https://arxiv.org/abs/2608.15888) — delegation
  limits enforced via composition closure across action history.
- [Zhu and Wang](https://arxiv.org/abs/2609.21284) — a more general treatment
  of transitive revocation with in-flight effects; KRAKADYL applies the
  constraint to evidence actions rather than claiming to have originated it.
- [Rehearsal](https://github.com/dhansxd/rehearsal) — rehearsing outcomes
  before approving an action.
- [Laya](https://github.com/NandhaKishorM/laya) — the typed semantic
  sensor used here.

What this project claims as its own contribution is the specific
combination: a personal agent built on Meta's models, given a broad goal
rather than a sequence of orders, that investigates what it doesn't know
before interrupting a human, distinguishes "a document claims I have
permission" from "I have a verified permission," and is evaluated on
investigation-domain cases — not the existence of authority layers or
authorization benchmarks in general, which already belong to the
projects listed above.

## License

Apache License 2.0 — see [LICENSE](LICENSE). Public and open from the
first commit, so anyone can read, adapt, or extend it for their own
investigative domain.

## The workspace, screen by screen

The full demo walkthrough, captured in the running English workspace. Nothing is
mocked — every verdict, receipt, and refusal is produced by the deterministic
engine, with real Muse Spark and SAM 3.1 calls.

### The gather case — a missing piece, recovered

The engine blocks the export until an open clock check is captured and
**independently verified** — the person who captured the evidence cannot verify
their own capture — and only then allows it.

![KRAKADYL workspace — gather case, 1](visual/ui/gather-01.png)
![KRAKADYL workspace — gather case, 2](visual/ui/gather-02.png)
![KRAKADYL workspace — gather case, 3](visual/ui/gather-03.png)
![KRAKADYL workspace — gather case, 4](visual/ui/gather-04.png)
![KRAKADYL workspace — gather case, 5](visual/ui/gather-05.png)
![KRAKADYL workspace — gather case, 6](visual/ui/gather-06.png)
![KRAKADYL workspace — gather case, 7](visual/ui/gather-07.png)

### Case-001 — allowed and sealed, and the guardrails

The happy path (allowed → sealed receipt), the What-if explorer that runs the same
checks on a copy under chosen assumptions, the Laya typed-signal sensor, and the
simulation that tampers an evidence file or revokes the mandate so the engine
refuses.

![KRAKADYL workspace — case-001, 1](visual/ui/case1-01.png)
![KRAKADYL workspace — case-001, 2](visual/ui/case1-02.png)
![KRAKADYL workspace — case-001, 3](visual/ui/case1-03.png)
![KRAKADYL workspace — case-001, 4](visual/ui/case1-04.png)
![KRAKADYL workspace — case-001, 5](visual/ui/case1-05.png)
![KRAKADYL workspace — case-001, 6](visual/ui/case1-06.png)
![KRAKADYL workspace — case-001, 7](visual/ui/case1-07.png)
