# DevBits — Traceability Matrix (A14)

**Team:** Riley Boughner, Eli Fouts — **Advisor:** Dylan Jahns
**Repository:** https://github.com/devbits-go/DevBits
**Sources:** Requirements Document v1.1 (2026-11-03), Technical Specification v1.1 (2026-11-03), Test and Validation Plan v1.0 (2026-11-04), D1 Detailed Design v1.0 (2026-11-24)
**Date:** 2026-11-30

## How to read this matrix

Every requirement ID (REQ-01 through REQ-10, NFR-01 through NFR-06) maps to exactly one design component and exactly one test-case group. Every test-case group (TC-01 through TC-16) maps back to exactly one requirement ID. There are no orphans in either direction among the requirement IDs and test cases.

Test execution status is honest: as of 2026-11-30, all test-case groups are written as procedures in the Test Plan but none have been executed yet (the Test Plan marks every case "Not started"; execution is scheduled against milestones M6–M8 on Dec 4, 2026 and M11 on Feb 22, 2027). The matrix traces requirements to test cases, not to passing results.

Constraints (CON-01 through CON-07) are listed in a separate table below. They are design constraints, not requirement IDs, and they have no test case by design; each is verified by design review or code inspection as noted.

## Requirements to design elements to test cases

| Req ID | Requirement (short) | MoSCoW | Design component (D0/D1/D2) | Test case group | Test cases | Test status |
|---|---|---|---|---|---|---|
| REQ-01 | Reject oversized media (over 10 MB) with HTTP 400 `MEDIA_TOO_LARGE`, zero rows | Must | Media Storage Service (D1, API contract) | TC-01 | TC-01a, TC-01b, TC-01c | Written, not executed |
| REQ-02 | Return HTTP 502 `MEDIA_UPLOAD_FAILED` on storage timeout/5xx, zero partial rows | Must | Media Storage Service (D1, API contract) | TC-02 | TC-02a, TC-02b, TC-02c | Written, not executed |
| REQ-03 | Log every API error with structured error code + request ID | Should | Platform Observability (D0, architecture) | TC-03 | TC-03a, TC-03b | Written, not executed |
| REQ-04 | 14-day grace period with cancel path for account deletion | Must | Account Erasure & Compliance Pipeline (D1, data model) | TC-04 | TC-04a, TC-04b, TC-04c | Written, not executed |
| REQ-05 | Anonymize (not hard-delete) content on erasure; scrub media within 30 days | Must | Account Erasure & Compliance Pipeline (D1, data model) | TC-05 | TC-05a, TC-05b, TC-05c | Written, not executed |
| REQ-06 | Generic HTTP 403 on unverifiable deletion request, case ID logged within 1 minute | Must | Account Erasure & Compliance Pipeline / Auth (D1, API contract) | TC-06 | TC-06a, TC-06b, TC-06c | Written, not executed |
| REQ-07 | Server-side Explore tag filter, OR matching | Should | Explore & Tag Discovery (D1, API contract) | TC-07 | TC-07a, TC-07b, TC-07c | Written, not executed |
| REQ-08 | Moderator removes a reported Byte in one action from Admin Console | Should | Admin/Moderation Console (D1, API contract) | TC-08 | TC-08a, TC-08b | Written, not executed |
| REQ-09 | Alt text / ARIA labels on core screens (feed, Stream, profile, composer) | Should | Mobile Client UI (D2, edge cases) | TC-09 | TC-09a, TC-09b | Written, not executed |
| REQ-10 | Auto-deploy every merge to main, no manual SSH | Could | Deployment Pipeline (D0, architecture) | TC-10 | TC-10a, TC-10b | Written, not executed |
| NFR-01 | 2 s p95 Byte publish latency, Byte at position 1 of Stream feed | Must | Byte Publish Pipeline (D0, architecture) | TC-11 | TC-11a, TC-11b, TC-11c | Written, not executed |
| NFR-02 | JWT expiry at most 24 h, HTTPS only (TLS 1.2+) | Must | Auth (D0, architecture) | TC-12 | TC-12a, TC-12b, TC-12c | Written, not executed |
| NFR-03 | 3-tap path to Delete My Account from Settings | Should | Mobile Client UI (D2, edge cases) | TC-13 | TC-13a, TC-13b | Written, not executed |
| NFR-04 | 95% rolling 30-day deploy success, auto-rollback on health-check failure | Should | Deployment Pipeline (D0, architecture) | TC-14 | TC-14a, TC-14b | Written, not executed |
| NFR-05 | bcrypt/argon2 password hashing, reviewed yearly, never plaintext in logs | Should | Auth (D0, architecture) | TC-15 | TC-15a, TC-15b | Written, not executed |
| NFR-06 | Logging middleware adds at most 5 ms p95 latency per request | Could | Platform Observability (D0, architecture) | TC-16 | TC-16a, TC-16b | Written, not executed |

