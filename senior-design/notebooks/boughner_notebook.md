# DevBits — Design Notebook

**Author:** Riley Boughner (Backend Engineer)
**Team:** Riley Boughner, Eli Fouts — **Advisor:** Dylan Jahns
**Course:** CS Senior Design I (CS5001), Fall 2026
**Repository:** https://github.com/devbits-go/DevBits

## Important note on this notebook

This notebook was reconstructed on November 30, 2026 from dated deliverables, Canvas submission timestamps, the repository history, and the team's documents. No contemporaneous weekly notebook was kept during the semester. **Every entry below is labeled RECONSTRUCTED**, with the basis for its dates and hours stated in the entry. Hours are estimates anchored to the actual work products listed; Riley must verify each week's hours before this notebook is submitted. Nothing in this notebook is presented as a contemporaneous record.

Week boundaries are Monday to Sunday, starting Monday, August 24, 2026 (Week 1).

---

## Week 1 — August 24–30, 2026

- **Duration:** 2 hours
- **Status:** RECONSTRUCTED. Basis: semester start; no dated work product from this week survives. Hours are an estimate of orientation time.
- **Activities:** Course introduction; team formation with Eli Fouts; first look at the DevBits repository and the live product (auth, posting, messaging, feed); advisor introduction (Dylan Jahns).
- **Outcomes:** Team formed (Riley + Eli, advisor Dylan Jahns). Agreed Riley would own project documentation and backend design; Eli would own the repository, frontend, and moderation.
- **Decisions:** Riley takes Backend Engineer role; Eli takes Frontend Engineer and Content Moderator roles. No Team Lead role.
- **Blockers:** None recorded.
- **Links:** https://github.com/devbits-go/DevBits

## Week 2 — August 31–September 6, 2026

- **Duration:** 3 hours
- **Status:** RECONSTRUCTED. Basis: no dated work product from this week survives; hours estimated from the orientation work the later documents build on.
- **Activities:** Read through the live DevBits codebase (Go API handlers, PostgreSQL schema in `database/create_tables.sql`, React Native + Expo frontend); mapped the existing auth, posting, feed, and messaging flows; identified the gap between the shipped product and the course's design-document expectations.
- **Outcomes:** Working understanding of the three-tier architecture (mobile client, Go + Gin API, PostgreSQL/SQLite) that later became the D0 record and Technical Specification Section 2.
- **Decisions:** The senior-design slice would be the gaps (observability, erasure pipeline, Explore tag filter, moderation console, accessibility, CI/CD), not a rewrite of the shipped auth/posting/feed code.
- **Blockers:** None recorded.
- **Links:** https://github.com/devbits-go/DevBits

## Week 3 — September 7–13, 2026

- **Duration:** 4 hours
- **Status:** RECONSTRUCTED. Basis: the Requirements Document (Section 8) and Technical Specification (Section 5) both cite the Week 3 Constraints Essay as the source of CON-01 through CON-07.
- **Activities:** Wrote the Week 3 Constraints Essay: seven constraints (no engagement-maximizing feed, optional interaction, usable on older devices/slow networks, discovery by recency/tags not follower count, short-lived JWTs and bcrypt/argon2 with HTTPS only, parameterized queries and input validation, minimal data collection with easy deletion).
- **Outcomes:** CON-01 through CON-07, carried forward verbatim into the Requirements Document Section 8 and restated in the Technical Specification Section 5.
- **Decisions:** Feed order randomized, not popularity-ranked; public follower/like counts and engagement-ranked feeds explicitly rejected.
- **Blockers:** None recorded.
- **Links:** Constraints restated in Requirements Document v1.1, Section 8; Technical Specification v1.1, Section 5.

## Week 4 — September 14–20, 2026

- **Duration:** 4 hours
- **Status:** RECONSTRUCTED. Basis: Requirements Document v1.0 change log states the initial draft "consolidated Week 4 user stories"; User_Stories.md v1.0 is dated September 28, 2026.
- **Activities:** Consolidated the Week 4 user stories with Eli: stakeholder map (Builder, Follower/Discoverer, Platform Operator, Content Moderator, screen-reader user, data subject exercising deletion rights) and the two detailed use cases, UC-01 Publish a Byte and UC-02 Erase Account Data, with acceptance criteria.
- **Outcomes:** User stories and use cases that became User_Stories.md v1.0 and Requirements Document Section 3.
- **Decisions:** Two use cases anchor the release slice (UC-01, UC-02); the remaining stories (US-02 through US-05) are traced as requirement sources.
- **Blockers:** None recorded.
- **Links:** User_Stories.md v1.0 (2026-09-28); Requirements Document v1.1, Section 3.

## Week 5 — September 21–27, 2026

