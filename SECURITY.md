# Security and responsible use

Status: pre-implementation; no supported release or security qualification exists.

Disk Scout is a local metadata diagnostic, not a cleanup utility, forensic tool or security boundary. Do not run with elevated privileges merely to eliminate errors. Scan only authorized, bounded, trusted directory trees; avoid production/live data in tests. File names and metadata may be sensitive; do not publish actual reports or logs without redaction.

| Threat / failure | Required first-increment control |
| --- | --- |
| Accidental modification | No intentional writes, deletion, content opens or command execution in scanned tree |
| Symlink escape and loops | No intentional following of discovered symlinks; reject final symlink root; document TOCTOU and mount limitations |
| Terminal escape/path injection | Treat path bytes as untrusted and escape output and diagnostics |
| Partial or misleading results | Explicit errors, completeness and exit status; distinguish logical vs allocated size |
| Resource exhaustion | Bounded candidate heap, validated top N; trusted bounded root; checked arithmetic; fatal resource failure visible |
| Sensitive data leakage | No network transmission by program; no real paths in public test fixtures or reports |
| Special files and devices | Skip nonregular objects, do not open FIFO/device/socket contents |

Read-only in intent does not guarantee unchanged access timestamps. Race-free traversal under hostile mutation is not promised. Future snapshot/output features need overwrite and privacy policy; content hashing requires explicit scope approval. No destructive actions or automatic remediation are planned.

Report suspected vulnerabilities privately through GitHub private vulnerability reporting if enabled, or contact the repository owner via an available private channel. Do not put sensitive exploit details, logs or credentials in a public issue. Provide minimal synthetic reproduction, environment, impact and affected revision. No response-time guarantee is made.
