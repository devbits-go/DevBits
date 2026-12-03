# DevBits Design Notebook - Eli Fouts

**Role:** Frontend Engineer and Content Moderator
**Team:** Riley Boughner, Eli Fouts | **Advisor:** Dylan Jahns
**Course:** CS5001 Senior Design I, Fall 2026
**Repo:** https://github.com/devbits-go/DevBits

## Note

I didn't keep a weekly notebook during the semester, so I wrote this on December 2, 2026 using the repo history, our dated assignments, and the team documents. Every week is marked as reconstructed. Hours are my estimate (about 4 per week) based on what got done that week.

Weeks run Monday to Sunday. Week 1 starts August 24, 2026.

---

## Week 1 - Aug 24-30 (4 hrs, reconstructed)

- **What I did:** Course intro. Teamed up with Riley. Walked through the DevBits repo and the live app (login, posting, messaging, feed). Met our advisor, Dylan Jahns.
- **Result:** Team set. I own the repo, frontend, and moderation. Riley owns the docs and backend design.
- **Decisions:** I took the Frontend Engineer and Content Moderator roles. We don't have a team lead.
- **Based on:** Semester start, team formation.

## Week 2 - Aug 31-Sep 6 (4 hrs, reconstructed)

- **What I did:** Went through the React Native + Expo frontend and mapped the login, posting, feed, and messaging flows. Looked for where the app falls short of what the course wants.
- **Result:** Good picture of the client side, which I used later for D0.
- **Decisions:** My part of senior design is the account deletion flow, Explore tag filter, moderation console, and accessibility. Not rewriting the app.
- **Based on:** Frontend review that the later design docs build on.

## Week 3 - Sep 7-13 (4 hrs, reconstructed)

- **What I did:** Worked on the constraints with Riley. I focused on the frontend ones: works on older phones and slow networks, discovery by tags and recency instead of follower count, collect little data and make deletion easy.
- **Result:** These became CON-01 to CON-07 in the requirements.
- **Decisions:** Accessibility and low-end phone performance are constraints from the start, not extras.
- **Based on:** Week 3 Constraints Essay (cited in Requirements Sec. 8 and Tech Spec Sec. 5).

## Week 4 - Sep 14-20 (4 hrs, reconstructed)

- **What I did:** Put together the user stories with Riley. Listed the stakeholders (builder, follower, operator, moderator, screen-reader user, someone deleting their account) and wrote two use cases: UC-01 Publish a Byte and UC-02 Erase Account Data.
- **Result:** The stories and use cases the requirements and frontend flows are built on.
- **Decisions:** Account deletion gets its own full user flow (UC-02) instead of being buried in settings.
- **Based on:** Requirements Document v1.0 change log.

## Week 5 - Sep 21-27 (4 hrs, reconstructed)

- **What I did:** D0 design. Documented the current system from the frontend side: client structure, navigation, and the existing moderation tools.
- **Result:** D0 turned in, got 98/100.
- **Decisions:** Document the current system as it is and put the redesign effort into the gaps.
- **Based on:** D0 grade.

## Week 6 - Sep 28-Oct 4 (4 hrs, reconstructed)

- **What I did:** Frontend design for my part: how the Explore tag filter works, the screens and states for account deletion, and the layout of the admin/moderation console.
- **Result:** Input for the requirements and the frontend parts of D1.
- **Decisions:** Explore stays sorted by recency and tags. No engagement ranking.
- **Based on:** Frontend sections in the Requirements and Tech Spec.

## Week 7 - Oct 5-11 (4 hrs, reconstructed)

- **What I did:** D1 work on my side: deletion flow states, how anonymized posts show up, moderation console actions, and accessibility needs for the new screens.
- **Result:** Frontend and deletion material for D1.
- **Decisions:** Deleted users' posts show as "Deleted User" instead of just disappearing.
- **Based on:** D1 design period.

## Week 8 - Oct 12-18 (4 hrs, reconstructed)

