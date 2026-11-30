# ABI Protocols

## Purpose

This directory holds **ABI-PROT series documents** — the operational procedures for AI agents and supporting systems that interact with ABI and brand repositories.

These documents constitute **Document Hierarchy Level 4 — Protocols**.

## What belongs here

* Agent execution protocols (instruction hierarchy, context retrieval, task boundaries).
* Retrieval and update protocols for brand specifications.
* Uncertainty management and escalation procedures.
* Agent role and access-permission specifications.

## What does not belong here

* Foundational philosophy (belongs in `docs/foundations/`).
* Architecture specifications (belongs in `docs/architecture/`).
* Formal standards (belongs in `docs/standards/`).
* Brand-specific agent instructions (belongs in individual brand repositories under `agent-protocols/`).
* Research proposals (belongs in `docs/research/`).

## Relationship to ABI Core

Protocols operationalise approved ABI standards for agents and supporting systems. They derive authority from the standards and architecture they implement. An agent must not invent brand rules; where authoritative information is missing or contradictory, it must follow the applicable escalation protocol defined here.

## Expected future development

The Phase 3 deliverable is the **ABI Agent Execution and Governance Protocol**. Protocol documents will evolve as agent instruction systems, retrieval-augmented generation, and multi-agent collaboration are investigated in `docs/research/`.