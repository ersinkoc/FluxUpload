## 2024-03-28 - [Insecure Randomness in File IDs]
**Vulnerability:** Insecure randomness generated via `Math.random()` was used for generating unique IDs in the `ProgressTracker`.
**Learning:** `Math.random()` can be predictable, exposing internal state or making IDs guessable, which could lead to enumeration or collisions.
**Prevention:** Use cryptographically secure random number generators like Node's built-in `crypto.randomBytes` for all unique identifiers, secrets, and tokens.
