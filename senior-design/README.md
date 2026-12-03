# DevBits — Final Design Report

**CS Senior Design I (CS5001), Fall 2026**
**Repository:** https://github.com/devbits-go/DevBits
**Tag:** `cs5001-final` (to be created on submission; see Appendix)
**Report date:** November 30, 2026

## Table of Contents

1. [Team and Abstract](#1-team-and-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team and Abstract

**Team members:** Riley Boughner, Eli Fouts
**Project advisor:** Dylan Jahns

**Abstract (335 characters):**

DevBits is a social app where developers share project updates as Streams, Bytes, and Bits. This report covers the team's senior-design slice: structured error logging, a 14-day cancellable account-erasure pipeline, server-side Explore tag filtering, an admin moderation console, accessibility labeling, and automated CI/CD deployment.

---

## 2. Project Description

DevBits is a social app where developers post their progress in public. A **Stream** is a project. A **Byte** is one update posted to a Stream. A **Bit** is a comment or reply on a Byte. Users can react, follow, and comment. The app is React Native + Expo (TypeScript) on the front, a Go 1.24 + Gin REST API on the back, and PostgreSQL for the database (SQLite for tests), hosted on AWS.

The base app (login, posting, messaging, feed) already existed and was live before senior design started. This report only covers our senior design work, which is the stuff missing between the live app and our user stories:

- **Platform Observability** — structured error logging with a fixed error-code taxonomy and request IDs on every API error (REQ-03, NFR-06).
- **Account Erasure and Compliance Pipeline** — a 14-day cancellable grace period, anonymization instead of hard deletion, and a generic 403 for unverifiable deletion requests (REQ-04, REQ-05, REQ-06).
- **Explore tag filter** — server-side filtering of the Explore feed by technology tag (REQ-07).
- **Admin/Moderation Console** — a moderator workflow to remove a reported Byte in one action (REQ-08).
- **Accessibility labeling** — alt text and ARIA labels on the app's core screens (REQ-09).
- **CI/CD deployment pipeline** — automated deployment of every merge to main, with automatic rollback (REQ-10, NFR-04).

The rest are non-functional: publish in under 2 seconds p95 (NFR-01), short-lived JWTs and HTTPS only (NFR-02), delete your account in 3 taps (NFR-03), and bcrypt/argon2 password hashing (NFR-05).

The full details are in three documents: the [Requirements Document](docs/Requirements_Document.pdf) (v1.1, 2026-11-03), the [Technical Specification](docs/Technical_Specification.pdf) (v1.1, 2026-11-03), and the [Test and Validation Plan](docs/Test_Plan.pdf) (v1.0, 2026-11-04). The detailed design is in [D1 Detailed Design](docs/D1_Detailed_Design.pdf) (v1.0, 2026-11-24).

---

## 3. User Stories and Design Diagrams

### 3.1 User stories

The stories below are carried forward from the Week 4 user stories (User_Stories.md v1.0, 2026-09-28) and restated in the Requirements Document, Section 3. Each stakeholder's goal is tied to the requirements it drives.

| Stakeholder | Category | Goal relevant to this release | Requirements |
|---|---|---|---|
| Builder (developer posting progress) | Primary | Publish Bytes reliably, with clear failure feedback when a media upload fails | REQ-01, REQ-02, NFR-01 |
| Follower / Discoverer | Primary | Filter the Explore feed by technology tag to find relevant Streams/Bytes | REQ-07 |
| Platform Operator (on-call/DevOps) | Secondary | Diagnose failures from structured logs and error codes without reproducing the bug; deploy safely via CI/CD | REQ-03, REQ-10, NFR-04, NFR-06 |
| Content Moderator | Secondary | Review and remove reported Bytes quickly | REQ-08 |
| Screen-reader user (accessibility) | Hidden | Navigate core screens without sighted assistance | REQ-09 |
| Data subject exercising deletion rights (privacy/compliance) | Hidden | Have an erasure request honored on a bounded, cancellable timeline | REQ-04, REQ-05, REQ-06, NFR-03 |

Two detailed use cases anchor the slice:

- **UC-01, Publish a Byte.** A Builder posts a text update with an optional image to a Stream. Acceptance criteria: HTTP 201 with the Byte visible at position 1 of the Stream feed within 2 seconds p95 (AC-01.1); an image over 10 MB is rejected with HTTP 400 `MEDIA_TOO_LARGE` before storage is contacted and creates zero Byte records (AC-01.2); a storage timeout or 5xx returns HTTP 502 `MEDIA_UPLOAD_FAILED` within 10 seconds with zero partial records (AC-01.3).
- **UC-02, Erase Account Data.** A data subject requests account deletion. The request enters a 14-day grace period during which the requester may cancel and the account returns to active (main + alternate flow). Once the grace period expires, content is anonymized to "Deleted User" and media files are removed within 30 days of the original request (AC-02.1). An identity-unverifiable request is rejected with a generic HTTP 403 that does not disclose account existence, logged with a case ID within 1 minute (AC-02.2).

### 3.2 Design diagrams

**D0 — High-level system design (Assignment 5).** DevBits is a three-tier system: a React Native + Expo mobile client, a Go 1.24 + Gin REST API, and a PostgreSQL database (SQLite in test mode). The API is the only component with direct database access; the mobile client never queries the database or object storage directly. Five subsystems inside the API are relevant to this release's scope: the Media Storage Service, Platform Observability, the Account Erasure and Compliance Pipeline, Explore and Tag Discovery, and the Admin/Moderation Console. The D0 record is the architecture summary in Technical Specification Section 2. D0 was submitted and graded 98/100; the D0 file itself is not in this repository's history and is cited here from the Technical Specification, which reconstructs it.

```
flowchart LR
  A[Mobile Client - React Native + Expo] -->|REST + JWT| B[Go API - Gin]
  C[Admin Console - static HTML/JS] -->|REST + JWT| B
  B --> D[(PostgreSQL)]
  B --> E[Media Storage - /uploads]
  B --> F[Platform Observability - structured logs]
  G[GitHub Actions CI/CD] -->|deploy| H[AWS: EC2/systemd today, ECS target]
```

**D1 — Detailed system design (Assignment 6).** D1 covers the data model, the core algorithms, the API contract, and the technology choices. The full D1 document is [D1_Detailed_Design.pdf](docs/D1_Detailed_Design.pdf) (v1.0, 2026-11-24, 12 pages). Its data model is the existing PostgreSQL schema from `database/create_tables.sql` plus three new columns on the `users` table for the erasure pipeline (`deletion_status`, `deletion_requested_at`, `grace_period_ends_at`). Key entities:

| Table | Purpose | Key relationships |
|---|---|---|
| `users` | Accounts; gains the three erasure-pipeline columns | 1 to many projects, posts, comments, messages, notifications |
| `projects` (Streams) | A builder's project | Many to 1 users (owner); 1 to many posts |
| `posts` (Bytes) | A single project-update post | Many to 1 users, projects |
| `comments` (Bits) | A comment or threaded reply | Many to 1 users; self-referential parent for threads |
| `userlogininfo` | Username + password hash | 1 to 1 users |
| `adminusers` | Admin role grants | 1 to 1 users |
| `userbans` | Ban records | Many to 1 users |
| Join tables (`projectbuilders`, `postcomments`, `projectcomments`, `userfollows`, `projectlikes`, `projectfollows`, `postlikes`, `commentlikes`, `postsaves`) | Many-to-many links | Composite PKs, ON DELETE CASCADE |

D1's two core algorithms are the Byte publish media-validation gate (REQ-01, REQ-02, NFR-01: fixed validation order auth, text, project, media size/type, storage; fail the whole publish rather than create a Byte without its media) and the account erasure pipeline (REQ-04, REQ-05, REQ-06: 14-day grace period, cancel restores active status, anonymization replaces authorship, media deleted from disk, idempotent erasure job). D1's API contract adds four endpoints to the live routes: `POST /bytes` (publish with media gate), `GET /explore?tags=` (tag filter), `POST /account/deletion-request` and `DELETE /account/deletion-request` (request and cancel), and `DELETE /admin/posts/:post_id` (moderator removal), plus `GET /health` for the CI/CD health check.

**D2 — Integration, sequencing, error handling, deployment, security and privacy.** D2 covers how the D1 pieces integrate: the request/response sequencing through the Gin handlers, the error-handling contract (every non-2xx response carries a JSON `{error, code}` body; SQL errors are never leaked to the client), the deployment path (EC2/systemd today, ECS via GitHub Actions as the target, with automatic rollback on health-check failure), and the security and privacy posture (short-lived JWTs, bcrypt/argon2 hashing, parameterized queries, HTTPS only, minimal data collection). That content is recorded across Technical Specification Sections 3–5 and D1 Sections 5–6. D2 was submitted and graded 100/100; as with D0, the D2 file itself is not in this repository's history and is cited here from the Technical Specification and D1, which carry its content.

### 3.3 Conventions

Entity names use the table names from `database/create_tables.sql` (lowercase, no spaces). A Stream is a project row; a Byte is a post row; a Bit is a comment row. Requirement IDs use the REQ-## and NFR-## scheme from the Requirements Document and are never reused. Error codes are uppercase with underscores (for example `MEDIA_TOO_LARGE`). All timestamps are UTC. Sizes are in bytes; 10 MB means 10,485,760 bytes. JSON examples use the field names the Go handlers actually return. Endpoint paths use the routes registered in `backend/api/main.go`.

### 3.4 Purpose of each component

| Component | Purpose in this release |
|---|---|
| Media Storage Service | Accepts, validates, and persists uploaded media files to local disk at `/uploads`; the REQ-01/REQ-02 gate runs here before any Byte record is created |
| Platform Observability | The structured-logging middleware being added under REQ-03; every API error is logged as a JSON line with a fixed error code and a request ID |
| Account Erasure and Compliance Pipeline | Handles account-deletion requests, the 14-day grace period, cancellation, and anonymization (REQ-04, REQ-05, REQ-06) |
| Explore and Tag Discovery | The feed query layer; the server-side tag filter (REQ-07) replaces the current client-side filtering |
| Admin/Moderation Console | A server-rendered static HTML/JS app under `backend/api/admin`, served by the same Gin process and gated behind admin auth; the reported-Byte removal workflow (REQ-08) |
| Mobile Client UI | The React Native + Expo screens; carries the accessibility labeling (REQ-09) and the 3-tap deletion flow (NFR-03) |
| Deployment Pipeline | GitHub Actions to AWS; auto-deploy on merge to main with health-check rollback (REQ-10, NFR-04) |
| Auth | JWT issuance and validation, password hashing (NFR-02, NFR-05, CON-05) |

### 3.5 Linked documents

- Requirements Document v1.1 (2026-11-03): [docs/Requirements_Document.pdf](docs/Requirements_Document.pdf)
- Technical Specification v1.1 (2026-11-03): [docs/Technical_Specification.pdf](docs/Technical_Specification.pdf)
- Test and Validation Plan v1.0 (2026-11-04): [docs/Test_Plan.pdf](docs/Test_Plan.pdf)
- D1 Detailed Design v1.0 (2026-11-24): [docs/D1_Detailed_Design.pdf](docs/D1_Detailed_Design.pdf)
- Traceability matrix (standalone copy): [traceability-matrix.md](traceability-matrix.md)

### 3.6 Traceability matrix

Every requirement ID maps to a design element and at least one test case, with no orphans either way. Test-case groups are written procedures in the Test Plan; as of November 30, 2026 none have been executed yet (execution is scheduled against milestones M6–M8 on December 4, 2026 and M11 on February 22, 2027), so the matrix traces requirements to test cases, not to passing results.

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

**Orphan report.** Requirement IDs with no design element: none (16 of 16 mapped). Requirement IDs with no test case: none (16 of 16 mapped). Test-case groups with no requirement ID: none (16 of 16 mapped). Constraints CON-01 through CON-07 have no test case by design; they are verified by design review or code inspection, as documented in the standalone [traceability-matrix.md](traceability-matrix.md).

---
## 4. Project Tasks and Timeline

### 4.1 Work breakdown and ownership

The work breakdown below is from the Week 8 plan (Assignment 6), restated November 17, 2026. Each member owns six tasks (four small, two large); the non-owner carries a 20% review share on every task, so all work is reviewed by the other teammate.

| Owner | Area | Tasks |
|---|---|---|
| Riley Boughner (Backend Engineer) | Backend and data model; observability and logging; deployment and CI/CD | Requirements, Technical Specification, Test Plan, D1 data model and API contract, logging middleware (REQ-03, NFR-06), deployment pipeline (REQ-10, NFR-04) |
| Eli Fouts (Frontend Engineer and Content Moderator) | Erasure flows and anonymization; Explore and moderation; accessibility and testing | Erasure pipeline (REQ-04, REQ-05, REQ-06), Explore tag filter (REQ-07), Admin/Moderation Console (REQ-08), accessibility labeling (REQ-09), test execution |

Planned effort from the Week 8 plan: Riley 121 hours, Eli 120 hours, an even split with shared review on everything. That figure is the full-project estimate (fall plus spring), not the fall-semester notebook total; the fall notebook (Weeks 1–14) is documented separately and totals 62 reconstructed hours for Riley (see Appendix and `notebooks/boughner_notebook.md`).

### 4.2 Semester timeline, Weeks 1–14 (Fall 2026)

| Week | Dates | Milestone / deliverable |
|---|---|---|
| 1 | Aug 24–30 | Course start; team formation; DevBits repo orientation |
| 2 | Aug 31–Sep 6 | Codebase orientation; existing auth/posting/feed review |
| 3 | Sep 7–13 | Constraints Essay (CON-01 through CON-07) |
| 4 | Sep 14–20 | User stories consolidated (User_Stories.md) |
| 5 | Sep 21–27 | D0 high-level design (graded 98/100) |
| 6 | Sep 28–Oct 4 | User_Stories.md v1.0 (UC-01, UC-02); use-case acceptance criteria |
| 7 | Oct 5–11 | D1 detailed design drafting (D1 due Oct 8) |
| 8 | Oct 12–18 | Week 8 Task List and Milestones plan (WBS, PERT estimates) |
| 9 | Oct 19–25 | D2 integration design (graded 100/100); Requirements v1.0 drafting |
| 10 | Oct 26–Nov 1 | Requirements Document v1.0 (Oct 28) |
| 11 | Nov 2–8 | Requirements v1.1 and Technical Specification v1.1 (Nov 3); advisor review Nov 3; Test Plan v1.0 (Nov 4) |
| 12 | Nov 9–15 | Assignment 11 ethics statement (drafted Nov 9, submitted Nov 11, 9:15 PM) |
| 13 | Nov 16–22 | Presentation deck (Nov 17); advisor meeting Nov 17; A12 submitted Nov 18, 11:23 PM; A13 submitted Nov 18, 11:32 PM |
| 14 | Nov 23–29 | D1 finalized and submitted Nov 24, 1:09 PM; A9 and A10 submitted Nov 24, 12:49 PM; A15 submitted Nov 25, 6:31 PM |
| 15 | Nov 30–Dec 6 | A14 Design Report + Notebook + Assessment due Dec 2, 11:59 PM; A16 ABET Survey due Dec 4, 11:59 PM |

### 4.3 Forward milestones (Spring 2027)

From the Test Plan, Section 7. These are the gates the test-case groups in Section 3.6 execute against.

| Milestone | Date | Test activity | Owner |
|---|---|---|---|
| M6, Observability foundations ready | Dec 4, 2026 | Unit tests for the error-code taxonomy; TC-03 against every known error path | Riley |
| M7, Compliance backend ready | Dec 4, 2026 | TC-04, TC-05, TC-06 against the migrated schema | Eli |
| M8, Fall checkpoint | Dec 4, 2026 | M6/M7 reviewed together with the advisor; any Must case still failing is flagged | Riley and Eli |
| M9, CI/CD pipeline live | Feb 4, 2027 | TC-10a, TC-10b, first NFR-04 data point | Riley |
| M10, Deployment runbook, Explore, accessibility ready | Feb 12, 2027 | TC-07, TC-09, rollback runbook exercised live for TC-14b | Riley (runbook), Eli (Explore, accessibility) |
| M11, Core feature complete | Feb 22, 2027 | TC-01, TC-02, TC-08, TC-11, TC-13, TC-15, TC-16 run end to end | Riley and Eli |
| M12, Integration and regression pass | Mar 9, 2027 | Full regression; `go test` and Jest green in CI | Riley and Eli |
| M13, Feature freeze | Mar 22, 2027 | No new test cases; bug-fix verification only | Riley and Eli |
| M14, Final demo rehearsal | Apr 6, 2027 | Live rerun of acceptance cases (TC-04, TC-05, TC-08, TC-09, TC-13) in front of the advisor | Riley and Eli |
| M15, Week 14 report and final presentation | Apr 16, 2027 | Final test-plan actuals versus plan; all Status columns closed out | Riley and Eli |

---

## 5. ABET Concerns Essay

An app that stores people's posts and personal info comes with responsibilities beyond the feature list. These are the ABET concerns that shaped our design: ethics, privacy, security, accessibility, and teamwork.

**Ethics and the feed.** Our first constraint (CON-01) is no ads, no engagement ranking, no infinite scroll, and no notifications meant to pull people back in. The feed order is random, not based on popularity. We did this on purpose. Ranking by engagement rewards outrage and people who are already popular, and it turns progress updates into a fight for attention. We decided against it in the Week 3 Constraints Essay and put it in the requirements (the Won't list rules out public follower/like counts and engagement-ranked feeds). The Explore filter (REQ-07) only uses recency and tags, never follower count (CON-04), so people get found for what they built. Interacting is optional too (CON-02): you can post and leave without having to like or follow anything to see content.

**Privacy and deleting your account.** The biggest ethical piece of this release is account deletion (REQ-04, REQ-05, REQ-06, CON-07). If someone wants to leave, they get 14 days to change their mind. After that their posts are anonymized instead of deleted, so other people's threads don't break, and their media is removed within 30 days. If we can't verify a deletion request, we don't say whether the account exists, since that by itself leaks information. We only collect what the app needs, we don't sell data, and deleting is easy. Our Assignment 11 ethics statement (submitted November 11, 2026) covered the incident side of this: a real scenario, internal notice within 24 hours, stakeholder notice within 48 hours, and an actual plan for when something goes wrong.

**Security.** We treat security as something we owe users. Passwords are hashed with bcrypt or argon2 and never show up in logs (NFR-05). Tokens expire within 24 hours and everything is HTTPS (NFR-02). All database queries are parameterized, and we have input validation, upload size/type limits, and rate limiting (CON-06). Structured error logging (REQ-03) lets us figure out a problem from the logs without asking the user to make it happen again.

**Accessibility.** If the app only works for sighted users, we leave people out. REQ-09 requires labels and alt text on the main screens (feed, Stream, profile, composer), and the app has to work on older phones and slow connections (CON-03). This release only covers the main screens. A full WCAG AA audit is future work, and we'd rather say that than claim we did it.

**Teamwork.** With two people and an even split (121/120 hours), we both have to actually share the work. Each of us reviews 20% of the other's tasks, and every document here was checked by the other person. The advisor reviews on November 3 and 17 changed things: the Must list went from 9 of 16 down to 7 because Dylan said it wasn't a real priority list, and we added NFR-06 because "add logging" isn't a requirement without a number. We also messed some things up. D1 was turned in late (November 24, due October 8) and got 0/100, and our docs sat as local files for weeks before we submitted them. We're putting that in the notebooks and self-assessments instead of hiding it.

**Bigger picture.** In a lot of places, people have a legal right to have their data deleted. Our deletion pipeline is built to handle that even though the requirements don't name a specific law. The moderation console (REQ-08) is there because if anyone can post, we need to be able to take reported posts down fast, in one action, with a record of it. Both come from the same idea: people rely on a social app, so whoever runs it is responsible for what happens on it.

---

## 6. PPT Slideshow

The team's presentation deck is `DevBits_Presentation_Final` (9 slides, 600 seconds, 300 seconds per presenter), presented and recorded the week of November 16–18, 2026. A12 was submitted November 18, 2026 at 11:23 PM; A13 was submitted November 18, 2026 at 11:32 PM.

- Deck (PDF): [Presentation/DevBits_Presentation_Final.pdf](Presentation/DevBits_Presentation_Final.pdf)
- Deck (PPTX): [Presentation/DevBits_Presentation_Final.pptx](Presentation/DevBits_Presentation_Final.pptx)
- Advisor feedback: [Presentation/Advisor_Feedback.pdf](Presentation/Advisor_Feedback.pdf)
- Recording plan and run sheet: [Presentation/Recording_Plan.md](Presentation/Recording_Plan.md), [Presentation/Run_Sheet.md](Presentation/Run_Sheet.md)
- Recorded video (3 minutes): Google Drive link submitted in the A13 Canvas comment.

| Slide | Title | Speaker | Seconds |
|---|---|---|---|
| 1 | Title | Riley | 40 |
| 2 | Team | Eli | 30 |
| 3 | Abstract | Riley | 60 |
| 4 | User stories and design | Eli | 90 |
| 5 | Constraints | Riley | 60 |
| 6 | Progress | Riley | 80 |
| 7 | Expected accomplishments | Eli | 70 |
| 8 | Division of work | Eli | 50 |
| 9 | Try it Out (Expo demo) | Riley + Eli | 120 |
| | Total | 300 s each | 600 |

The deck was reviewed by advisor Dylan Jahns at the November 17, 2026 meeting (15 minutes, Riley + Eli present). No changes were requested. Four design questions from the deck remain open and are recorded in Advisor_Feedback.md: Explore multi-tag matching (assumed OR, pending confirmation), local-disk versus S3 media storage, the missing D0 diagram on slide 4, and confirmation that no code path depends on the old hard-delete handler.

One clarification for graders comparing the deck against the requirements: the Constraints slide (slide 5) describes the live product's current state — a 64 MB upload limit and 7-day logins — while this report's design targets are stricter: REQ-01 rejects media over 10 MB, and NFR-02 caps JWT expiry at 24 hours. The deck numbers are the pre-existing product behavior; the requirement numbers are what the senior-design slice is designed to enforce. The two are not in conflict once that distinction is made, but the slide does not state it, so it is stated here.

---

## 7. Self-Assessment Essays

### Riley Boughner — self-assessment (draft for Riley's review)

I am the team's Backend Engineer. My work this semester is the project documentation and the backend design: the Requirements Document (v1.0 and v1.1), the Technical Specification (v1.1), the Test and Validation Plan (v1.0), and the D1 detailed design, plus the Assignment 11 ethics statement and my share of the presentation deck (title, abstract, constraints, progress, and the Expo demo). I also own the observability and logging design (REQ-03, NFR-06) and the deployment pipeline (REQ-10, NFR-04) in the work breakdown.

What I did well: the documentation is complete and internally consistent. The Requirements, Technical Specification, and Test Plan were cross-checked against each other before submission, and the traceability matrix in Section 3.6 has no orphans in either direction. The advisor review on November 3 produced real changes to the requirements rather than cosmetic ones, which is evidence the review process worked. I kept the team's evidence trail intact: every dated deliverable in this report is a real file with a real submission timestamp on Canvas.

What I did not do well: D1 was submitted late (November 24 against an October 8 due date) and graded 0/100. The design work was done on time in substance — the D1 content was drafted in early October — but it was not assembled and submitted until seven weeks after the deadline, and the grade reflects that. That is the clearest miss of my semester. A second miss is that the senior-design documents lived as local files for weeks (Requirements, Technical Specification, and Test Plan were not submitted until November 24) instead of being committed to the repository as they were written, which is why the repository has no commits from me in the fall semester. A third is that I have not contributed code to the main repository this semester; my contributions are documentation and design, and the implementation work (REQ-01 through REQ-10) is still ahead of us in the spring.

What I will change: commit documents to the repository the week they are written instead of batching them at the end, and treat a deadline as the submission date rather than the date the content is "mostly done." For the spring, my priorities are the logging middleware (REQ-03, M6, December 4) and the CI/CD pipeline (REQ-10, M9, February 4), and getting my first code commits into the main repository.

### Eli Fouts — self-assessment

I'm the Frontend Engineer and Content Moderator. I own the repo, the frontend, account deletion and anonymization (REQ-04, REQ-05, REQ-06), the Explore tag filter (REQ-07), the admin/moderation console (REQ-08), and accessibility and testing (REQ-09).

What went well: I kept the actual app moving while the docs were being written. It's on TestFlight and in closed release, the admin console works, and the demo works. I made the fall commits to the main repo (November 16–17, the QR code feature and new release) and did my part of the presentation (user stories, expected accomplishments, and division of work slides).

What didn't go well: I didn't keep a weekly notebook, so I had to rebuild mine at the end from the repo and our assignment dates. Most of my frontend design work for deletion, Explore, and moderation is planned but only partly built. I also left some things open at the end of the semester, like the deck and video links on the team spreadsheet and peer reviews of other teams.

What I'll change: keep notes every week, push work to the repo as I go instead of keeping it local, and finish the deletion flow first in the spring since the compliance tests (M7) depend on it.

— Eli Fouts, December 2, 2026

---

## 8. Professional Biographies

**Riley Boughner** is a senior in Computer Science at the University of Cincinnati. He is the Backend Engineer on the DevBits senior-design team, responsible for the project documentation (Requirements, Technical Specification, Test Plan, D1) and the backend, observability, and deployment design.

**Eli Fouts** is a senior in Computer Science at the University of Cincinnati. He is the Frontend Engineer and Content Moderator on the DevBits senior-design team, owns the team's working repository, and is responsible for the erasure flows, Explore and moderation, accessibility, and testing.

**Dylan Jahns** is the team's project advisor.

---

## 9. Budget

There have been no expenses to date on this project. No hardware, software, services, or materials have been purchased for DevBits senior-design work in Fall 2026, and no items have been donated.

---

## 10. Appendix

### 10.1 References

1. Requirements Document v1.1, DevBits, November 3, 2026. [docs/Requirements_Document.pdf](docs/Requirements_Document.pdf)
2. Technical Specification v1.1, DevBits, November 3, 2026. [docs/Technical_Specification.pdf](docs/Technical_Specification.pdf)
3. Test and Validation Plan v1.0, DevBits, November 4, 2026. [docs/Test_Plan.pdf](docs/Test_Plan.pdf)
4. D1 Detailed Design v1.0, DevBits, November 24, 2026. [docs/D1_Detailed_Design.pdf](docs/D1_Detailed_Design.pdf)
5. User Stories and Use Cases v1.0, DevBits, September 28, 2026. [assignments/User_Stories.md](assignments/User_Stories.md)
6. Assignment 11 Ethics Statement, DevBits, submitted November 11, 2026, 9:15 PM EST (10 pages).
7. DevBits Presentation Final (9 slides), submitted as A12 November 18, 2026, 11:23 PM EST and A13 November 18, 2026, 11:32 PM EST. [Presentation/DevBits_Presentation_Final.pdf](Presentation/DevBits_Presentation_Final.pdf)
8. CS5001 Fall Advisor Feedback Rubric (Assignment 15), completed by Dylan Jahns: "very good" in all four categories, submitted November 25, 2026, 6:31 PM EST. Submitted with A14 as the advisor assessment; see the note in Section 10.4.
9. Traceability matrix (standalone copy): [traceability-matrix.md](traceability-matrix.md)

### 10.2 Repository links

- Main repository: https://github.com/devbits-go/DevBits
- This report is `senior-design/README.md`; the PDF export is submitted to Canvas alongside the repo link.
- Notebooks: `notebooks/boughner_notebook.md` (Riley), `notebooks/fouts_notebook.md` (Eli).
- Tag: `cs5001-final`. [NEEDS RILEY: the tag does not exist yet. It must be created on the main repository after the report and notebooks are committed. Riley's push access to the main repository is unconfirmed; see gaps.md.]

### 10.3 Meeting notes

- **November 3, 2026 — Advisor review (Requirements/Technical Specification v1.1).** Attendees: Riley Boughner, Eli Fouts, Dylan Jahns. The advisor flagged the Must set (9 of 16) as not a real prioritization; REQ-03 and NFR-05 were reclassified from Must to Should. NFR-06 (logging overhead at most 5 ms p95) was added at the advisor's request. CON-07 (data minimization) was added after discussion of the erasure pipeline's privacy framing. The traceability matrix was reviewed row by row; no orphans found.
- **November 17, 2026 — Advisor meeting (presentation review).** Attendees: Riley Boughner, Eli Fouts, Dylan Jahns. Duration: 15 minutes. Dylan reviewed the presentation deck and requested no changes. Four design questions remain open (Explore tag matching, local disk versus S3, missing D0 diagram on slide 4, hard-delete handler replacement); recorded in Advisor_Feedback.md.
- No other advisor meetings are recorded for Fall 2026.

### 10.4 Evidence of 45 hours of effort per member

Riley Boughner: 62 hours, Weeks 1–14, documented in `notebooks/boughner_notebook.md`. Every entry is labeled reconstructed with its basis, because no contemporaneous notebook was kept; Riley must verify the hours before submission. The notebook close-out (total hours, and the reconciliation against the Week 8 plan's 121-hour full-project estimate) is in the notebook file.

Eli Fouts: 56 hours, Weeks 1–14, documented in `notebooks/fouts_notebook.md`. Like Riley's, every entry is marked reconstructed with what it's based on. Eli signed the verification statement on December 2, 2026. The notebook also shows how the 56 fall hours fit the Week 8 plan's 120-hour estimate.

Advisor assessment: the signed advisor assessment for A14 is submitted as a separate PDF. The form used is the same CS5001 advisor rubric completed for Assignment 15 (November 25, 2026), in which Dylan Jahns rated the team "very good" in all four categories (Fall Design Report Content, Design Report Presentation, Project Complexity, Creativity and Innovation) and signed it. A14 does not explicitly state that the A15 rubric satisfies its advisor-assessment requirement; the reuse is flagged here and in gaps.md so the instructor can see the basis. If a separate A14-specific advisor form is required, it will need Dylan's signature before submission.

### 10.5 Grading record (for reference)

- D0: 98/100. D1: 0/100 (submitted late, November 24 against an October 8 due date). D2: 100/100.
- A9 (Requirements + Technical Specification): submitted November 24, 12:49 PM (late). A10 (Test Plan): submitted November 24, 12:49 PM (late). A11 (ethics statement): submitted November 11, 9:15 PM. A12: submitted November 18, 11:23 PM. A13: submitted November 18, 11:32 PM. A15 (advisor assessments): submitted November 25, 6:31 PM.
