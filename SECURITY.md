# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in **FrameNew**, please report it responsibly via email rather than opening a public issue:

- **Contact:** [zeroneblaize+github@gmail.com](mailto:zeroneblaize+github@gmail.com)
- **Expected response:** Initial acknowledgment within 72 hours.

## Built-in Security & Safety Controls

- **Binary Magic-Byte Upload Verification (`server/src/guardrails/uploadGuard.ts`):** Verifies JPEG, PNG, and WebP file headers (up to 5 MB) so disguised HTML, SVG, or script files cannot be uploaded.
- **Secret, PII & Anti-Spam Detection (`server/src/guardrails/contentGuard.ts`):** Blocks leaked API keys/tokens (`ghp_`, `AKIA`, `sk-`, private keys), SSN patterns, link/hashtag floods, HTML injection, and unsafe URL schemes (`javascript:`, `data:`).
- **Rate Limiting & Client Backoff (`server/src/guardrails/rateLimiters.ts`, `client/src/lib/apiClient.ts`):** Enforces sliding-window HTTP `429` limits with `Retry-After` headers and bounded client retry logic.
- **Frontend Sanitization & Hardening:** Sanitizes user-supplied markup with DOMPurify, sets security headers with Helmet, hashes passwords with `bcryptjs`, and validates request payloads with Zod.
- **No Committed Secrets:** Configure `JWT_SECRET` and optional `MONGODB_URI` via environment variables; never commit `.env` files or live credentials.
