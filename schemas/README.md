# Schemas

## Purpose

This directory holds machine-readable schemas used to represent brand intelligence in structured form.

## What belongs here

* JSON/YAML schemas for brand knowledge, semantic structures, and visual specifications.
* Design-token schemas.
* Asset-metadata schemas.
* Schema definitions that implement an `ACCEPTED` ABI representation standard.

## What does not belong here

* Narrative documentation (belongs in `docs/`).
* Brand-specific schema instances (belongs in individual brand repositories).
* Unapproved or experimental schemas not tied to an accepted standard (proposals belong in `docs/research/`).

## Relationship to ABI Core

Schemas are machine-readable artefacts that implement approved ABI standards. A schema becomes binding only when the standard it implements is `ACCEPTED`. Schemas must not introduce requirements beyond those established by ABI Core.

## Expected future development

Formal brand representation schemas will be developed in Phase 2 of the ABI development methodology (ABI Brand Representation Standard). Until a schema is backed by an accepted standard, it is a proposal and must be managed as such.