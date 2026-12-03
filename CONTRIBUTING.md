# Contributing

Thank you for helping improve SASD Disk Scout. Start with README, PROJECT-STATUS, AGENTS and the development contract. Requirements and roadmap are proposals until owner approval; a feature request is not an implementation authorization.

For changes: identify the issue/authorized objective, inspect the starting revision and worktree, keep changes focused, preserve unrelated work, use clear commit messages, add relevant automated tests and update affected docs. Use meaningful names, namespaces, RAII, checked arithmetic and Doxygen-style documentation for non-obvious interfaces. Prefer simple modular design to speculative architecture. Do not add a dependency, supported platform, persistent format or broader operational promise without approval.

Use synthetic temporary fixtures; no privileged or live-system tests without separate authorization. After implementation exists, run the documented CMake/CTest procedure. Report actual results and failures, not inferred green status. Review the diff before handoff.

GitHub pull requests should include objective/scope, starting and delivered revisions, checks and evidence, limitations and deferred ideas. Do not force-push shared branches or merge/release without the owner-authorized workflow. For security issues see SECURITY.md. Contributions are intended under the repository's existing MIT license.
