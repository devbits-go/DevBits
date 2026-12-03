# Advisor Feedback — DevBits Senior Design Presentation (Assignment 12)

**Advisor:** Dylan Jahns
**Team:** Riley Boughner, Eli Fouts
**Deck version:** DevBits_Presentation_Final.pptx (10 slides), commit `9f5e439`, Eli Fouts' fork — github.com/elifouts/DevBits, `Presentation/`
**Prepared:** November 18, 2026
**Status (Nov 18, 2026, 11:00 PM EST):** Advisor meeting held Nov 17, 2026. Dylan Jahns reviewed the presentation. No changes requested. Meeting lasted 15 minutes, per Riley Boughner. Time of day and location not recorded.

## 1. Meeting record

| | |
|---|---|
| Date | November 17, 2026 |
| Duration | 15 minutes |
| Attendees | Dylan Jahns, Riley Boughner, Eli Fouts |
| Format | Live meeting; time of day, location, and medium not recorded |
| Deck version reviewed | Draft from Nov 17, before the Nov 18 reorder and finalization into DevBits_Presentation_Final.pptx (commit `9f5e439`) |
| Outcome | Dylan reviewed the presentation and requested no changes |

## 2. Feedback log

| Slides | Advisor comment | Response | Change made | Owner | Status |
|---|---|---|---|---|---|
| All slides (general review) | No changes requested | None needed | None | — | Closed |

Dylan reviewed the presentation at the Nov 17 meeting and requested no changes, per Riley Boughner. No distinct comments were recorded. One row covers the general review.

## 3. Summary of changes

No changes were made from advisor feedback. Dylan requested none at the Nov 17 meeting. The Nov 18 edits (slide reorder, Team slide added, speaker/timing backup slide added, three typo fixes) were the team's own revisions, not from Dylan.

## 4. Open items

These are open questions from the deck and supporting docs for Dylan to answer. Each is phrased as the exact question to ask him.

| # | Item | Exact question for Dylan | Why it's open | Expected close |
|---|---|---|---|---|
| 1 | Explore tag-filter matching logic | "When a user selects multiple tags in Explore, should results match ANY selected tag (OR) or ALL selected tags (AND)? We've implemented OR as a placeholder — does that match the intended UX?" | `Run_Sheet.md` lists this as open (assumed OR, not decided). Not a firm decision in the deck. | Nov 16, 2026 (planned); or immediately if Dylan replies tonight |
| 2 | Media storage: local disk vs S3 | "We're storing uploaded media on local disk (`/uploads`) for this release. If/when the API moves to ECS, local disk won't persist across container restarts/scaling. Should we commit to S3 (or equivalent object storage) now, or is deferring that migration to a later sprint acceptable?" | `Run_Sheet.md` flags this as open, tied to a future ECS move, with no committed answer. | Before the ECS move; flag risk in A13 if unresolved |
| 3 | Missing D0 design diagram on slide 4 | "Slide 4 (User stories and design) doesn't yet include a D0/context-level design diagram. Is one expected for this submission, or is it acceptable to add for A13 alongside the D1/D2 diagrams already referenced?" | Slide 4 covers user stories but has no D0 diagram. `Recording_Plan.md` references D1/D2 backup slides, but D0 is absent. | Nov 16, 2026 (planned); before A13 submission |
| 4 | Hard-delete handler replacement | "The old hard-delete handler is being replaced by the grace-period + anonymization flow (REQ-04/REQ-05). We're assuming no other code path still depends on an immediate hard delete — can you confirm that's a safe assumption, or should we audit callers before removing it?" | `Run_Sheet.md` lists this as an unconfirmed assumption, not a verified fact. | Before removing/deprecating the old handler |
| 5 | Send draft deck + questions to Dylan for async review | (see `dylan_email_draft.md`) | Superseded. Feedback obtained in person at the Nov 17 meeting. Email no longer needed. | Closed Nov 17, 2026 |
| 6 | Receive and log advisor feedback | — | Done. Feedback received at the Nov 17 meeting and logged in Sections 1–2. | Closed Nov 17, 2026 |
| 7 | Incorporate any feedback received into the deck and this file | — | Done. No changes were requested. Nothing to incorporate. | Closed Nov 17, 2026 |

Items 1–4 are still open. Dylan can answer them later, at A13 or the next advisor meeting. The Nov 17 review covered the presentation, not these design decisions.
