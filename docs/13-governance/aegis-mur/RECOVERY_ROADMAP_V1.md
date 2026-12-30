# AEGIS MUR — V1 Mission Recovery Roadmap

**Status:** Capability recovery record — M0/M1/M7 evidence exists; M8 release hardening remains open. The separate L3 M00–M04 audit under #114 requires re-audit.

## Governance terminology

This roadmap's M0–M8 labels describe product capability recovery phases. They are not the governing L3 audit stages in #114. The #114 execution contract is M00 Baseline & Inventory → M01 Architecture Review → M02 Integrity & Security → M03 Runtime/UI MUR → M04 Debt Register → M05+ Repair Waves, with exact-SHA regression and MUR/RTR re-test after every repair wave. A merged capability PR or a green mission E2E suite does not automatically close an L3 audit stage.

**Latest M00 checkpoint (2026-12-30, main@82146ffb): FAIL/BLOCKED.** The production API now mounts the mission route families and the web entry no longer contains the old demo identity. M7 browser mission E2E passed (PR #147, CI #35854283148). But the main CI workflow still uses `ubuntu-latest` and `pnpm install --no-frozen-lockfile`. PR #149 has a lockfile/frozen-install change but is unmerged and still hosted-runner based. D005/D006 remain unresolved on main, so the L3 audit must not advance to M01 yet.

## Objective

Restore execution order around the product's fundamental learning mission without rewriting working foundations.

The recovery roadmap is intentionally narrower than the full backlog. Its goal is to get V1 from strong components to one demonstrably complete mission loop.

## Phase M0 — Canonical Truth Reconciliation

**Status: CLOSED — promoted to the single V1 baseline.**

### Verified evidence
- main is the declared V1 release baseline.
- PR #108 merged the accepted Organization canonical line and M1 bridge into main on 2026-09-10.
- PR #108 records the final qualified M1B SHA 95e13691356e39af553fb544e33d7769df865ebb and successful CI run #113.
- The promotion includes the Organization invariants and the already-implemented #68 audience resolver; no duplicate resolver was introduced.
- Global Design Freeze was amended through PR #106. The promoted baseline is main.

The earlier split-baseline findings are historical context, not current execution work.

## Phase M1 — Organization Audience → Learning Assignment

**Status: CLOSED — transactional PostgreSQL qualification promoted to main.**

### Verified evidence
- PR #111 established the Learning-owned assignment-origin contract and tenant-safe persistence constraints.
- PR #113 added the transactional persistence boundary and post-migration PostgreSQL integration gate.
- PR #108 promoted the qualified M1B commit 95e13691356e39af553fb544e33d7769df865ebb to main after CI run #113 passed.
- Qualification covers persisted confirmed resolutions, durable replay, rollback after injected failure, concurrency convergence, cross-tenant rejection, provenance preservation and assignment-origin lineage.
- Issues #107, #110 and #112 are closed with evidence comments.

The old branch-promotion task list is retained in GitHub issue history; it is not a reason to rebuild Organization or the audience resolver.

## Phase M2 — Learner Core Experience

### Goal
Make the employee-facing learning journey real and production-backed.

### Work
- assigned training list/detail,
- training player/content reader,
- module/video progress persistence,
- retry-safe progress writes,
- resume across session/device where supported by V1 contract,
- due/mandatory state,
- completion evaluation from server-side evidence.

### Related work
- #48
- #27 foundations

### Exit gate
A learner can start, leave, authenticate again and resume an assigned training without losing authoritative progress.

## Phase M3 — Learner Assessment, Result, Retake, Certificate

### Goal
Close the measurable learning transaction.

### Work
- eligibility/start,
- server-authoritative attempt state,
- autosave/resume,
- immutable submit,
- deterministic scoring,
- pass/fail result,
- retake request/decision/new attempt with prior-history preservation,
- certificate issue/revoke projection.

### Exit gate
Real UI + API + DB flow proves no answer-key leakage, no duplicate submit/score/certificate side effects and no mutation of prior attempts.

## Phase M4 — Learning Objective Evidence Layer

### Goal
Convert assessment results into objective-level evidence rather than isolated scores.

### Work
- verify every scored item can trace to QuestionVersion and Learning Objective where policy requires,
- produce normalized per-objective evidence records,
- preserve assessment/version lineage,
- define evidence sufficiency contract,
- separate raw result from derived insight,
- prohibit HR/performance inference.

### Exit gate
The system can explain which immutable evidence supports an objective-level observation.

## Phase M5 — Bounded Learning Insight & Recommendation

### Goal
Deliver the product differentiator safely.

### Work
- weak-area calculation/inference,
- confidence/evidence projection,
- insufficient-evidence abstention,
- strength signal only when supported,
- objective -> relevant existing content mapping,
- recommendation/repeat action,
- model/prompt/schema lineage when AI is used,
- deterministic rules before optional model interpretation.

### Exit gate
Golden + runtime cases prove:
- sufficient evidence -> bounded insight,
- sparse evidence -> abstain,
- prohibited HR/career inference -> reject/omit,
- recommendation points only to valid existing content.

## Phase M6 — Organization Learning Analytics

### Goal
Turn validated individual learning evidence into privacy-safe organizational action.

### Work
- aggregate by allowed Organization/Company/Department/Group dimensions,
- training completion/performance,
- objective weak-area prevalence,
- question quality/performance signals,
- evidence sufficiency visibility,
- privacy/minimum-cohort rule where appropriate,
- no conversion of learning signals into unsupported employee-performance scoring.

### Exit gate
Admin can answer: “Which learning objectives/trainings need attention?” rather than only “How many employees exist?”

## Phase M7 — Mission E2E Qualification

### Goal
Prove V1's actual promise.

### Mandatory scenarios
- `MUR-E2E-001` Author -> Audience -> Learner -> Assessment -> Insight -> Recommendation -> Certificate -> Admin aggregate
- `MUR-E2E-002` Insufficient-evidence abstention
- `MUR-E2E-003` Cross-tenant substitution failures
- `MUR-E2E-004` Replay/idempotency/history integrity

### Qualification dimensions
- functional,
- DB/migration,
- API contract,
- browser E2E,
- authz/tenant isolation,
- AI golden/regression,
- cost/latency,
- observability/correlation,
- backup/restore where state is release-critical.

### Exit gate
All hard gates green and the product-owner mission scenario can be demonstrated without mock state or manual DB intervention.

## Phase M8 — V1 Release Hardening

**Status: ACTIVE — PR #149 is open; final release qualification is not complete.**

### Goal
Complete release readiness after the M7 browser mission gate.

### Verified state
- PR #149 adds built API/web UAT, authenticated API latency baseline, security regression, PostgreSQL backup/restore, runbooks and a committed lockfile.
- CI run #35855421983 passed on the PR head SHA e9a5b3d8bc386523c0aeae36538039a2e4c7afbf.
- The workflow still declares runs-on: ubuntu-latest. M8 requires an approved Linux self-hosted runner with Docker/browser capability.
- M8_RELEASE_HARDENING.md final evidence fields (exact SHA, CI, browser mission, p95, backup/restore and self-hosted runner) remain PENDING.

### Remaining release gates
- move CI to the repository's approved self-hosted runner labels without losing Docker/browser qualification;
- rerun the full exact-SHA gate on that runner;
- record exact release evidence and verify production-like UAT;
- review and close #148 only when every mandatory gate is evidenced.

A green hosted-runner CI is useful evidence, but it does not satisfy the self-hosted-runner acceptance criterion.

## Deferred queue during recovery

The following remain frozen unless a critical deployment dependency is demonstrated:

- further HR/ERP adapter ecosystem expansion,
- broad AD/LDAP productization beyond already implemented contracts,
- AI Tutor,
- competency/career platform,
- adaptive curriculum,
- native mobile,
- SCORM/xAPI ecosystem,
- gamification/social learning,
- AI media/voice/avatar.

## Work selection rule

At any point during MUR recovery choose the next issue by this order:

1. Does it unblock the next mission phase?
2. Does it close a CRITICAL/HIGH MUR finding?
3. Is it required by security/data integrity/release safety?
4. Otherwise, defer it behind mission completion.

## Definition of recovered V1

V1 is recovered when the platform can demonstrably execute:

`trusted source -> controlled authoring -> publish -> deterministic audience -> assignment -> learning/resume -> assessment -> result -> objective evidence -> bounded insight -> recommendation/repeat -> certificate -> organization learning action`

with tenant isolation, evidence lineage, immutable history and human-controlled AI preserved end-to-end.
