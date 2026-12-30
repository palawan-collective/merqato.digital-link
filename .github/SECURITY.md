# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in MerQato, please report it
privately to **agent@merqato.digital** instead of opening a public issue.

Please include:

- Description of the vulnerability
- Steps to reproduce (proof of concept if possible)
- Potential impact
- Suggested fix (if any)

We will acknowledge your report, assess the impact and coordinate disclosure
with you once a fix is available.

## For maintainers

Security-relevant notes for this codebase:

- Authentication uses Argon2id password hashing, HMAC-signed session cookies,
  optional TOTP two-factor authentication and rate-limited login endpoints.
- Sessions are httpOnly + SameSite; changing the password invalidates them.
- Credentials and secrets live in server-side configuration / environment
  variables and are never committed to Git.
- Backups exclude the users table (including 2FA secrets); restore therefore
  resets 2FA rather than leaking secrets.
- All inputs are validated with Zod on server actions and API routes.
- SSRF protections guard favicon fetching, OG extraction and outbound URL
  previews; custom-domain routing and host locks are enforced in the proxy.

Do not disclose an unpatched vulnerability publicly before a fix is available.
