# Contributing to Agentic Brand Intelligence (ABI)

This document establishes the principles governing contributions to the ABI repository. ABI Core is the authoritative source for the framework's specifications and governing standards, and it is governed by the same principles of authority, traceability, and controlled evolution that ABI establishes for individual brands.

## Core governing rule

**No agent or contributor may silently change a mandatory ABI standard.** No proposed architecture, schema, protocol, or conformance requirement silently becomes mandatory. Changes to foundational standards must be documented, reviewed, and formally accepted.

ABI distinguishes between **established requirements** (status `ACCEPTED`), **proposed materials** (status `DRAFT`, `PROPOSED`, `REVIEW`), and **withdrawn or deprecated materials** (status `WITHDRAWN`, `DEPRECATED`).

## Document identification and naming conventions

Every formal ABI document must carry:

* **Document ID** — unique identifier in one of the following series:
  * `ABI-FOUND` — Foundational documents (Level 1).
  * `ABI-ARCH` — Architecture specifications (Level 2).
  * `ABI-STD` — Standards (Level 3).
  * `ABI-PROT` — Protocols (Level 4).
  * `ABI-GOV` — Governance documents.
  * `ABI-RES` — Research documents (Level 6).
  * `ABI-IMPL` — Implementation specifications (Level 5).
* **Title**
* **Version**
* **Status** — one of: `DRAFT`, `PROPOSED`, `REVIEW`, `ACCEPTED`, `DEPRECATED`, `WITHDRAWN`
* **Classification**
* **Authority**
* **Date established**
* **Dependencies**, where applicable
* **Change history**

Document filenames should use kebab-case and include the document ID, for example:

`ABI-FOUND-001-master-foundational-architecture-and-development-charter.md`

## Document proposal procedure

1. **Identify the document level and series** appropriate to the content (see the document hierarchy below).
2. **Draft the document** using the template in `templates/`, including all required metadata fields.
3. **Assign a status** of `DRAFT` (under development) or `PROPOSED` (submitted for consideration).
4. **Open a pull request** against the appropriate directory under `docs/`.
5. **Review** — the document moves to `REVIEW` while under evaluation. Reviewers assess whether the document contradicts any foundational document, whether it duplicates existing work, and whether it is justified by an approved requirement.
6. **Acceptance** — the document may be moved to `ACCEPTED` only through formal authorisation. Proposed standards must not be marked `ACCEPTED` without that authorisation.

## Specification modification procedure

1. Propose the modification as a new version of the existing document.
2. Record the change in the document's change history (change identifier, description, reason, author, approval authority, effective version, affected specifications, compatibility implications).
3. Follow the same review and acceptance procedure as for a new document.
4. If a standard is superseded, mark the previous version `DEPRECATED` (retained for historical reference) or `WITHDRAWN` (no longer maintained or applicable).
5. Agents must not treat obsolete instructions as current merely because they remain accessible in historical records.

## Document metadata requirements

Every formal document must open with a metadata block, for example:

```markdown
**Document ID:** ABI-STD-001
**Title:** ...
**Version:** 0.1.0
**Status:** DRAFT
**Classification:** ...
**Authority:** ABI Core
**Date established:** 29 November 2026
**Dependencies:** ABI-FOUND-001
**Change history:**
- v0.1.0 — Initial draft — [author] — [date]
```

## Versioning expectations

ABI documents use semantic-style versioning:

* `MAJOR` — fundamental or incompatible changes.
* `MINOR` — approved additions and changes that preserve compatibility.
* `PATCH` — corrections, clarifications, and non-breaking improvements.

Every approved change should include a change identifier, description, reason, author, approval authority, effective version, affected specifications, and compatibility implications.

## Review and approval requirements

* No governing document may be changed without review.
* Changes to `docs/foundations/` and `docs/standards/` require the highest level of scrutiny, as they affect the authority of all other ABI documents.
* Acceptance of a document as `ACCEPTED` is a formal authorisation decision, not a default outcome of submission.
* Reviewers must confirm that proposed materials do not contradict the foundational charter (`ABI-FOUND-001`).

## Conflict resolution

Where two documents conflict, the document higher in the document hierarchy prevails (foundational authority > architecture > standards > protocols > implementation > research). Where the conflict cannot be resolved by hierarchy, it must be escalated to the ABI Core authority for a documented decision. Agents must not silently resolve conflicts between mandatory requirements.

## Research proposal handling

Research documents (`ABI-RES`) live in `docs/research/` and represent investigations, experiments, and unresolved questions. A research proposal:

* Must not automatically become an ABI standard.
* Must be clearly distinguished from approved requirements.
* May transition to a standard only through the formal proposal, review, and acceptance procedure.

## Deprecation and withdrawal procedures

* A standard that is superseded but retained for historical reference is marked `DEPRECATED`.
* A standard no longer maintained or applicable is marked `WITHDRAWN`.
* Deprecation/withdrawal must be recorded in the document's change history with reason and approval authority.
* Deprecated or withdrawn documents must not be presented as current requirements.

## Repository protection (recommended)

Where repository permissions and GitHub workflows allow, it is recommended that:

* Governing documents under `docs/foundations/` and `docs/standards/` be protected so that changes require review and formal acceptance.
* Pull requests modifying governing documents require approval from an authorised reviewer before merging.
* Direct pushes to governing-document paths be restricted.

No automated GitHub workflows or permission changes are introduced in this phase unless explicitly justified and authorised.

## Document hierarchy

| Level | Name | Series | Purpose |
|-------|------|--------|---------|
| Level 1 | Foundational authority | ABI-FOUND | What ABI is, why it exists, governing principles |
| Level 2 | Architecture specifications | ABI-ARCH | Structure and relationships of ABI components |
| Level 3 | Standards | ABI-STD | Formal requirements for implementing ABI |
| Level 4 | Protocols | ABI-PROT | Operational procedures for agents and systems |
| Level 5 | Implementation specifications | ABI-IMPL | Technical implementation of approved requirements |
| Level 6 | Research and proposals | ABI-RES | Investigations, experiments, unresolved questions |

## Related documents

* `README.md` — repository entry point.
* `docs/foundations/ABI-FOUND-001-master-foundational-architecture-and-development-charter.md` — the founding charter.
* `docs/governance/` — ABI Core governance procedures.
* `CHANGELOG.md` — record of repository changes.