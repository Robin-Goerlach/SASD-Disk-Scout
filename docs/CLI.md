# Command-line interface — v0.1.0 proposal

```text
diskscout [--top N] [--min-size SIZE] [--] ROOT
diskscout --help
diskscout --version
```

Allow ROOT and options in either order before --; after -- all tokens are positional. Exactly one ROOT; --help and --version are standalone invocations. Unknown options, duplicate options, missing arguments or extra roots are usage errors. No implicit current-directory scan. Paths starting with - require --. No glob expansion by the program.

N: ASCII decimal positive integer, 1..100000, default 20. SIZE: ASCII decimal nonnegative integer optionally followed by case-sensitive B, KiB, MiB, GiB, TiB; bare numbers are bytes. Units are powers of 1024. No fractional, signed, whitespace-padded or decimal SI suffix values. Reject overflow before multiplication. Minimum size is inclusive, default 0.

## Output

Illustrative stdout, not actual output:

```text
BYTES\tPATH
104857600\t"backup/db.bin"
52428800\t"cache/image.bin"
SUMMARY scanned=4 matching=3 returned=2 logical_bytes=160000000 errors=0 complete=true
```

Here \t denotes a literal tab. Paths are root-relative, quoted and reversible: escape backslash and quote; escape every byte outside printable ASCII as \\xHH (two uppercase hex digits), including tabs, newlines and non-ASCII bytes. No raw control sequences in diagnostics either. Path ranking uses original relative path bytes, not escaped text. All numeric output is locale-independent. Summary counts include observed regular paths irrespective of filter except matching/returned. Size total is over all successfully observed regular paths. Errors count encountered scan failures, not unknown unseen files. Intentional skips of nonregular entries are not scan errors. Elapsed time is optional diagnostics, not a required field. The initial text format is not a stable machine-readable schema.

| Exit | Meaning |
| --- | --- |
| 0 | Complete scan, including no matches; successful standalone help/version |
| 1 | Invalid or unusable root, fatal scan/resource/overflow/output failure |
| 2 | Invalid invocation |
| 3 | Partial scan: recoverable traversal or metadata error(s) |

A partial scan prints complete=false and diagnostics to stderr; a fatal failure must not emit a misleading success summary. If stdout fails, return nonzero where detectable, including broken pipe (a platform signal may terminate before controlled exit; document observed behavior). Diagnostics identify affected path and error where available, with safe escaping. A complete scan only means no encountered errors under the stated traversal policy, not an atomic snapshot.

Version target: 0.1.0; implementation may identify pre-release builds distinctly. Do not imply a release exists.