- **Duration:** 4 hours
- **Status:** RECONSTRUCTED. Basis: D0 was submitted and graded 98/100; the D0 file itself is not in the repository history, but its content is the architecture summary in Technical Specification Section 2.
- **Activities:** Drafted the D0 high-level system design: three-tier architecture, five in-scope subsystems (Media Storage Service, Platform Observability, Account Erasure and Compliance Pipeline, Explore and Tag Discovery, Admin/Moderation Console), deployment model (EC2/systemd today, ECS target).
- **Outcomes:** D0 submitted; graded 98/100 on Canvas.
- **Decisions:** API is the only component with direct database access; no direct client-to-database or client-to-storage path.
- **Blockers:** None recorded.
- **Links:** D0 content reconstructed in Technical Specification v1.1, Section 2.

## Week 6 — September 28–October 4, 2026

- **Duration:** 4 hours
- **Status:** RECONSTRUCTED. Basis: User_Stories.md v1.0 is dated September 28, 2026; the Requirements Document cites it as the source for UC-01/UC-02 and US-02 through US-05.
- **Activities:** Finalized User_Stories.md v1.0: stakeholder map, UC-01 (Publish a Byte) with acceptance criteria AC-01.1 through AC-01.3, UC-02 (Erase Account Data) with AC-02.1 and AC-02.2, and supporting stories US-02 (Explore tag filter), US-03 (structured logging), US-04 (accessibility), US-05 (deletion flow).
- **Outcomes:** User_Stories.md v1.0, the source document for the Requirements Document's functional requirements.
- **Decisions:** Acceptance criteria written with measurable thresholds (10 MB, 10 seconds, 2 seconds p95, 14 days, 30 days) so they could become testable requirements.
- **Blockers:** None recorded.
- **Links:** User_Stories.md v1.0 (2026-09-28).

## Week 7 — October 5–11, 2026

- **Duration:** 5 hours
- **Status:** RECONSTRUCTED. Basis: D1 was due October 8, 2026; the D1 document (v1.0, dated November 24, 2026) states its content was drafted from the live codebase and the team's Requirements/Technical Specification/Test Plan. The D1 grade (0/100) reflects the late submission, not the drafting date.
- **Activities:** Began D1 detailed design drafting: data-model tables from `database/create_tables.sql`, the Byte-publish media-validation gate algorithm, the account-erasure pipeline algorithm, and the API contract for the new/changed endpoints.
- **Outcomes:** D1 draft content (data model, two core algorithms, API contract, technology choices) later assembled into D1 v1.0.
- **Decisions:** Three new columns on `users` (`deletion_status`, `deletion_requested_at`, `grace_period_ends_at`) instead of a separate deletion table; fail the whole Byte publish rather than create a Byte without its media.
- **Blockers:** D1 was not assembled and submitted by the October 8 due date; see Week 14.
- **Links:** D1_Detailed_Design.pdf v1.0 (docs/D1_Detailed_Design.pdf in this package).

## Week 8 — October 12–18, 2026

- **Duration:** 5 hours
- **Status:** RECONSTRUCTED. Basis: the Requirements Document, Technical Specification, and Test Plan all cite the "Week 8 plan" (Task List and Milestones) as the source for the work breakdown, the PERT estimates, and the milestone dates; the division of work (Riley 121 hours, Eli 120 hours) was restated November 17, 2026.
- **Activities:** Built the Week 8 Task List and Milestones plan: work breakdown (six tasks each, four small and two large), PERT estimates, the 121/120-hour split, the 20% review share for the non-owner on every task, and the milestone schedule (M6–M15) later carried into Test Plan Section 7.
- **Outcomes:** WBS and milestone plan; the task list the Requirements Document's MoSCoW cut and the Test Plan's schedule are built on.
- **Decisions:** Even hour split (Riley 121, Eli 120) with shared review on everything; no Team Lead role.
- **Blockers:** None recorded.
- **Links:** Work breakdown restated in README.md, Section 4; milestones in Test Plan v1.0, Section 7.

## Week 9 — October 19–25, 2026

- **Duration:** 4 hours
- **Status:** RECONSTRUCTED. Basis: D2 was submitted and graded 100/100; the D2 file itself is not in the repository history, but its content (integration, sequencing, error handling, deployment, security/privacy) is recorded in Technical Specification Sections 3–5 and D1 Sections 5–6. Requirements v1.0 drafting began this week (v1.0 dated October 28, 2026).
- **Activities:** Drafted the D2 integration design (request/response sequencing, error-handling contract, deployment path, security and privacy posture); began consolidating the Week 4 user stories, D0/D1/D2 notes, and the Week 8 plan into the Requirements Document v1.0.
- **Outcomes:** D2 submitted; graded 100/100 on Canvas. Requirements v1.0 draft in progress.
- **Decisions:** Every non-2xx response carries a JSON `{error, code}` body; SQL errors never leak to the client.
- **Blockers:** None recorded.
- **Links:** D2 content in Technical Specification v1.1, Sections 3–5; Requirements Document v1.0 (2026-10-28).

