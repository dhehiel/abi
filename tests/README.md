# Tests

## Purpose

This directory holds validation test cases and conformance test materials for ABI specifications.

## What belongs here

* Test cases for validation criteria (structural, visual, semantic, strategic).
* Conformance test materials for brand-repository evaluation.
* Validation fixtures tied to `ACCEPTED` ABI standards.

## What does not belong here

* Implementation code or a validation engine (this is a foundational-document phase; no engine is built here).
* Brand-specific test content (belongs in individual brand repositories).
* Unapproved validation criteria (proposals belong in `docs/research/`).

## Relationship to ABI Core

Test materials operationalise approved validation and conformance standards. No test may enforce a requirement that has not been formally accepted by ABI Core. Test outcomes (`PASS` / `REVISE` / `ESCALATE`) follow the validation model described in the foundational charter.

## Expected future development

An automated validation test suite will be developed in Phase 4 of the ABI development methodology (ABI Validation Standard). Until then, this directory remains intentionally minimal.