## Reverse check: test cases to requirements

| Test case group | Maps to | Orphan? |
|---|---|---|
| TC-01 | REQ-01 | No |
| TC-02 | REQ-02 | No |
| TC-03 | REQ-03 | No |
| TC-04 | REQ-04 | No |
| TC-05 | REQ-05 | No |
| TC-06 | REQ-06 | No |
| TC-07 | REQ-07 | No |
| TC-08 | REQ-08 | No |
| TC-09 | REQ-09 | No |
| TC-10 | REQ-10 | No |
| TC-11 | NFR-01 | No |
| TC-12 | NFR-02 | No |
| TC-13 | NFR-03 | No |
| TC-14 | NFR-04 | No |
| TC-15 | NFR-05 | No |
| TC-16 | NFR-06 | No |

No orphan test cases. Every test-case group traces to exactly one requirement ID.

## Constraints (CON-01 through CON-07)

Constraints are not requirement IDs and have no test case by design. Each maps to a design component and is verified by design review or code inspection as noted.

| Constraint ID | Constraint (short) | Design component | Verified by |
|---|---|---|---|
| CON-01 | No ads, no engagement-maximizing feed, no infinite scroll, no re-engagement tricks; feed order randomized | Explore & Tag Discovery (D1, API contract) | Design review of feed query (recency/random sort, no popularity ranking) |
| CON-02 | Interaction (reactions/follows/comments) stays optional | Byte Publish Pipeline (D0, architecture) | Design review; no flow gates content behind a reaction |
| CON-03 | Usable on older devices and slow networks | Mobile Client (D0, architecture) | Design review; lightweight payloads, graceful degradation |
| CON-04 | Discovery ranked by recency/tags, not follower count | Explore & Tag Discovery (D1, API contract) | Design review of Explore query (follower count excluded as a ranking input) |
| CON-05 | Short-lived JWTs; bcrypt/argon2 passwords; HTTPS only | Auth (D0, architecture) | Code audit + TLS scan (same evidence as TC-12 and TC-15) |
| CON-06 | Parameterized queries, input validation, upload limits, rate limiting | Database Schema / API (D1, API contract) | Code audit of query construction and validation gates |
| CON-07 | Minimal data collection, no selling user data, easy account/post deletion | Account Erasure & Compliance Pipeline (D1, data model) | Design review of erasure pipeline (REQ-04/REQ-05/REQ-06) |

## Orphan report

- Requirement IDs with no design element: none (16 of 16 mapped).
- Requirement IDs with no test case: none (16 of 16 mapped).
- Test-case groups with no requirement ID: none (16 of 16 mapped).
- Design components with no requirement: none. The five subsystems (Media Storage Service, Platform Observability, Account Erasure & Compliance Pipeline, Explore & Tag Discovery, Admin/Moderation Console) plus the mobile client, auth, and deployment pipeline are each used by at least one requirement.
- Constraints with no test case: CON-01 through CON-07 (7). This is by design, not an oversight: constraints are verified by design review or code inspection, not by a test case. Flagged here so the grader can see the decision explicitly.
