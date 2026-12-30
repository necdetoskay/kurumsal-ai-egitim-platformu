# DESIGN FREEZE — V1

**Status:** ACTIVE BASELINE — LIMITED REOPEN UNDER AEGIS MUR #105  
**Version:** 1.2-mur-reconciled  
**Release baseline:** `main`  
**Canonical implementation order:** `docs/10-sprints/BACKEND_FIRST_SPRINT_ROADMAP_V1.md`

## AEGIS MUR Amendment — 2026-09-09

AEGIS MUR #105 does **not** discard the V1 design foundation. The core technical and safety invariants below remain frozen.

M0/M1 promotion and M7 browser mission qualification are complete on `main` as capability recovery milestones. They do not close the separate L3 M00–M04 audit stages defined by #114. MUR remains open for the ordered L3 re-audit, whole-application debt closure and M8 release hardening; V1 is not release-complete while the approved self-hosted runner and final M8 evidence are outstanding.

`main` remains the single V1 release baseline. The Organization canonical line was promoted through PR #108; `design/organization-management-canonical-v1` is retained as integration history, not an outstanding promotion target.

The historical `docs/18-sprints/SPRINT_ROADMAP_V1.md` is superseded for execution ordering. It remains only for traceability.

The immediate recovery overlay is:
`docs/13-governance/aegis-mur/RECOVERY_ROADMAP_V1.md`.

## Freeze Scope

V1 için aşağıdaki alanlar kanonik temel olarak korunur:
- Vision / V1 scope / domain boundaries
- Core business rules
- Roles & permission model
- Primary user flows
- C4/UML/PostgreSQL/OpenAPI/Event/ADR architecture contracts baseline
- UI screen/state inventory as reference design
- Backend business logic and domain service boundaries
- Agent/tool/memory/orchestration model
- Material ingestion/OCR/provenance model
- Training authoring composition model
- AI generation/evaluation/quality pipeline
- Prompt library baseline
- Golden dataset baseline
- Backend-first sprint roadmap
- Coding-agent sprint packaging model

## Backend-First Implementation Order

Canonical order is defined by `docs/10-sprints/BACKEND_FIRST_SPRINT_ROADMAP_V1.md`.

AEGIS MUR recovery phases may temporarily reorder **remaining work** to close mission gaps, but they do not redefine completed sprint identities. The recovery overlay must always preserve dependency and hard-gate requirements from the canonical backend-first roadmap.

## Frozen Hard Invariants

Changes require explicit change issue/ADR and requalification:
- tenant isolation
- authorization/object-level access
- assessment integrity
- domain source-of-truth boundaries
- original evidence/provenance preservation
- untrusted content cannot gain instruction/tool authority
- AI tool boundaries
- AI-derived/conversation memory cannot override authoritative domain truth
- AI hard gates cannot be bypassed by weighted score
- critical AI content requires policy-defined human review
- published/versioned integrity rules
- immutable learning/assessment/history evidence where already established

AEGIS MUR cannot waive these invariants merely for schedule or scope convenience.

## Standards Baseline

Global standards are sourced from `necdetoskay/engineering-standards`, including:
- STD-TEST-001 Issue Done & Qualification
- STD-TEST-002 ULTEF Core Framework
- STD-TEST-003 ULTEF Test Profile & Gate Model
- STD-AI-001 Prompt Library Baseline
- STD-AI-002 Golden Dataset Baseline
- STD-AI-003 Agent Capability & Tool Boundary
- STD-AI-004 AI Memory & Context
- STD-AI-005 AI-Assisted Authoring
- STD-AI-006 AI Generation & Quality Qualification
- STD-ARCH-001 Domain/Application/Infrastructure
- STD-ARCH-002 Transaction/Outbox/Idempotency
- STD-ARCH-003 Document Ingestion/OCR/Provenance
- STD-AGENT-001 Coding Agent Sprint Package

## Deferred / Backlog

The following are not automatically V1 commitments unless promoted through an explicit issue/change decision:
- AI Tutor
- Competency Graph / Skill Gap
- Adaptive Learning
- Native Mobile
- SCORM/xAPI and broad enterprise integrations
- further HR/ERP/AD integration productization beyond already accepted bounded contracts
- Gamification/social learning/AI media
- Multilingual external source discovery & YouTube research (#18), unless promoted into active V1 scope

Existing code/contracts are not deleted simply because further expansion is deferred.

## Change Control

After Design Freeze:
1. Open change issue.
2. State which Purpose Baseline outcome the change serves.
3. Identify affected canonical docs/contracts/sprints/tests.
4. Create/update ADR when architecture or invariant changes.
5. Re-run applicable ULTEF design/contract gates.
6. Run affected AEGIS MUR mission scenarios when the change touches the learning loop.
7. Update Design Freeze baseline/version if accepted.

## V1 Mission Release Gate

In addition to technical qualification, V1 must prove the mission-level scenarios defined by AEGIS MUR:

- `MUR-E2E-001` author -> audience -> learner -> assessment -> insight -> recommendation -> certificate -> admin aggregate
- `MUR-E2E-002` insufficient-evidence abstention
- `MUR-E2E-003` cross-tenant failure
- `MUR-E2E-004` replay/idempotency/history integrity

A technically green subsystem set is not sufficient for V1 release if the end-to-end learning mission cannot be demonstrated on `main`.

## Current Implementation Readiness Rule

New V1 feature expansion is frozen during MUR recovery unless it:

1. unblocks the next mission phase,
2. closes a CRITICAL/HIGH MUR finding, or
3. is required for security, data integrity or release safety.

Capability-phase M0/M1 promotion and M7 mission E2E qualification are complete; this does not close the separate L3 audit stages under #114. The latest M00 audit checkpoint on main@82146ffb is FAIL/BLOCKED because D005 (frozen dependency install) and D006 (approved self-hosted runner) remain unresolved on main. Continue M00 until those gates are resolved; then proceed through M01–M04 in the order recorded in #114. M8 release hardening under #148/#149 remains open. Do not reopen completed Organization or learner mission work without new contrary evidence.