- **What I did:** Made the Week 8 task list and milestones with Riley: six tasks each, PERT estimates, the hour split (Riley 121, me 120), 20% review on each other's tasks, and the milestone schedule.
- **Result:** The plan everything after this was built on.
- **Decisions:** I own the frontend, deletion, Explore filter, moderation console, accessibility, and testing tasks.
- **Based on:** Week 8 plan (cited in Requirements, Tech Spec, Test Plan); split restated Nov 17.

## Week 9 - Oct 19-25 (4 hrs, reconstructed)

- **What I did:** D2 from the frontend side: request/response order for deletion and Explore, the error format the app expects, and accessibility checks against the design.
- **Result:** D2 turned in, got 100/100.
- **Decisions:** The app shows a 403 as "not available" and doesn't say whether something is missing or blocked, for privacy.
- **Based on:** D2 grade.

## Week 10 - Oct 26-Nov 1 (4 hrs, reconstructed)

- **What I did:** Worked on the app: deletion flow on the client, Explore tag filter, and getting the next build ready.
- **Result:** Progress toward the November release.
- **Decisions:** Ship through TestFlight and closed release instead of waiting for one big release.
- **Based on:** Work leading up to the November commits.

## Week 11 - Nov 2-8 (4 hrs, reconstructed)

- **What I did:** Advisor review on Nov 3 with Dylan and Riley. Went over the revised Requirements, Tech Spec, and Test Plan after Dylan pushed back on the Must list (REQ-03 and NFR-05 moved down, NFR-06 added).
- **Result:** Checked the revised docs from the frontend side. No orphan requirements in the traceability matrix.
- **Decisions:** My task list stays the same. NFR-06 (logging overhead) is a backend thing.
- **Based on:** Nov 3 advisor review.

## Week 12 - Nov 9-15 (4 hrs, reconstructed)

- **What I did:** Release prep: QR code feature, checked the build and TestFlight pipeline, cleaned up the moderation console before the presentation.
- **Result:** Release candidate ready.
- **Decisions:** QR code feature goes in the November release.
- **Based on:** Work right before the Nov 16-17 commits.

## Week 13 - Nov 16-22 (4 hrs, reconstructed)

- **What I did:** Committed the release to the main repo (QR Code + New release, README update) on Nov 16-17. Advisor meeting Nov 17 (15 min, both of us) to review the deck, no changes asked for. Did my slides: user stories, expected accomplishments, division of work. A12 and A13 turned in Nov 18.
- **Result:** App on TestFlight and closed release, admin console working, demo works. Presentation turned in on time.
- **Decisions:** Present the design as specified. Saved the four open design questions for spring.
- **Blockers:** Deck commits were still local as of Nov 19. Deck and video links weren't on the team spreadsheet yet.
- **Based on:** Repo commits Nov 16-17, Nov 17 meeting, A12/A13 submissions.

## Week 14 - Nov 23-29 (4 hrs, reconstructed)

- **What I did:** End of semester wrap-up: presentation follow-up, Cyber Defense slides with the group, prep for the advisor assessment (A15). Read through the final report from the frontend side.
- **Result:** Fall checkpoint stuff together. Spring tasks scoped (finish deletion pipeline, Explore filter, moderation console, accessibility, run the tests).
- **Decisions:** Spring build order follows the Week 8 milestones.
- **Blockers:** Peer reviews of 3+ other teams and the deck/video spreadsheet links were still open at the end of the week.
- **Based on:** End of semester assignments.

---

## Totals

**Fall hours (Weeks 1-14): 56**

The Week 8 plan has me at 120 hours for the whole project. This notebook is only fall. The other ~64 hours are spring work (finishing the deletion pipeline, Explore filter, moderation console, accessibility, testing, final demo). 56 + 64 = 120, so it lines up.

**Summary:** Fall was mostly design and keeping the app moving. We got the constraints, user stories, D0, D2, and the Week 8 plan done, and the app kept shipping through TestFlight and closed release. The frontend design for deletion, Explore, and moderation is done and partly built. Spring is finishing it and running the test plan.

**Verification:** I, Eli Fouts, confirm these hours are my best reconstruction of my Fall 2026 work on DevBits, every dated deliverable listed is real, and entries marked reconstructed are estimates based on those deliverables, not records kept at the time.

Signature: *Eli Fouts*   Date: December 2, 2026
