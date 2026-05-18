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