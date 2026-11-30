# ABI Implementation

## Purpose

This directory holds **ABI-IMPL series documents** — the technical implementation of approved ABI requirements.

These documents constitute **Document Hierarchy Level 5 — Implementation specifications**.

## What belongs here

* Implementation specifications for standards that have reached `ACCEPTED` status.
* Technical guidance for implementing ABI-compliant brand repositories.
* Reference implementation notes tied to approved specifications.

## What does not belong here

* Unapproved proposals or experimental approaches (belongs in `docs/research/`).
* Unjustified software architecture (no component may be built without an approved requirement).
* Brand-specific implementations (belongs in individual brand repositories).

## Relationship to ABI Core

Implementation documents exist only to realise requirements that ABI Core has formally approved. No implementation specification may introduce a mandatory requirement that does not originate in an accepted ABI standard. This directory implements the development-methodology rule that no proposed architecture, schema, protocol, or conformance requirement silently becomes mandatory.

## Expected future development

Implementation templates and reference implementations will be added as standards reach `ACCEPTED` status (Phase 6 of the development methodology). Until then, this directory remains intentionally minimal.