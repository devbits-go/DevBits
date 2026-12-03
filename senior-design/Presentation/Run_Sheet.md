# Run Sheet — DevBits Senior Design presentation

Live talk: 10 minutes + 5 minutes Q&A. Recorded video: 5–10 minutes, same deck.
Timing below is the Assignment 12 speaker/timing table (total 600s, 300s each).

## Slide order, speaker, start time, hand-off

| Slide | Title | Speaker | Start | Hand-off line |
|---|---|---|---|---|
| 1 | Title | Riley | 0:00 | "Eli will introduce the team." |
| 2 | Team | Eli | 0:40 | "Riley will walk through what DevBits is." |
| 3 | Abstract | Riley | 1:10 | "Eli has the user stories and the design." |
| 4 | User stories and design | Eli | 2:10 | "Riley will cover the constraints that shaped this." |
| 5 | Constraints | Riley | 3:40 | "Here is where the work stands." |
| 6 | Progress | Riley | 4:40 | "Eli will cover what we expect to finish." |
| 7 | Expected accomplishments | Eli | 6:00 | "And here is how the work split." |
| 8 | Division of work | Eli | 7:10 | "Riley will run the Expo demo." |
| 9 | Try it Out (Expo demo) | Riley + Eli | 8:00 | "Happy to take questions." |
| End | | | 10:00 | |

## Speaking roles
- Riley: title, abstract, constraints, progress, demo driver.
- Eli: team, user stories/design, expected accomplishments, division of work,
  demo narration for the erasure part.
- Timekeeper: [pick one before recording — the non-speaker on each slide
  watches the clock].

## Anticipated questions

| Question | Owner | Short answer |
|---|---|---|
| Why a 14-day grace period on erasure? | Eli | REQ-04: bounded and cancellable, user can hit Cancel Deletion and the account returns to active. |
| Why anonymize instead of hard-delete? | Eli | REQ-05: content stays readable as "Deleted User", media removed within 30 days. |
| Tag filter: AND or OR matching? | Eli | Open question, assumed OR (match any selected tag), pending advisor/UX confirmation. Not fully decided yet. |
| What if media storage moves to S3? | Riley | Open question: local disk /uploads this release; revisit if the ECS move makes local disk unreliable. |
| Why is CI/CD only a Could (REQ-10)? | Riley | Deploy pipeline matters, but the Must set is the user-facing behavior; pipeline ships once the Must set is verified. |
| Is there a full WCAG AA audit? | Eli | No, out of scope this release; REQ-09 covers text alternatives on core screens only. |
| What happens if the Expo demo fails live? | Riley | Pre-recorded video first, then screenshots + D1/D2 backup slides. No live debugging. |
| Does structured logging slow the API? | Riley | NFR-06: middleware must add no more than 5 ms p95 latency per request, verified by micro-benchmark. |
| What about the old hard-delete handler? | Eli | Assumption: it gets replaced by the grace/anonymization flow; needs confirmation no other code path depends on immediate hard-delete. |

## Timed rehearsal log

| Date/time | Total | Per-section times | Notes |
|---|---|---|---|
| Nov 18, 2026, evening | 3:00 | Not recorded | Full-group run-through, recorded as the A13 video. Presenters: Riley Boughner, Eli Fouts. |
| | | | |

Fill one row per full-group timed rehearsal (at least one required).
