# Development contract — proposed R1 pilot

Status: **DRAFT — owner approval pending**. Repository initialization is authorized separately; this record is not an implementation authorization.

## Standard and suitability

Candidate revision: `4f535a2c093c10760d54a7a4f15e2e66a47bb555` of SASD Rapid Development Standard. Proposed full adoption of [CORE](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/CORE.md) and [R1](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/profiles/R1.md) together at this revision. No partial adoption, ratification or conformance claim.

R1 fits a reusable local diagnostic CLI with bounded behavior, no persistent state or third-party runtime dependencies, and automated verification. R0 would be appropriate for a disposable one-off script, not the intended maintainable tool. R2 is deferred in the candidate standard. Reassess before shared operational deployment, public release, destructive actions, new platforms or persistent formats.

## Proposed agreement

| Field | Proposed baseline |
| --- | --- |
| Objective | Identify largest regular files under one explicit directory root, with minimum size and top-N filtering |
| Intended user/use | Developer or administrator, local non-privileged diagnostic use on bounded trusted trees |
| Environment | Linux reference candidate Debian 12/GCC 12; C++20, CMake >= 3.20; exact environment recorded at verification |
| Delivery | Source, local executable, usage and reproducible automated checks; no installation/deployment/public release |
| Scope | DS-F01–F09 and DS-Q01–Q04 in REQUIREMENTS.md |
| Exclusions | Allocated size, deduplication, symlink following, mount filtering, age filters, export, content hashing, concurrency, snapshots, monitoring, GUI, non-Linux support |
| Risks | Partial scan, misleading size, path injection, resource exhaustion, directory races, sensitive path disclosure; controls in SECURITY.md |
| Acceptance | Required tests in docs/TEST-PLAN.md pass; build/help/version and documentation agree; final diff reviewed; source/configuration/environment and actual evidence recorded |
| Authorized actions after approval | Local implementation and tests on synthetic fixtures, local build, scoped Git changes as agreed; no production scan, install, tag, release or push without applicable authorization |
| Estimate | 1–4 hours indicative for first useful R1 increment, distinct from earlier 15–60 minute prototype estimate |
| Review boundary | One implementation assignment ending at acceptance, material blocker, or threatened 4-hour estimate (whichever occurs first); if reliable timing unavailable, stop at assignment end or earlier material blocker/scope change; no automatic continuation |
| Optional allowance | None; defer nonessential improvements |
| Decision authority | Repository owner; routine reversible in-scope decisions delegated after approval |

The tree must be bounded and not adversarially mutated. The tool is not a security containment boundary. If safe traversal cannot be established for intended use, narrow scope or block delivery.

## Acceptance and change control

Read the full pinned candidate rules. Record owner approval and any material changes here or link the approving issue/commit. New features require necessity, risk and authority review. No release or profile escalation is implied by successful local delivery. Required failures block DONE; missing evidence is not a pass.

Approval reference: **pending**.
