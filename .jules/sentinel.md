## 2025-03-03 - [Security Fix] Timing Attack Vulnerability in SignedUrls validation

**Vulnerability:** The signature validation in `src/utils/SignedUrls.js` used a simple string inequality operator (`!==`) to compare the provided HMAC signature against the expected signature. This returns early upon the first mismatched character, which allows an attacker to deduce the correct HMAC signature byte-by-byte via timing side channels.

**Learning:** When comparing cryptographic hashes or secrets, simple string comparisons leak information about how much of the string matched because they short-circuit. This is dangerous because it can allow bypassing signature checks completely if enough timing measurements are taken.

**Prevention:** Always use constant-time comparison methods, like Node.js's native `crypto.timingSafeEqual`, when verifying hashes, HMACs, or tokens against user-provided input. Additionally, ensure that comparing items of different lengths also takes a constant amount of time (or use a dummy buffer of the correct length if the length is a secret, although HMAC signatures of a given algorithm generally have a fixed length).
