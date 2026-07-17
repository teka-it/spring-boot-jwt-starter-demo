# Security notes

The starter is designed as a strong application foundation, but production security always depends on the surrounding deployment and frontend.

## Included safeguards

- BCrypt password hashing
- Short-lived signed JWT access tokens
- Cryptographically random refresh tokens
- SHA-256 storage of refresh-token hashes
- Refresh-token rotation
- Explicit token revocation on logout
- Environment-based secrets
- Input validation and centralized error handling

## Production recommendations

- Use HTTPS for all traffic.
- Store refresh tokens in `HttpOnly`, `Secure`, `SameSite` cookies where appropriate.
- Use a secret-management service instead of committing secrets to source control.
- Restrict CORS to trusted origins.
- Apply rate limiting to authentication endpoints.
- Add monitoring and security-event logging.
- Keep dependencies patched.
- Review token lifetimes for your risk profile.

The starter provides a professional baseline, not a replacement for a security review of your final application.
