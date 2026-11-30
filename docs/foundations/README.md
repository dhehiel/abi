# ABI Foundations

## Purpose

This directory holds **ABI's foundational authority documents** — the documents that define what Agentic Brand Intelligence is, why it exists, and the governing principles to which every other ABI document must conform.

These documents constitute **Document Hierarchy Level 1 — Foundational authority**.

## What belongs here

* The ABI Master Foundational Architecture & Development Charter (`ABI-FOUND-001`).
* Future foundational documents in the `ABI-FOUND` series (for example, statements of vision, mission, fundamental proposition, or foundational definitions).
* Documents that establish ABI's governing principles and authorities.

## What does not belong here

* Architecture specifications (belongs in `docs/architecture/`).
* Formal implementation standards (belongs in `docs/standards/`).
* Operational agent or system procedures (belongs in `docs/protocols/`).
* Governance and change-control procedures for ABI itself (belongs in `docs/governance/`).
* Research proposals and experimental approaches (belongs in `docs/research/`).
* Brand-specific identity, strategy, or asset content (belongs in individual brand repositories, not in ABI Core).

## Relationship to ABI Core

The documents in this directory are the **supreme authority of ABI Core**. No architecture specification, standard, protocol, or implementation document may contradict a foundational document. Where a conflict arises, the foundational document prevails and the conflict must be resolved through the change-control procedures described in `CONTRIBUTING.md` and `docs/governance/`.

## Expected future development

Additional foundational documents may be added as the philosophical basis of ABI is refined. Each must carry a document identifier in the `ABI-FOUND` series, a version, a status, and a classification (see `CONTRIBUTING.md`). No foundational document may be marked `ACCEPTED` without formal authorisation.