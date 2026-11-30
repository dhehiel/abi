# Agentic Brand Intelligence (ABI)

Agentic Brand Intelligence (ABI) is a framework for representing, governing, interpreting, executing, and maintaining brand intelligence through artificial intelligence agents and agentic systems.

## Why ABI exists

Conventional brand guidelines are designed for human interpretation. They communicate brand purpose, logo usage, colour palettes, typography, imagery, layout, tone of voice, and visual applications — but their effectiveness depends on the reader's knowledge, experience, and judgment. When the primary consumer of the guidelines is an AI agent, this creates problems: interpretive ambiguity, fragmented brand knowledge, inconsistent interpretation across models, limited enforcement, difficulty tracking brand evolution, and degradation of creative identity.

ABI exists to transform brand knowledge into machine-interpretable, operational, and governable intelligence, so that AI agents can understand brands beyond their superficial visual characteristics and consistently express their underlying identity, philosophy, strategy, communication principles, and design systems.

## Central proposition

**Every brand should have an authoritative, structured, and version-controlled intelligence repository containing the knowledge, rules, specifications, assets, constraints, and governance materials necessary for AI agents to understand and express that brand consistently.**

The central ABI repository establishes the methodology that governs the creation and operation of these individual brand repositories. Each brand retains its unique identity while following the common architectural and operational standards established by ABI.

## ABI Core versus individual brand repositories

ABI Core (this repository) governs the **methodology**. It contains the conceptual foundations, architectural specifications, standards, protocols, governance rules, and validation methodologies that apply across all brands.

Individual brands maintain their own independent GitHub repositories containing their complete brand intelligence — identity, strategy, semantics, visual language, design specifications, assets, communication principles, agent instructions, validation requirements, and governance decisions.

**ABI Core establishes how brand intelligence systems must work. Individual brand repositories establish what each brand represents and how it should be expressed.** ABI Core does not contain the complete identity specification of every brand, and it does not impose a universal visual style on participating brands.

## Three principal architectural authorities

1. **ABI Core** — establishes how brand intelligence systems must work (this repository).
2. **Individual brand repositories** — establish what each brand represents and how it should be expressed.
3. **Agent execution environments** — apply the governing specifications to assigned tasks.

## Eight-layer intelligence architecture

1. Brand Intelligence Core — purpose, vision, mission, philosophy, positioning, values, personality, audience, promises, objectives, competitive context, narratives.
2. Brand Semantic Layer — concepts, definitions, attributes, relationships, hierarchies, associations, approved and prohibited interpretations.
3. Computational Visual Logic — geometry, proportions, ratios, grids, spacing, alignment, symmetry, composition, visual hierarchy, transformation rules, responsive behaviour, motion.
4. Design Constraints and Decision Policies — hard, soft, and conditional constraints.
5. Asset Intelligence — approved brand assets and metadata (logos, typography, imagery, templates, motion, audio, components).
6. Agent Execution Protocol — agent roles, permissions, instruction hierarchy, context retrieval, boundaries, escalation.
7. Brand Validation Engine — structural, visual, semantic, and strategic validation; outcomes PASS / REVISE / ESCALATE.
8. Brand Governance and Evolution — version control, change management, approvals, deprecation, rollback.

## Foundational development principles

* Brand identity supersedes visual imitation.
* Brand consistency must not eliminate creative diversity.
* Machine interpretability — brand information must be representable in structures AI systems can access and apply.
* Agents must not independently redefine the brand they represent.
* Human authority governs strategic direction and brand governance.
* Every governing specification has an authoritative source; every significant change is traceable.

## Current development stage

**Phase 0 — Foundational Establishment.** The repository currently contains the Master Foundational Architecture & Development Charter (`ABI-FOUND-001`, version 0.1.0, Status: Foundational Draft) and the initial documentation structure. No mandatory implementation standards, schemas, protocols, or validation engines have been established yet.

## Where to find authoritative documentation

| Level | Purpose | Location |
|-------|---------|----------|
| Level 1 — Foundational authority | What ABI is, why it exists, governing principles | `docs/foundations/` |
| Level 2 — Architecture specifications | Component structure and relationships | `docs/architecture/` |
| Level 3 — Standards | Formal implementation requirements | `docs/standards/` |
| Level 4 — Protocols | Operational procedures for agents and systems | `docs/protocols/` |
| Level 5 — Implementation specifications | Technical implementation of approved requirements | `docs/implementation/` |
| Level 6 — Research and proposals | Investigations, experiments, unresolved questions | `docs/research/` |

Machine-readable schemas: `schemas/` · Reusable templates: `templates/` · Test materials: `tests/` · GitHub governance: `.github/`

The authoritative copy of the founding charter is at:

`docs/foundations/ABI-FOUND-001-master-foundational-architecture-and-development-charter.md`

## Established requirements versus proposed research

ABI distinguishes between **established requirements** (documents with status `ACCEPTED`) and **proposed research** (documents with status `DRAFT`, `PROPOSED`, or `REVIEW`). A research proposal must not automatically become an ABI standard. No proposed architecture, schema, protocol, or conformance requirement silently becomes mandatory.

## How to contribute or propose changes

Contributions to ABI are governed by `CONTRIBUTING.md`. In summary:

* Propose new documents and specification changes through the document-proposal procedure.
* All changes to governing documents require review and formal acceptance; no agent or contributor may silently change a mandatory ABI standard.
* Document identifiers follow the `ABI-FOUND` / `ABI-ARCH` / `ABI-STD` / `ABI-PROT` / `ABI-GOV` / `ABI-RES` / `ABI-IMPL` series.
* Research proposals are handled separately from standards and do not become binding merely by being submitted.

## Repository governance

This repository is governed by the same principles of authority, traceability, and controlled evolution that ABI establishes for individual brands. See `CONTRIBUTING.md` and `docs/governance/` for change-control, versioning, deprecation, and conflict-resolution procedures.

---

*Document ID reference: ABI-FOUND-001 (Master Foundational Architecture & Development Charter), version 0.1.0, Status: Foundational Draft.*