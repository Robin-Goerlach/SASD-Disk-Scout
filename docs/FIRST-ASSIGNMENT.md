# Assignment DS-001 — First usable CLI (draft)

Execute only after the owner has explicitly approved the development contract and this increment. Do not treat this file as authorization.

## Objective

Deliver the smallest working v0.1.0 candidate for the intended local Linux environment. Implement only DS-F01–F09 and DS-Q01–Q04. No later roadmap features.

## Procedure

1. Read AGENTS, contract, pinned CORE/R1, requirements, CLI, filesystem semantics, test plan and status. Confirm approval and inspect branch/HEAD/worktree. Record baseline and applicable environment; do not overwrite existing changes.
2. Establish CMake/CTest and minimal source organization. Implement validated parsing, non-following metadata traversal, checked statistics, bounded deterministic ranking and escaped text output. Use Doxygen-style comments for public contracts and concise rationale for non-obvious decisions.
3. Add focused automated fixture tests covering T01–T12. Use isolated synthetic data, exercise permission/failure paths and compare ranking with an independent oracle. Run required checks; inspect final changes and reconcile docs.
4. Record actual build/test commands, environment, source identity, results, findings, limitations and scope/effort assessment in existing records. No invented measurements or passing statuses.
5. Stop at acceptance or the agreed review boundary. Report DONE only under CORE; otherwise BLOCKED/INCOMPLETE/STOPPED with concrete reasons and next needed decision. No automatic DS-002.

## Deliverables

Source, repeatable local build/test mechanism, working candidate executable, accurate help/version/README, test evidence and concise handoff. No installation, public release, tags, production scans, new dependencies or unrelated repository changes without approval. Use owner-authorized Git workflow; no force operations.

Proposed first prompt: “Execute DS-001 under the approved contract at the identified revision. Apply the full pinned CORE and R1. Stop at the agreed completion/review boundary and report actual evidence.”
