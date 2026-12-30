# AEGIS MUR — M0 Canonical Truth Reconciliation Evidence

**Status:** CLOSED — M0 capability-phase promotion reconciled; L3 M00–M04 audit remains separate and open  
**Release baseline:** `main`  
**Promotion baseline:** `d0716d4cbd8284d7f5970608ad4cdbb19fc9eb76`  
**Active execution tracker:** #114

## Terminology guard

The M0/M1/M7 labels in this file refer to the capability recovery phases in the MUR recovery roadmap. They do **not** close the governing L3 audit stages M00–M05+ defined in issue #114. The L3 audit must re-run its baseline, architecture, integrity/security, runtime/UI and debt-register checks against the current exact `main` SHA after the later repair waves.

## Reconciled truth

The earlier split-baseline condition is resolved. The accepted Organization canonical line and the M1 Organization audience -> Learning Assignment bridge were promoted to `main`. The old statement that Organization exists only on `design/organization-management-canonical-v1` is historical evidence, not current execution truth.

Accepted evidence retained from the earlier reconciliation:
- PR #99 completed Organization import/integration/audit work.
- PR #104 completed deterministic training audience work.
- PR #113 qualified the real PostgreSQL audience -> assignment persistence boundary.
- Promotion PR #107 established the canonical V1 + M1 learning bridge on `main`.

## Current baseline findings

The promoted main baseline and later MUR merges establish:
- Organization domain/API/data/web contracts and the M1 audience -> Learning Assignment persistence boundary are present on main.
- PR #108 promoted the qualified M1B commit 95e13691356e39af553fb544e33d7769df865ebb; its recorded CI run #113 passed clean DB migration and the dedicated M1 PostgreSQL integration gate.
- PR #147 and issue #136 are merged/closed. The browser-backed mission suite covers the full author-to-admin mission, insufficient-evidence abstention, cross-tenant fail-closed behavior, and replay/history integrity.
- The earlier readiness-only API and demo-shell findings describe the pre-M7 baseline and must not be treated as current release truth.
- M8 remains open: PR #149's CI run #35855421983 passed its listed checks, but its workflow still uses ubuntu-latest rather than the required approved Linux self-hosted runner. The M8 final evidence fields remain PENDING.

The remaining release qualification is tracked under #114 and #148. This evidence refresh does not declare MUR or V1 release complete.

## Canonical execution decision

There is exactly one V1 release/integration baseline: `main`.

Execution order during recovery is:
`docs/13-governance/aegis-mur/RECOVERY_ROADMAP_V1.md`

The backend-first roadmap remains architectural/history context, but MUR recovery ordering governs remaining V1 work until the mission release gate is green.

## M0 exit gate

- [x] One declared V1 integration/release baseline: `main`.
- [x] One active MUR execution tracker: #114.
- [x] Organization promotion decision recorded and executed.
- [x] Organization/M1 evidence chain retained.
- [x] Split-baseline language reconciled.
- [x] Remaining runtime gaps moved into the debt register rather than hidden by subsystem test success.

M0 and M1 promotion/qualification are closed. M7 mission E2E is qualified. Continue with M8 release hardening; do not declare V1 complete until its runner and final evidence gates pass.
