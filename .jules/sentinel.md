## 2024-03-05 - Path Traversal in LocalStorage Utilities
**Vulnerability:** Path traversal vulnerability in `delete`, `exists`, and `getMetadata` methods of `LocalStorage`.
**Learning:** Even if `FileNaming` sanitizes file names upon upload processing, downstream utility methods that accept `filename` directly must re-verify or sanitize the input. Directly passing user input to `path.join(destination, filename)` allows traversal strings like `../../etc/passwd` to resolve outside the destination folder.
**Prevention:** Always validate that resolved paths start with the intended base directory using `path.resolve(path.join(base, filename)).startsWith(base + path.sep)` before using them in file system operations.
