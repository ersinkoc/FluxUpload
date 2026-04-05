## 2024-05-24 - Weak Random Number Generation in File IDs
**Vulnerability:** Used `Math.random()` to generate unique file IDs in `ProgressTracker.js`.
**Learning:** `Math.random()` is not cryptographically secure and can generate predictable values. In the context of file uploads, predictable IDs can lead to enumeration or collisions, especially if the IDs are exposed to users.
**Prevention:** Always use cryptographically secure random number generators (like `crypto.randomBytes`) when generating identifiers, tokens, or any values that should be unpredictable.
