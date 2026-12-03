# Filesystem semantics and limitations

## Size is not necessarily storage usage

Logical length (apparent size) is the byte length of a regular file. Sparse files may have a very large apparent size and few allocated blocks. Compression, copy-on-write, deduplication, block rounding and filesystem metadata further separate apparent size from physical allocation. v0.1 reports logical lengths only. Later allocated-size reporting must explicitly define platform APIs, units, shared extents and overflow handling; it cannot promise reclaimable space.

Hardlinks: count each discovered path in v0.1, even when two paths share an inode. This supports a file-path ranking but can overstate physical consumption. A future unique-file report needs device/inode identity, race considerations and a defined directory attribution policy.

## Scope of traversal

Include hidden regular files. Skip symlinks (including dangling ones), sockets, devices, FIFOs and other nonregular entries. A final-component symlink root is invalid; intermediate components of a user-supplied path may resolve links. Do not claim strong path containment. Cross mount boundaries in v0.1; bind mounts and network filesystems may complicate or prolong scanning. Use bounded trusted roots and avoid /, virtual filesystems and untrusted or changing mount trees. Future one-filesystem mode must define device identity and bind mount behavior.

## Concurrent changes

A file can disappear, change length, or be replaced while scanning. Report observed errors; do not promise a consistent snapshot or that every race is detectable. An entry that is successfully observed may change later. Do not intentionally open file contents; metadata operations and directory enumeration may affect access timestamps under some mount policies, so the read-only design is not a forensic zero-change guarantee. Never infer last use solely from mtime or atime.

## Names and portability

Linux filenames are byte sequences except NUL and slash within a component. Preserve bytes, not just UTF-8. Escape control characters and arbitrary bytes for terminal output. Avoid locale-dependent ordering. Linux is the initial target; other systems are unverified. Future adapters should preserve explicit semantics rather than emulate unavailable features silently.
