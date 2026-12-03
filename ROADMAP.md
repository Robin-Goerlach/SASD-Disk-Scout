# Roadmap — product vision, not work authorization

The first goal is a small useful local CLI. Each later increment needs an explicit scope/risk/profile review. Version numbers below are planning labels, not commitments or released versions.

| Target | Candidate capabilities | Gate / rationale |
| --- | --- | --- |
| 0.1.0 | Recursive logical-size scan, inclusive filter, top-N, help/version, honest partial errors | Approved R1 contract and automated acceptance |
| 0.2.0 | Age/mtime filters, explicit exclusions, one-filesystem option | Define time, mount, pattern semantics; no symlink-follow default |
| 0.3.0 | Directory and extension aggregation | Define depth, hardlink attribution, hidden and multi-suffix names |
| 0.4.0 | JSON and CSV reports | Versioned schema, arbitrary path bytes, escaping and privacy; CSV formula injection controls |
| 0.5.0 | Allocated bytes, sparse-file indicators, hardlink deduplication | Platform evidence and explicit logical/physical distinctions |
| 0.6.0 | Snapshot creation and comparison, growth statistics | Persistent format, atomic output, overwrite policy, identity and retention |
| 0.7.0 | Duplicate candidates by size and content hash | Separate content-read authorization, changing files, privacy and verification; no deletion |
| 0.8.0 | Performance investigation, bounded parallelism if justified | Reproducible baseline, measured bottlenecks, resource and error behavior |
| 0.9.0 | Monitoring adapters and additional platform evaluation | Concrete integration contracts and qualified environments |
| 1.0.0 | Stable supported interface and release | Owner-approved lifecycle/profile and evidence; no automatic release |

Examples of future usage (syntax provisional): `diskscout /home --older-than 180d`, `diskscout /var --group-by directory`, `diskscout --compare monday.json friday.json`. These are intentionally not supported by v0.1.

Potential investigations: directory growth, inode pressure, deleted-open file discrepancies (separate OS-specific diagnostic), mount awareness, report redaction, man pages in English and German. Keep them deferred unless necessary for a new approved objective.

No automatic delete, move, archive, privilege escalation or remediation feature is planned. Disk Scout reports observations; operators decide what to do. Before new product commitments, evaluate the available RDS profiles or the applicable full SASD Development Standard. Do not reinterpret a failed requirement as optional.
