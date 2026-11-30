# ABI Architecture

## Purpose

This directory holds **ABI-ARCH series documents** — the specifications that define the structure and relationships of ABI components.

These documents constitute **Document Hierarchy Level 2 — Architecture specifications**.

## What belongs here

* The ABI three-part system architecture (ABI Core, individual brand repositories, agent execution environments).
* The eight-layer intelligence architecture specification.
* Component relationship and dependency specifications.
* Core terminology and definitions used across architecture documents.

## What does not belong here

* Foundational philosophy and governing principles (belongs in `docs/foundations/`).
* Mandatory implementation standards (belongs in `docs/standards/`).
* Operational procedures for agents (belongs in `docs/protocols/`).
* Brand-specific architecture (belongs in individual brand repositories).
* Research proposals (belongs in `docs/research/`).

## Relationship to ABI Core

Architecture specifications derive their authority from the foundational charter (`ABI-FOUND-001`). They specify how ABI components are structured and related, but they do not override foundational principles. An architecture document becomes binding only when its status is `ACCEPTED`; `DRAFT`, `PROPOSED`, and `REVIEW` documents are non-binding.

## Expected future development

The Phase 1 deliverable of the ABI development methodology is the complete **ABI Architecture Specification**, which will define mandatory and optional components and the reference repository structure. Documents here will evolve from `DRAFT` to `ACCEPTED` as that specification is formalised.