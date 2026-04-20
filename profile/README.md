# AIEP — Architected Instruction & Evidence Protocol

**A deterministic evidence protocol for governed AI reasoning.**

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
