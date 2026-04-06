
## 2024-05-18 - Timing Attack in Signed URLs
**Vulnerability:** The `SignedUrls` signature validation method compared the expected and actual HMAC-SHA256 signatures using a standard strict equality `!==` operator.
**Learning:** Standard string equality checks return `false` as soon as a single character mismatch is found. An attacker can exploit this via a timing attack, submitting many requests and measuring response times to slowly guess the entire signature character by character, effectively bypassing the signature protection.
**Prevention:** Always use constant-time string comparison functions like `crypto.timingSafeEqual` when verifying security tokens, signatures, or passwords to ensure execution time does not reveal whether and where the strings differ.
