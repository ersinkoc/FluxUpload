## 2024-04-09 - Weak RNG in File ID Generation
**Vulnerability:** Weak pseudo-random number generator (`Math.random()`) used for file IDs.
**Learning:** `Math.random()` can be predictable and lead to collisions for file IDs.
**Prevention:** Always use cryptographically secure random number generators (e.g. `crypto.randomBytes()`) for generating unique identifiers.
