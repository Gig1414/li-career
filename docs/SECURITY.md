# Security Overview — LI Career

## Architecture
- **Frontend:** Static GitHub Pages (`index.html`)
- **Storage:** Browser `localStorage` & `sessionStorage` (fallback/demo mode)
- **Planned Intake:** Cloudflare Worker + Resend (server-side validation & email delivery)

## STRIDE Threat Model (Summary)
- **Spoofing:** Fake employer email on published jobs → Mitigate with verified sender domain & server checks.
- **Tampering:** Modifying `localStorage` scores/apps → Mitigate by treating client data as untrusted & re-validating on Worker.
- **Repudiation:** Unlogged applications → Mitigate with server-side request IDs/timestamps.
- **Information Disclosure:** Exposing PII in client state → Mitigate by minimizing stored fields & keeping API keys in Worker Secrets.
- **Denial of Service:** Form spam/flooding → Mitigate with `Origin` allowlist, payload size limits, and rate limiting.
- **Elevation of Privilege:** Malicious URLs or HTML injection → Mitigate with `safeUrl()` (`http/https` only), `escapeHtml()`, and `rel="noopener noreferrer"`.
