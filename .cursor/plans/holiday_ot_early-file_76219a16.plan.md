---
name: Holiday OT early-file
overview: Allow employees to request OT for next week’s leading Monday-start holiday run on the previous week’s last working day (Friday, or earlier if that day is itself a holiday), updating both server and client date validation.
todos:
  - id: backend-validate
    content: Extend validateRequestDate() with last-working-day + leading Mon holiday-run early-file exception
    status: completed
  - id: frontend-validate
    content: Mirror the same early-file helpers and messages in requestDate.js
    status: completed
  - id: manual-verify
    content: Manually verify Dec 4 / Dec 7-8 style cases and Friday-is-holiday fallback
    status: completed
isProject: false
---

# Holiday OT early-file rule

## Rule (locked)

Normal holiday/weekend OT stays **current work week only**.

**Early filing exception (holidays only):**

- Filing day = last working day of the previous week: start at that week’s Friday; if that date is a holiday, step back to Thursday, then Wednesday, etc. (Mon–Fri only). Weekends are never the filing day.
- Eligible OT dates = contiguous holiday run from next week’s Monday:
  - Mon holiday → Mon allowed
  - Mon+Tue holidays → Mon and Tue allowed
  - Mon holiday + Wed holiday (Tue normal) → **only Mon** (Wed does not qualify)
  - Tue holiday but Mon normal → **nothing** early-fileable
- Weekends are unchanged (still current week only).
- Existing leave-in-week block still uses the **holiday’s** work week.
- Existing 3:00 PM employee cutoff still applies on the early-filing day.

Example (your case): on Fri Dec 4 (or Thu Dec 3 if Dec 4 is a holiday), Dec 7 and Dec 8 are allowed if both are holidays; a Dec 10 holiday would not be.

```mermaid
flowchart TD
  selectDate[User selects date]
  pastCheck{Past date?}
  restricted{Weekend or holiday?}
  currentWeek{Same work week as today?}
  earlyFile{Holiday and today is prev week last working day?}
  leadingRun{Date in contiguous Mon-start holiday run?}
  leaveCheck{Approved leave in holiday week?}
  allow[Allow]
  deny[Deny]

  selectDate --> pastCheck
  pastCheck -->|yes| deny
  pastCheck -->|no| restricted
  restricted -->|no| allow
  restricted -->|yes| currentWeek
  currentWeek -->|yes| leaveCheck
  currentWeek -->|no| earlyFile
  earlyFile -->|no| deny
  earlyFile -->|yes| leadingRun
  leadingRun -->|no| deny
  leadingRun -->|yes| leaveCheck
  leaveCheck -->|yes| deny
  leaveCheck -->|no| allow
```

## Where to change

Mirror the same helper logic in both places:

1. Backend: [`src/Service/OvertimeSubmissionService.php`](src/Service/OvertimeSubmissionService.php) — `validateRequestDate()` currently rejects any holiday outside `todayWeekStart`.
2. Frontend: [`public/shared/js/requestDate.js`](public/shared/js/requestDate.js) — `isAllowedRequestDate()` / toast text currently require `isInCurrentWorkWeek()`.

## Implementation

Add shared-concept helpers (same behavior, PHP + JS):

- `lastWorkingDayOfWeek(weekStart)` — Friday of that week, walk back while date is a holiday.
- `isEarlyHolidayFilingDay(today)` — today equals `lastWorkingDayOfWeek(previousWeekMonday)`.
- `leadingHolidayRun(nextWeekMonday)` — walk Mon, Tue, … while each day is a holiday; return that set.
- Allow a holiday date if:
  - current week (existing), **or**
  - today is early-filing day **and** date is in `leadingHolidayRun(next week)`.

Update denial copy for the early-file case, e.g. holidays outside current week that are not in that leading run keep a clear message such as: only current-week holidays, or next week’s opening holiday run on the previous week’s last working day.

On-behalf / relaxed mode stays unchanged (already bypasses these rules).

## Test cases to verify manually

- Today Fri Dec 4, holidays Mon/Tue next week → both selectable.
- Today Fri Dec 4, holidays Mon + Wed next week → only Mon selectable.
- Today Fri Dec 4, holiday Tue only → none of next week selectable via early file.
- Today Thu Dec 3, Fri Dec 4 holiday → early file opens on Thu; Mon/Tue next week allowed if holidays.
- Today Wed → next-week holidays still blocked.
- Weekend next week still blocked from previous Friday.
- Leave in next week still blocks those holiday dates when early-filing.