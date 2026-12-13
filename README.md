# Karakeep — Unbounded bookmark text and note size (database bloat / DoS)

**Advisory:** [GHSA-436r-8p59-w4c3](https://github.com/karakeep-app/karakeep/security/advisories/GHSA-436r-8p59-w4c3)
**Severity:** Medium 4.3 — CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:L
**CWE:** CWE-400 (Uncontrolled Resource Consumption)
**Tested on:** Karakeep v0.34.0 (commit 28ae675)
**Reported:** 24 November 2026 · **Published:** 6 December 2026, reporter credit @setiabudhi21

## Summary

Bookmark text content and notes had no size limit at the application layer.
An authenticated user could store multi-megabyte text bookmarks and notes,
bloating the database, and the huge content was returned in full whenever the
bookmark was read. Other text fields were already capped — `title` is limited
to 1,000 characters — so `text` and `note` were outliers with no cap.

## Impact

Database bloat and oversized responses on deployments without an external
reverse-proxy body cap. The application should enforce its own limits rather
than relying on the operator's proxy. The create-bookmark rate limit limits
the rate, not the size.

## Proof of concept (summary)

Tested with the real tRPC procedures against a real in-memory SQLite database
with the real migrations, in an isolated sandbox:

- Control (title of 1,001 characters): rejected as expected — the cap
  mechanism works, so `text` and `note` were uncapped outliers.
- Text bookmark of 10 MB: accepted, stored in full (10,485,760 bytes) and
  returned in full.
- Note of 5 MB (on create and on update): accepted, stored and returned in
  full.
- Four bookmarks stored 25.0 MB of text and notes; physical database size
  ~25.6 MB.

## Fix direction

Add `.max()` limits to the `text` and `note` schemas, consistent with the
existing title cap.

## Disclosure

Found during independent security research and reported privately to the
Karakeep maintainers through GitHub Security Advisories. Published with
reporter credit after the fix. Thanks to the Karakeep team for the quick
response.
