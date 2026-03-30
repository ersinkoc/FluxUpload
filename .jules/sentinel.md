## 2024-05-18 - [Medium] Insecure Randomness in File Identifiers
**Vulnerability:** Weak random number generator (`Math.random()`) was used for creating file upload progress identifiers.
**Learning:** File identifiers used to track and access upload progress state across endpoints can be predictable if weak randomness is used. This predictability could allow an attacker to enumerate active file uploads and potentially expose metadata or hijack sessions via related endpoints.
**Prevention:** Always use cryptographically secure random numbers (e.g., `crypto.randomBytes()`) for generating identifiers, tokens, and any state parameters that could be enumerated or guessed.
