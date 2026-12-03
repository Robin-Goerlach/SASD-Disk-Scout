# Initial requirements — v0.1.0 proposal

Status: proposed, not implemented. IDs are stable; do not reuse an identifier for a different obligation. Normative for implementation only after owner acceptance of the development contract.

| ID | Requirement | Acceptance evidence |
| --- | --- | --- |
| DS-F01 | Accept exactly one explicit directory root. Reject absent, nonexistent, non-directory or final-component symlink root. | T01, T07 |
| DS-F02 | Recursively enumerate regular-file paths, including hidden entries; exclude directories from ranking, symlinks and special files. | T01, T05 |
| DS-F03 | Use nonnegative logical length in bytes, with checked representation and addition; never label it allocated disk usage. | T02, T06, T10 |
| DS-F04 | Support inclusive --min-size threshold, default zero, exact integer units defined in CLI. Reject invalid or overflowing values. | T02, T07 |
| DS-F05 | Support --top N (positive integer, default 20, maximum 100000). Return at most N qualifying paths by descending size and ascending unsigned-byte path tie-break. | T01, T03, T07 |
| DS-F06 | Provide text rows with exact byte counts and unambiguous escaped root-relative paths; summary distinguishes scanned regular paths, matching paths, returned paths, total observed logical bytes and scan errors. | T01, T04, T08 |
| DS-F07 | Report encountered traversal/metadata failures with useful diagnostics; continue where safe; never silently present a partial scan as complete. | T08, T09 |
| DS-F08 | Implement help, version and documented exit codes; stdout output failure is fatal. | T07, T08, T11 |
| DS-F09 | Do not intentionally follow discovered symlinks, open regular file contents, mutate scanned data, execute paths or require privileges. Skip special files. | T05, T09, T12 |
| DS-Q01 | Maintain simple separable parsing, ranking, traversal and rendering responsibilities; no speculative infrastructure. | T13 |
| DS-Q02 | Repeatable build and automated core, boundary, failure and safety checks using isolated fixtures. | T01–T13 |
| DS-Q03 | Keep only top-N candidates during ranking; do not retain all observed files solely for sorting. Document complexity and resource limits. | T03, T13 |
| DS-Q04 | Accurate user documentation, version identity, actual verification and limitations for delivered environment. | T11, T13 |

Definitions and detailed behavior: [CLI](docs/CLI.md), [filesystem semantics](docs/FILESYSTEMS.md). No performance claim, physical allocation claim or supported-platform claim is made before evidence exists.

Out of scope: persistent formats, file deletion, privileged scanning, following links, deduplication, mount filtering, time filtering, parallel scanning, snapshots, graphical UI and monitoring integrations. See [ROADMAP.md](ROADMAP.md).
