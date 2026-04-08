## 2025-02-18 - Weak random number generation in ProgressTracker
**Vulnerability:** Use of `Math.random()` for generating unique file IDs.
**Learning:** Even for non-critical identifiers like file IDs in observability, `Math.random()` should be avoided because its PRNG is not cryptographically secure and can be predicted, leading to possible ID enumeration or data exposure if those IDs are ever used in an insecure context (like public logs or unsecured API endpoints).
**Prevention:** Always use `crypto.randomBytes(N)` or `crypto.randomUUID()` when generating unique identifiers or random values in Node.js applications, regardless of their perceived sensitivity.
