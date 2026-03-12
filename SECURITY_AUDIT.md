# Security Audit — Easy-Quickbooks-VE

**Date:** March 12, 2026
**Reviewed by:** o2mediaco

> **Recommendation:** Make this repository **private** until the critical issues below are resolved.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 3 |
| High | 4 |
| Medium | 4 |
| Low | 2 |

---

## Critical Findings

### 1. Supabase Anon Key Embedded in Invite Codes (Base64, Not Encrypted)
- **File:** `js/app.js` (~line 6058)
- Invite codes use `btoa()` to encode the Supabase URL + anon key. This is trivially reversible — anyone who receives an invite code gets full API access to your Supabase project.
- **Fix:** Invite codes should only contain the `groupId`. Credentials should be configured separately by each user.

### 2. Supabase Anon Key Embedded in Share URLs
- **File:** `js/app.js` (~line 6379)
- Every view-only share link contains the Supabase anon key in the URL fragment. Recipients, browser history, analytics tools, and Referer headers can all capture it.
- **Fix:** Share tokens should only contain the `shareId`. Use server-side validation to serve shared data.

### 3. Supabase Credentials Stored in localStorage in Plaintext
- **File:** `js/database.js` (~line 1164)
- The Supabase project URL and anon key are persisted to `localStorage`. Any XSS or browser extension on the same origin can read them.
- **Fix:** Keep credentials in memory only (session-scoped), or accept the risk and document it clearly.

---

## High Findings

### 4. Passwords Sent to Supabase RPC in Plaintext
- **File:** `js/supabase-adapter.js` (~line 145)
- User passwords are sent as raw strings in RPC calls. They may appear in Postgres query logs.
- **Fix:** Verify server-side hashing with `pgcrypto`. Consider client-side pre-hashing.

### 5. Express Server Has No Authentication
- **File:** `UpdateAccountsFlow/server.js` (~line 135)
- All API endpoints are unauthenticated, including ones that trigger browser automation against third-party portals and serve customer PII.
- **Fix:** Bind to `127.0.0.1`, add token auth to sensitive endpoints, add rate limiting.

### 6. Verbose Error Messages Leak Internal Details
- **File:** `UpdateAccountsFlow/server.js` (multiple 500 handlers)
- `err.message` is returned directly to API clients, potentially exposing file paths and internal state.
- **Fix:** Log errors server-side, return generic messages to clients.

### 7. Customer PII Written to Disk Unencrypted
- **File:** `UpdateAccountsFlow/tools/scrape-items.js` (~line 33)
- Scraped customer names and financial data are saved as plaintext JSON in `.tmp/`.
- **Fix:** Ensure `.tmp/` is gitignored (it is), document PII handling, consider filesystem permissions.

---

## Medium Findings

### 8. Supabase Key Never Cleared on Disconnect
- `clearSyncConfig()` exists but no `clearSupabaseConfig()` — credentials persist in localStorage after disconnect.

### 9. Unvalidated URL in Share Token (Client-Side SSRF)
- A crafted share link with a malicious URL in `decoded.u` causes the app to connect to an attacker-controlled server.

### 10. Missing Root `.gitignore` for Session Cookies
- `playwright-state/` (containing authenticated session cookies) is only gitignored in the subdirectory, not at the repo root.

### 11. XSS Sink: `err.message` in `innerHTML`
- In the error handler for `initViewOnlyMode`, `err.message` is injected into `document.body.innerHTML` without sanitization.

---

## Low Findings

### 12. Weak ID Generation Using `Math.random()`
- Company IDs use `Math.random()` instead of `crypto.randomUUID()`.

### 13. CDN Assets Loaded Without Subresource Integrity (SRI)
- `sql.js` wasm is loaded from cdnjs without an integrity hash.
