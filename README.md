# SASD Disk Scout

**Fast, reliable and scriptable filesystem storage analysis.**

[Deutsch](README.de.md) | [Development contract](DEVELOPMENT-CONTRACT.md) | [Roadmap](ROADMAP.md)

> Status: project initialization / pre-implementation. No executable, qualified platform, benchmark or release exists yet. The initial target is v0.1.0; examples describe intended behavior, not available commands.

## Motivation

When a filesystem fills up, an administrator needs to identify the largest files across a directory tree, not merely list the contents of one directory. Disk Scout aims to turn recurring storage investigations into a predictable, non-destructive CLI workflow. It complements Unix tools rather than replacing them.

| Tool | Primary purpose |
| --- | --- |
| ls | List entries; sorting applies per directory |
| find | Select files by attributes across a tree |
| du | Estimate disk usage, including directory totals |
| df | Report filesystem capacity and usage |
| ncdu / dust / gdu | Explore disk usage |
| Disk Scout | Planned bounded file ranking, filtering and later structured historical analysis |

For example, GNU find can emit sizes and paths for sorting, but a naive newline-separated pipeline is ambiguous for filenames containing newlines. Disk Scout should define explicit path escaping, ordering, error reporting and completion semantics.

## Intended first increment

- Recursively enumerate regular files, including hidden files.
- Rank by logical size in bytes; optionally filter by minimum size.
- Return a deterministic top-N list across the entire tree.
- Do not intentionally open file contents or modify scanned data; never follow discovered symlinks.
- Distinguish invalid invocation, fatal failure and incomplete scan from success.
- Provide help, version, repeatable build and focused automated checks.

Planned invocation:

```sh
diskscout /var --top 10
diskscout /home --min-size 100MiB --top 20
diskscout . --min-size 1GiB
diskscout --help
diskscout --version
```

The proposed default is the 20 largest matching files. Sizes are logical lengths, not physical allocation; each discovered regular-file path counts separately, including hardlink aliases. The initial scanner can cross mount points, so choose a bounded root. It is not a filesystem snapshot and cannot promise a consistent view of a changing tree. Root privilege is not required or recommended. See [CLI contract](docs/CLI.md), [filesystem semantics](docs/FILESYSTEMS.md) and [security](SECURITY.md).

## Build and verification

Proposed baseline: C++20, CMake 3.20+, a conforming C++ compiler (initial Linux reference candidate: Debian 12 / GCC 12), no third-party runtime library beyond the platform/C++ runtime. The first implementation assignment must establish the actual compiler and build constraints. The intended commands, **not yet runnable**, are:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
./build/diskscout --help
```

Do not install or run against production systems until separately authorized and verified. See [test plan](docs/TEST-PLAN.md).

## Documentation

| Document | Purpose |
| --- | --- |
| [PROJECT-STATUS.md](PROJECT-STATUS.md) | Current state, limitations and next step |
| [DEVELOPMENT-CONTRACT.md](DEVELOPMENT-CONTRACT.md) | Proposed bounded R1 pilot agreement |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Testable initial requirements |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Lean design and dependency direction |
| [docs/CLI.md](docs/CLI.md) | Interface and output specification |
| [docs/FILESYSTEMS.md](docs/FILESYSTEMS.md) | Size, link, mount and consistency semantics |
| [docs/TEST-PLAN.md](docs/TEST-PLAN.md) | Verification and acceptance evidence |
| [ROADMAP.md](ROADMAP.md) | Deferred product evolution |
| [AGENTS.md](AGENTS.md) | Instructions for coding agents |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution workflow |
| [SECURITY.md](SECURITY.md) | Safety boundaries and vulnerability reporting |
| [docs/PILOT-EVIDENCE.md](docs/PILOT-EVIDENCE.md) | RDS experiment measurement |
| [CHANGELOG.md](CHANGELOG.md) | Actual changes, not promises |
| [LAST-SESSION.md](LAST-SESSION.md) | Handoff and next increment |
| [LICENSE](LICENSE) | Existing MIT license |

## Development model

A proposed R1 pilot under the SASD Rapid Development Standard candidate. The complete [CORE](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/CORE.md) and [R1](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/profiles/R1.md) are pinned for owner review. This is not a claim of adoption, conformance or certification. Future product commitments require separate authorization and profile reassessment.

License: MIT.
