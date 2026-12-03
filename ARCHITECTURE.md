# Architecture — initial design proposal

## Goals

Keep the first executable small, understandable, independently testable and ready for later extension without designing the later features now. Prefer ordinary functions and value types over class hierarchies. C++20 and CMake are proposed, not yet verified.

```mermaid
flowchart LR
    A[CLI / main] --> B[Parse options]
    A --> C[Scan orchestration]
    C --> D[Filesystem observation]
    C --> E[Filter and bounded ranking]
    A --> F[Text renderer]
    E --> F
```

CLI owns process exit and stream selection. Parsing validates the entire invocation before scanning. Traversal observes regular-file metadata using non-following status checks and reports failures explicitly. The ranking logic consumes observations and has no filesystem or terminal dependency. Renderer escapes paths and emits bytes, counts and completion state. Avoid shell execution and global mutable state.

Suggested types in namespace sasd::diskscout: Options, FileObservation (relative path and logical bytes), ScanSummary, ScanIssue, ScanResult. Choose actual module boundaries during implementation. Do not expose a public library ABI.

Suggested repository layout after first implementation:

```text
CMakeLists.txt
src/                 CLI and implementation
include/             internal headers if justified
tests/               automated fixture-based tests
docs/                specifications and evidence
```

No empty source scaffolding, dummy executable or fake green CI is needed in the documentation baseline.

## Algorithm

For F observed regular files and M matching paths, retain a heap of at most N candidates; compare size descending then relative path ascending (unsigned byte order). Maintain the worst retained candidate at the heap root and replace only when a new candidate ranks higher. Sort the final retained candidates for output. Ranking time O(M log N + N log N) (O(M) for N=1) and O(N) candidate storage, plus path lengths, traversal depth, and bounded issue bookkeeping. Filesystem traversal adds its own metadata costs. Checked counters and totals prevent wraparound; inability to represent an exact required value is a fatal error rather than a misleading report.

## Traversal and errors

Evaluate root before traversal. Do not enable follow-directory-symlink or silently skip permission errors. Use explicit error-code handling or equivalent exceptions at safe boundaries; test iterator failure behavior. A directory cannot be assumed stable between status and descent. The initial implementation is for trusted, bounded directory trees, not a hostile-root sandbox. If required behavior cannot be achieved with std::filesystem alone, consider a narrowly justified platform mechanism; a material design change requires approval.

## Decisions and alternatives

- Proposed C++20: familiar SASD ecosystem, standard filesystem and RAII. C++17 could suffice; no C++20-only feature is mandatory unless justified.
- CMake + CTest: portable build/test path, no mandatory external test framework. No CI matrix yet.
- Single-threaded metadata traversal: simpler failure semantics; optimize only with measurements.
- Logical sizes first: portable and well-defined; physical allocation and hardlink attribution require separate semantics.
- No persistent schema or public library API before a concrete consumer and explicit contract.
