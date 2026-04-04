## 2024-05-18 - Fix CSRF Validation Bypass in Cookie Retrieval
**Vulnerability:** The CSRF validator (`CsrfProtection.js`) was configured to fall back to reading the CSRF token directly from the cookie if the double-submit pattern was enabled, essentially bypassing CSRF protection by trusting the automatically sent cookie.
**Learning:** If a CSRF token is read directly from a cookie without any custom header verification, the CSRF protection is completely negated because the browser automatically attaches cookies to all requests (including malicious cross-origin requests).
**Prevention:** Always read CSRF tokens from custom headers (e.g., `X-CSRF-Token`) when verifying requests. Never fall back to reading the token from a cookie directly as the source of truth for the request token.
