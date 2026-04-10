## 2026-04-10 - Path Traversal in LocalStorage Process

**Vulnerability:** A path traversal vulnerability existed in `LocalStorage` when processing streams. It was mitigated during some validation calls (`delete`, `exists`, `getMetadata`), but overlooked in the main `process` method which creates the destination file structure from user-provided input.
**Learning:** Security validations must be implemented systematically across all relevant entry points. Protecting helper methods while missing the primary payload handler leaves the application exposed.
**Prevention:** Introduce reusable validation helper functions (e.g. `_validateFilename`) and meticulously invoke them in *all* methods that interact with or act on the filesystem, especially core processing flows.
