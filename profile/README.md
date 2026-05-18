# AIEP

> **An open evidence and verification layer for AI agents, websites, SaaS products, and digital workflows.**

AIEP — **Architected Instruction & Evidence Protocol** — gives digital systems a structured way to show what evidence their outputs came from.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/Phatfella/AIEP/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/website-aiep.dev-blue)](https://aiep.dev)
[![Contact](https://img.shields.io/badge/contact-aiep%40phatfella.com-lightgrey)](mailto:aiep@phatfella.com)

**[aiep.dev](https://aiep.dev) · [Specification library](https://aiep.dev/specs) · [Machine interface](https://aiep.dev/.well-known/aiep/) · [Patents](https://aiep.dev/patents)**

---

## The Problem

AI systems are becoming more capable, but trust, provenance, and auditability remain unsolved at the infrastructure level.

Common problems:

- AI answers that cannot be traced back to exact sources
- Websites that humans can read but machines struggle to interpret reliably
- SaaS platforms that generate outputs without a clear evidence trail
- Compliance records assembled after the fact rather than built into the workflow
- Source material that changes without systems noticing
- Decisions that cannot be replayed or independently checked

---

## What AIEP Does

AIEP provides patterns, schemas, and tools that let systems produce records which can be:

- canonicalised and hashed
- linked to source evidence
- exposed to machines and AI crawlers
- replayed and independently verified
- audited without access to model weights

In simple terms, AIEP helps a system say:

> *"This output came from these sources, captured at this time, in this form, with this hash."*

---

## Who Is Behind AIEP

AIEP was created by **Neil Grassby**, a UK Chartered Surveyor with more than 30 years of experience in construction, project management, quantity surveying, contract administration, claims, and dispute-heavy workflows.

The idea came from a real-world problem. In construction, decisions scatter across emails, PDFs, drawings, spreadsheets, meeting notes, WhatsApp messages, site photos, and verbal instructions. When something goes wrong, the question is never simple:

> *"What can we prove happened, when did it happen, who knew, what evidence exists, and what decision was made from it?"*

AIEP was written to bring that same evidence-first discipline into AI systems, websites, SaaS platforms, and automated workflows.

**Phatfella Ltd** is the company developing and publishing AIEP software, specifications, schemas, and developer tools. Phatfella is open to conversations with developers, contributors, commercial partners, strategic investors, SaaS platforms, AI infrastructure companies, and potential acquirers who see value in building around a verifiable evidence layer for AI.

---

## Repositories

| Repo | Purpose | Status |
|---|---|---|
| [AIEP-MIRROR](https://github.com/Phatfella/AIEP-MIRROR) | Publishes machine-readable mirror pages and `.well-known/aiep` discovery metadata for websites | Public |
| [AIEP-HUB](https://github.com/Phatfella/AIEP-HUB) | Public developer website and protocol explainer | Public |
| [AIEP-HUB-VALIDATOR](https://github.com/Phatfella/AIEP-HUB-VALIDATOR) | Validates AIEP endpoints, mirror pages, and schema conformance | Public |
| [AIEP-SCHEMAS](https://github.com/Phatfella/AIEP-SCHEMAS) | Canonical JSON schemas for AIEP records | Public |
| [AIEP-MINER](https://github.com/Phatfella/AIEP-MINER) | AIEP applied to autonomous hardware control — evidence-bound decision cycles on physical devices | Public |
| [AIEP-VALIDATOR](https://github.com/Phatfella/AIEP-VALIDATOR) | Protocol compliance validator | Public |
| [AIEP-GENOME-SDK](https://github.com/Phatfella/AIEP-GENOME-SDK) | Baseline SDK for building AIEP-compliant products and agents | Public |
| PIEA | Evidence-first AI assistant demonstrator | Coming soon |
| AIEP-FORECAST | Construction workflow demonstrator — instructions, notices, evidence, audit records | Coming soon |

---

## Suggested Starting Points

**For developers** — start small. Add AIEP records, mirror pages, or evidence hashes to one existing project.

```text
AIEP-MIRROR
AIEP-SCHEMAS
AIEP-HUB-VALIDATOR
```

**For AI agent builders** — bind outputs to sources and make retrieval inspectable.

```text
AIEP-GENOME-SDK
AIEP-SCHEMAS
AIEP-MINER
```

**For SaaS platforms** — add evidence-aware records, audit trails, and machine-readable product metadata.

```text
AIEP-GENOME-SDK
AIEP-SCHEMAS
AIEP-HUB-VALIDATOR
```

**For strategic partners** — AIEP is open to technical collaboration, commercial licensing, enterprise adoption, and acquisition discussions where the partner can help accelerate serious adoption at scale.

---

## Example Record

```json
{
  "source_url": "https://example.com/source",
  "captured_at": "2026-05-18T10:00:00Z",
  "content_hash": "sha256:e3b0c44298fc1c149afb...",
  "claim": "Output was based on this source",
  "record_type": "evidence_event"
}
```

The goal is not complexity. The goal is to make evidence easier to carry through software.

---

## Why This Matters Now

The market for verifiable AI, machine-readable web infrastructure, and auditable agent systems is early and growing fast. AIEP is a protocol-level position in that market — open enough to attract developers, structured enough to support serious commercial adoption.

AIEP may be relevant if you are building, investing in, or acquiring technology around:

- AI agents and retrieval-first systems
- Machine-readable websites and crawler endpoints
- SaaS audit trails and compliance workflows
- Evidence rails and source verification layers
- Governed document ingestion and regulated industry software
- Enterprise AI assurance and governance tooling

---

## Current Status

AIEP is early, active, and developer-focused. Some repositories are working tools. Some are reference implementations. Some are demonstrators. All are open for inspection, contribution, and adoption.

Current focus: developer adoption · technical partnerships · public mirror adoption · AI crawler compatibility · commercial pilots · strategic conversations.

---

## Partnership and Commercial Enquiries

Phatfella is open to conversations with:

- developers who want to contribute or build on AIEP
- SaaS companies that want to test or adopt the protocol
- AI agent teams that need evidence rails
- infrastructure companies building AI trust layers
- enterprise teams exploring verifiable AI
- investors interested in protocol-level AI infrastructure
- strategic acquirers or commercial partners who can help scale adoption

AIEP can be explored through open-source adoption, technical collaboration, pilot projects, enterprise licensing, or wider strategic partnership.

```
aiep@phatfella.com
```

---

## Design Principles

AIEP should be: simple to start · strict when verifying · schema-first · evidence-first · hash-aware · easy to inspect · useful without permission · compatible with existing stacks.

---

## License

Apache-2.0 — see [github.com/Phatfella/AIEP](https://github.com/Phatfella/AIEP)

---

*AIEP helps developers build AI agents, websites, SaaS products, and workflows that can show what evidence they used, when they used it, and how an output can be checked.*

AIEP defines how an AI substrate admits evidence, makes decisions, and produces verifiable records — with every step cryptographically bound, immutable, and independently replayable.

All repositories in this organisation implement published open-source specifications. The core protocol is defined in UK patent GB2519711.2.

---

## What AIEP Is

Most AI systems reason by prediction. AIEP reasons by evidence.

Every conclusion an AIEP-governed substrate reaches is derived from a specific set of admitted evidence artefacts, each with a canonical hash. The reasoning chain is recorded in an append-only ledger. Any third party can replay the evidence and verify they reach the same conclusion — without access to model weights, without trusting any intermediary.

This produces three properties no prediction-based system can guarantee:

**Deterministic replayability.** Given the same evidence set and schema version, any node produces the same canonical output. Cross-node equivalence is cryptographically verifiable.

**Provable completeness.** The substrate records not only what evidence it has, but cryptographic proof of what it lacks. A time period with no evidence gets a committed NegativeProofRecord. Absence is proven, not merely asserted.

**Governance-bound operation.** Every output is a function of architecture, capability, and policy — formally. The Flexibility Contract (AIEP-FC-001) binds these relationships. What operators may configure, and what they cannot, is defined in the contract, not in documentation.

---

## Dissent as a Protocol Primitive

Most AI architectures converge. They treat disagreement as noise to be resolved into a single output.

AIEP treats disagreement differently. A dissent branch is a **first-class ledger record** — cryptographically committed, permanently preserved, independently replayable. Two conflicting reasoning paths can coexist in the same ledger. Neither is deleted. Both are verifiable.

This is the purpose of P83 (Automatic Dissent Fork Generation) and P27 (Dissent Protocol). Together they implement what no mainstream AI architecture does: institutionalised disagreement as a protocol mechanism rather than an error condition.

The consequence:

| AI Problem | AIEP Mechanism |
|---|---|
| Hallucination | Evidence ledger — no claim without a committed, hashed artefact |
| Reasoning collapse | Dissent forks — uncertainty is preserved, not collapsed into one answer |
| Auditability | Deterministic replay — any node reproduces any reasoning chain from its ledger record |

---

## The Web as Distributed Cognitive Substrate

Traditional AI treats the web as a training corpus — static text consumed once and frozen into model weights.

AIEP treats the web as **live distributed memory**. Every source retrieved by an AIEP-governed system is hashed, committed to the evidence ledger with a canonical timestamp, and made replayable. The web does not feed the model. The evidence ledger feeds the reasoning engine.

This produces a property no trained model can have: **temporal continuity**. When a source changes, the hash changes. The divergence detection layer (P16) records the delta. Old reasoning branches can be resurfaced against new evidence. The system remembers what it knew before and reasons about the difference.

| Cognitive Function | AIEP Equivalent |
|---|---|
| Memory | Evidence ledger with canonical timestamps |
| Contradiction tolerance | Dissent forks — conflicting evidence preserved in parallel branches |
| Verifiable history | Deterministic replay — any reasoning chain reproducible from its ledger record |

AIEP is therefore more precisely described as a **reasoning protocol layer** than as an AI system. It operates on the web the way HTTP operates on the physical network — as an abstraction layer that makes the substrate usable for a defined purpose.

---

## Architecture

```
Layer 5 — Cognitive Continuity    (P95–P103)  Cross-session patterns, swarm mechanics, moral substrate
Layer 4 — Constitutional Stack    (P37–P94)   GoalVector, compliance certification, chip governance
Layer 3 — Evidence Ecosystem      (P10–P30)   Normalisation, stitching, presentation, audit
Layer 2 — Web Surface             (P60–P70)   Machine mirror pages, well-known manifests, site index
Layer 1 — Core Protocol           (GB2519711.2) Constitutional substrate, canonical primitives
```

The kernel (R1–R8 canonical primitives) is frozen. All behaviour above the kernel is versioned and governed by the Flexibility Contract. Every downstream repository's `GENOME_LOCKFILE.json` contains a cryptographic commitment to the kernel version in force at build time.

---

## Repositories

### Web Layer — Publish Immediately

These repositories implement specifications already published as Apache 2.0 prior art. No patent dependency. Publish to begin ecosystem network effect.

| Repository | Specs | What It Does |
|---|---|---|
| [aiep-mirror](./aiep-mirror) | P60 P61 P62 P63 | Builds and validates the AIEP `.well-known/` machine-readable web surface |
| [aiep-hub-validator](./aiep-hub-validator) | P60 P61 P62 P63 | TypeScript endpoint validator — 15 checks, SSRF guard, zero runtime dependencies |
| [aiep-well-known](./aiep-well-known) | P60 P61 P62 P63 | Python library + CLI for building and validating complete `.well-known/` trees |

### Evidence Layer — Publish Immediately

| Repository | Specs | What It Does |
|---|---|---|
| [aiep-normaliser](./aiep-normaliser) | P10 P17 | Deterministic evidence normalisation — version-bound canonical forms, fail-closed rejection |
| [aiep-divergence-detector](./aiep-divergence-detector) | P16 | Temporal evidence gap detection — cryptographic proof of absence as well as presence |

### Under Patent Application

The following repositories implement specifications under active UK patent application. They are available for evaluation under NDA. Publication will follow UKIPO application publication (~18 months from filing date).

| Repository | Specs | Status |
|---|---|---|
| aiep-dual-ledger | P80 | Patent pending |
| aiep-recall-substrate | P41 P83 | Patent pending |
| aiep-divergence-proof | P37 P46 | Patent pending |
| aiep-goalvector | P50 P79 | Patent pending |
| aiep-self-model | P71 P72 | Patent pending |
| aiep-swarm-consensus | P90 P91 | Patent pending |
| aiep-compliance | P92 P93 | Patent pending |
| aiep-branch-surfacing | P94 | Patent pending |
| aiep-chip-migration | P99 P100 | Patent pending |
| aiep-world-model | P200 | Patent application filed — GB2608060.6 |
| aiep-multi-agent-reasoning | P209 | Patent application filed — GB2608061.4 |
| aiep-goal-formation | P210 | Patent application filed — GB2608062.2 |
| aiep-federation-consensus | P264 | Patent application filed — GB2608063.0 |
| aiep-cross-boundary-validation | P265 | Patent application filed — GB2608064.8 |
| aiep-sovereign-arbitration | P269 | Patent application filed — GB2608066.3 |

---

## Specifications

All AIEP specifications are published under Apache License 2.0. Every published specification includes:

- Full technical description with ASCII figures
- Formal claims in patent-grade format
- Incorporation by reference to GB2519711.2
- Apache 2.0 licence footer

Published specification documents are in the [`/specs`](./specs) directory of each repository.

The canonical JSON schema for all AIEP record types is in [`aiep-canonical-schema`](./aiep-canonical-schema) — the single source of truth for interoperability between AIEP-governed systems.

---

## Canonical Schema

`aiep.canonical.schema.v2.0.0.json` defines every valid AIEP record type across all 64 specifications. Locked under AIEP-NMR-001: any change requires a clean rewrite as v3.0.0.

Any two AIEP-governed systems that validate against this schema can exchange and verify each other's records without a shared implementation.

---

## Getting Started

**Make a website AIEP-compatible:**

```bash
pip install aiep-well-known
aiep-well-known build ./content --output ./.well-known
```

**Validate an AIEP mirror endpoint:**

```bash
npx aiep-hub-validator https://example.com
```

**Normalise an evidence artefact:**

```python
from aiep_normaliser import NormalisationEngine

engine = NormalisationEngine()
result = engine.normalise(input_object, input_type="application/json")
print(result.canonical_hash)
```

**Detect temporal evidence gaps:**

```python
from aiep_divergence_detector import DivergenceDetector

detector = DivergenceDetector(ledger)
gaps = detector.detect_gaps(start="2026-01-01", end="2026-03-01")
for gap in gaps:
    print(gap.negative_proof_record_hash)
```

---

## GENOME SDK

The AIEP GENOME SDK is the reference implementation and production SaaS foundation. It contains the frozen kernel (R1–R8), the Flexibility Contract, and the governance layer. Available to evaluated integration partners under NDA.

Contact: [licensing@phatfella.com](mailto:licensing@phatfella.com)

---

## Patent Information

The AIEP core protocol is protected by UK patent applications filed with the UK Intellectual Property Office. Priority dates from November 2025.

**Protocol pillar:** GB2519711.2 (Core Protocol), P27 (Dissent Protocol), P37 (Evidence Chain Integrity), P83 (Recall Determinism / Dissent Fork Generation), and additional applications. These cover the protocol interface — any AI system producing attestable reasoning traces.

**Hardware pillar:** GB2519826.8 (Hardware Governance Layer). This covers the governance chip — the physical trust anchor that makes the protocol non-forkable. A software-only protocol can be cloned by any sufficiently resourced actor. A protocol whose trust root is a certified physical governance device cannot be separated from that device without breaking the attestation chain. GB2519826.8 is therefore the lock, not merely an additional moat. As AI moves into regulated domains requiring verifiable reasoning, a regulator that mandates AIEP-compliant reasoning implicitly mandates the hardware trust anchor.

**Additional applications:** GB2519798.9 (Quantum Alignment Layer), GB2519799.7 (Plausibility Matrix), GB2519801.1 (Probability Engine), GB2519802.9 (Secrecy Layer), GB2519803.7 (Swarm), GB2519804.5 (Astronomy Layer), GB2519805.2 (ERTHtag Carbon Scoring).

Licensing and evaluation enquiries: [licensing@phatfella.com](mailto:licensing@phatfella.com)

All open-source repositories in this organisation are published as Apache 2.0 defensive prior art disclosures. Publication does not constitute a waiver of any patent rights not explicitly licensed herein.

---

## Licence

All published repositories: Apache License 2.0.  
GENOME SDK: Restricted developer licence — contact for terms.  
Patent applications: All rights reserved pending grant.

---

*AIEP · Architected Instruction & Evidence Protocol*  
*Phatfella Limited · United Kingdom*
