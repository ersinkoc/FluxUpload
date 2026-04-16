## 2024-05-18 - Fix timing attack in SignedUrls
**Vulnerability:** HMAC signature comparison used standard string inequality (`!==`), which is susceptible to byte-by-byte timing attacks.
**Learning:** Even internal security-focused utilities can contain subtle timing attack vulnerabilities if standard equality operators are used on sensitive cryptographic strings. Length difference masking is also crucial to avoid length-based leaks.
**Prevention:** Always use `crypto.timingSafeEqual` with `Buffer` objects of equal length for cryptographic comparisons. Use dummy buffers if lengths vary to mask processing time.