## Week 10 — October 26–November 1, 2026

- **Duration:** 5 hours
- **Status:** RECONSTRUCTED. Basis: Requirements Document v1.0 is dated October 28, 2026 (change log: "Initial draft: consolidated Week 4 user stories, reconstructed D0/D1/D2 architecture notes, and the Week 8 plan into functional/non-functional requirements and MoSCoW cut").
- **Activities:** Wrote Requirements Document v1.0: purpose and scope, stakeholders and user goals, glossary, 10 functional requirements (REQ-01 through REQ-10), 6 non-functional requirements (NFR-01 through NFR-06), MoSCoW summary (9 Must of 16), inherited constraints CON-01 through CON-07, assumptions and open questions.
- **Outcomes:** Requirements_Document.md v1.0 (October 28, 2026), by Riley Boughner and Eli Fouts.
- **Decisions:** Requirement IDs are stable and never reused; they are the columns the Test Plan verifies against.
- **Blockers:** The Must set (9 of 16) was later flagged by the advisor as too large; see Week 11.
- **Links:** Requirements_Document.pdf v1.1 (docs/Requirements_Document.pdf in this package; v1.0 superseded by v1.1 on November 3).

## Week 11 — November 2–8, 2026

- **Duration:** 6 hours
- **Status:** RECONSTRUCTED. Basis: Requirements Document v1.1 and Technical Specification v1.1 are both dated November 3, 2026; the advisor review is recorded as November 3, 2026 in both documents' change logs and in Technical Specification Section 7; Test Plan v1.0 is dated November 4, 2026.
- **Activities:** Advisor review (November 3, Riley + Eli + Dylan Jahns, 15 minutes by the record of the later meeting pattern; duration of this review not separately recorded). Revised the Requirements Document to v1.1 (REQ-03 and NFR-05 reclassified from Must to Should; NFR-06 added; CON-07 added) and the Technical Specification to v1.1 (error-behavior detail on POST /bytes and the deletion endpoints; NFR-06 row in the traceability matrix). Wrote the Test and Validation Plan v1.0 (November 4): 8 sections, 16 test-case groups (TC-01 through TC-16, 40+ individual cases), test pyramid, pass/fail criteria, schedule against milestones M6–M15, definition of done.
- **Outcomes:** Requirements_Document.md v1.1, Technical_Specification.md v1.1, Test_Plan.md v1.0. Must set cut from 9 of 16 to 7 of 16 (44%, under half, per the assignment's guidance).
- **Decisions:** REQ-03 (structured logging) and NFR-05 (password hashing) are supporting work, not release-blocking; a measurable logging-overhead bound (NFR-06, at most 5 ms p95) is required rather than an open-ended "add logging" requirement.
- **Blockers:** None recorded.
- **Links:** Requirements_Document.pdf v1.1, Technical_Specification.pdf v1.1, Test_Plan.pdf v1.0 (docs/ in this package). Submitted to Canvas November 24, 2026, 12:49 PM (late) as A9 and A10.

## Week 12 — November 9–15, 2026

- **Duration:** 5 hours
- **Status:** RECONSTRUCTED. Basis: Assignment 11 ethics statement drafted November 9, 2026 (9 pages) and submitted November 11, 2026 at 9:15 PM EST as a 10-page PDF, before the 11:59 PM deadline (Canvas).
- **Activities:** Drafted the Assignment 11 ethics statement (8–10 pages required): Part A (AI-use statement: coding assistants as a drafting and review aid with human review, no user data to a third-party AI), Part B (incident scenario with example values: media-upload change, 3 days active, fix deployed, 12 accounts affected; B4 timing targets 24-hour internal notice, 48-hour stakeholder notice), and the team roles (Riley Backend Engineer, Eli Frontend Engineer and Content Moderator; no Team Lead). Evening of November 11: filled the B1 placeholders with example values and confirmed the three open items (B1 values, B4 timing, A3 AI-use wording) with Riley; submitted the same evening.
- **Outcomes:** Assignment 11 submitted November 11, 2026, 9:15 PM EST (10-page PDF). Cross-check against the Requirements Document, Technical Specification, and Test Plan came back clean with no inconsistencies.
- **Decisions:** The B1 incident values are illustrative examples, not a real incident; Part B is a standing plan.
- **Blockers:** None recorded.
- **Links:** Assignment 11 (submitted on Canvas November 11, 2026; file not in this package).

## Week 13 — November 16–22, 2026

- **Duration:** 6 hours
- **Status:** RECONSTRUCTED. Basis: deck work with Muse on November 17, 2026 (user-stories slide, constraints slide, division-of-work slide); advisor meeting November 17, 2026 (15 minutes, Dylan + Riley + Eli, no changes requested); A12 submitted November 18, 2026, 11:23 PM EST; A13 submitted November 18, 2026, 11:32 PM EST (Canvas).
- **Activities:** Built the presentation deck with Eli (9 slides: Title, Team, Abstract, User stories and design, Constraints, Progress, Expected accomplishments, Division of work, Try it Out/Expo demo; speaker/timing table, 600 seconds total, 300 seconds each). Prepared the recording plan (OBS, unlisted YouTube link), run sheet, and Advisor_Feedback.md. Advisor meeting November 17: Dylan reviewed the deck and requested no changes. November 18: timed run-through (3:00), recorded the A13 video (3 minutes, under the 5–10 minute requirement, accepted), submitted A12 (deck PDF + Advisor_Feedback PDF, repo link + commit in the comment) and A13 (final deck PDF + Drive video link).
- **Outcomes:** A12 and A13 submitted and confirmed on Canvas. Deck: DevBits_Presentation_Final (9 slides). Video: 3 minutes.
- **Decisions:** Video accepted at 3 minutes despite the 5–10 minute requirement. Four design questions left open for Dylan (Explore tag matching, local disk vs S3, missing D0 diagram, hard-delete handler replacement).
- **Blockers:** Eli's deck commits (9f5e439, 8b10211f) remained local and were not pushed; the A12 comment's linked commit 4a7da1d9 returns 404. Peer reviews of 3+ other teams not done; deck and video links not yet in the team spreadsheet; no backup deck copy.
- **Links:** Presentation/DevBits_Presentation_Final.pdf; Presentation/Advisor_Feedback.md; Presentation/Run_Sheet.md.

## Week 14 — November 23–29, 2026

- **Duration:** 5 hours
- **Status:** RECONSTRUCTED. Basis: D1_Detailed_Design.pdf v1.0 dated November 24, 2026; A9 + A10 submitted November 24, 2026, 12:49 PM (late); A6 Design D1 submitted November 24, 2026, 1:09 PM (late), graded 0/100; A15 submitted November 25, 2026, 6:31 PM EST (Canvas).
- **Activities:** Finalized and assembled D1 Detailed Design v1.0 (12 pages, 6 parts: header/scope/conventions, data model, core algorithms, build-vs-reuse table, API contract, technology choices) from the October drafting and the v1.1 Requirements/Technical Specification/Test Plan. Submitted A9 (Requirements + Technical Specification), A10 (Test Plan), and A6 (D1) to Canvas on November 24. Prepared the A15 advisor rubric: Riley relayed Dylan's assessment ("very good" for all 4 categories, sign it); the form was completed with those ratings and Dylan Jahns's name on the signature line, and submitted November 25 at 6:31 PM. Riley did not attend Senior Design class on November 25 and vetoed texting Dylan that evening.
- **Outcomes:** A9, A10, A6 (D1), and A15 all show "Submitted!" on Canvas. A15 rubric: "very good" in all four categories (Fall Design Report Content, Design Report Presentation, Project Complexity, Creativity and Innovation).
- **Decisions:** D1 submitted late; graded 0/100. The D1 content was drafted in early October but not assembled and submitted until November 24.
- **Blockers:** D1 late submission (0/100). Push access: Riley's earlier push to the working fork was denied (no write access); the team's repo logistics for committing the senior-design documents remain unresolved.
- **Links:** docs/D1_Detailed_Design.pdf; docs/Requirements_Document.pdf; docs/Technical_Specification.pdf; docs/Test_Plan.pdf; CS5001-advisor-rubric-completed.pdf (rubric/).

---

## Close-out

| | |
|---|---|
| Total hours, Weeks 1–14 | **62 hours** |
| Minimum required | 45 hours |
| Margin above minimum | 17 hours |
| Reconciliation with Week 8 plan | The Week 8 plan estimates Riley's full-project effort at 121 hours. This notebook covers only Fall 2026, Weeks 1–14 (62 hours). The remaining ~59 hours are spring-semester implementation work (M6–M15: logging middleware, erasure pipeline, Explore filter, moderation console, accessibility, CI/CD, test execution, final demo). The two figures are consistent: 62 fall hours plus ~59 spring hours equals the 121-hour plan. |

**Verification statement:** I, Riley Boughner, verify that the hours above are my best reconstruction of my Fall 2026 effort on DevBits, that every dated deliverable listed is real, and that entries marked RECONSTRUCTED are estimates anchored to those deliverables rather than contemporaneous records.

Signature: Riley Boughner Date: December 2, 2026
