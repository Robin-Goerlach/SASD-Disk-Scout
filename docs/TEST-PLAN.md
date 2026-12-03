# Verification plan — v0.1.0 proposal

All tests are **NOT RUN**; no source or executable exists. Use disposable temporary directories, deterministic fixtures, no root privileges, no production data. Record source SHA, clean/dirty state, OS/compiler/CMake versions, configuration, commands and exit status. Expected outcomes derive from the approved specification.

| ID | Test | Expected |
| --- | --- | --- |
| T01 | Nested fixture: 8, 20, 15-byte regular files, hidden 30-byte file; top 2 | 30 then 20; scanned=4, matching=4, returned=2, logical_bytes=73 |
| T02 | Sizes 0, 1023, 1024, 1025; min=1KiB | 1025 and 1024 match; zero threshold includes zero; total=3072 |
| T03 | Equal sizes with names b/a; N=1, N greater than match count, randomized order compared with full-sort oracle | Deterministic bytewise tie-break; bounded top-N equals oracle |
| T04 | Empty directory, no matching files, filenames with quote, backslash, newline, tab, invalid UTF-8 | Complete exit 0; exact reversible escaped paths; counts correct |
| T05 | Directory/file symlinks to external fixture, dangling link, loop, FIFO | Not followed/opened; only in-tree regular files ranked; no hang |
| T06 | Sparse file and hardlink pair when supported; checked arithmetic at maximum | Logical not allocated size; count paths; overflow detected |
| T07 | Invalid root, final symlink root, invalid options and units, overflow, duplicate options, -- and dash-leading root | Documented exit 1/2; no scan on parse error; valid -- accepted |
| T08 | Injected traversal/metadata failure and healthy sibling | Exit 3 and complete=false, visible diagnostics, healthy observations retained when safe |
| T09 | Real unreadable subdirectory as non-root; disappearing entry via controlled test seam | No silent permission skip; partial result as specified; no privileged fallback |
| T10 | Large-file metadata and totals beyond 32-bit | Exact 64-bit-or-wider checked values; no wrap |
| T11 | Standalone help/version, stdout/stderr routing and output failure (e.g. /dev/full on Linux) | Accurate contract; nonzero fatal output failure |
| T12 | Fixture metadata/content checks and external sentinel before/after; inspect scanner operations | No intentional content opens or modifications; do not assert atime immutability |
| T13 | Fresh build and CTest, inspect diff, architecture, dependency list, heap bound, docs/version and evidence | Reproducible checks, no unrelated work, all mandatory acceptance covered |

T01–T12 automated where needed to establish the R1 scope. T13 combines automated build/test and manual review. If real permission tests cannot run (e.g. elevated CI), use an adequate automated alternative with injected error and explicitly record missing environment-specific evidence; never silently mark a skipped required check passed. A root-only run is not sufficient. For race scenarios prefer deterministic seams rather than timing-dependent flaky tests. Test fixtures must be removed only within their own temporary directory.

Proposed commands after implementation:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

Use a clean Release build for release consideration, and compiler warnings appropriate to the actual compiler. Sanitizers or static analysis are valuable when justified by risk; credible findings must be assessed even if checks are optional. No fixed coverage percentage, CI or audit is imposed merely by R1. Required checks cannot be waived to meet a time estimate.

## Evidence

Use [PILOT-EVIDENCE.md](PILOT-EVIDENCE.md) or an attached log; mark PASS, FAIL, NOT RUN, UNAVAILABLE or justified N/A. A missing required check blocks DONE. Record actual failures and corrective rechecks. Do not infer successful release from passing tests.
