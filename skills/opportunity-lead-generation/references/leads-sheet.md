# The Leads sheet

Layout of the Leads sheet. In another storage tool (see `shared/storage-and-logging.md`), keep the same tabs and columns.

## The sheet

By default the master list is a **native Google Sheet** (not an Excel file on Drive). If the profile names another storage tool, build the equivalent there.
- Create it in its opportunity folder (`[Programme] - [Opportunity type]`), next to the Application Q&A and Learnings sheets, with the Google Drive or Sheets tools. Create all three sheets if the folder is new. If you build it locally first (for example with openpyxl, reading the xlsx skill for formatting), upload it converted to a Google Sheet and keep no Excel copy, unless the organisation's storage is Excel.
- Keep formulas live where totals or scores are computed.
- File name: `[Programme] - [Opportunity type] - Leads`. No dates: it is one living sheet.

Formatting:
- Bold, shaded header rows; freeze panes; filters on every table; wrapped text; sensible column widths.
- Fit shading (green 4+, amber 3 to 3.5, grey under 3).
- Dropdowns (data validation) for Status, Priority and Done?.
- Clickable hyperlinks.

Tabs, in this order:

1. **Read Me & Profile:** the brief; screening profile; pitch framings; exclusions; geographies searched; scoring legend and weights; where applications and learnings are recorded (links); date built; next refresh date; agent audit summary.
2. **Leads:** one row per lead. Columns:
   - #, ID, Opportunity / programme, Provider, Provider country, Geography (where it funds)
   - Type, Amount or value, Duration
   - Fit (1-5), Priority (A/B/C), Sub-scores (one column each)
   - Status (Open / Rolling / Upcoming / Invite-only / Closed), Deadline, Next window
   - Eligibility and hard gates, Gate result
   - Framing to use, Requirements and reporting demands, Effort (S/M/L)
   - Apply via (direct or which partner)
   - Contact route (name and role if public), Contact email or form, Application link, Source link
   - Signals and shifts, Warm path
   - Verified? (Yes/Partly/No + what), Last checked, Date added, Owner, Notes
3. **Apply via Partners:** the same columns, plus Apply through and Why not direct.
4. **Relationship First:** strong-fit providers with no open call or invitation only: who they fund, the best route in, the first step, and who could introduce us.
5. **Signals & Shifts:** date, signal, source, what it means for us, leads affected.
6. **Ruled Out:** Opportunity, Provider, Reason, Category (geography / eligibility / wrong shape / closed / red line), Revisit when, Link. Keep near-misses here so they are not searched again.
7. **Action Plan:** see "Action plan tab" below.
8. **Refresh Log:** date, who ran it, new leads added, status changes, leads removed, notes.
9. **Log of Edits** (always the last tab): every change by anyone, in the format set in `shared/storage-and-logging.md`.

Applications and their outcomes do not live in the Leads sheet: they go in the folder's **Application Q&A** and **Learnings** sheets. The Read Me links to both and lists the current principles from the Learnings sheet.

Add tabs that the goal calls for, for example:
- Evidence to Build: the evidence funders keep asking for, which leads it unlocks, and when to build it.
- Recommenders, for fellowships.
- Outreach Templates, for CSR or cold approaches.
- Budget Bands, when the size of the ask varies.
- Recent Grantees, when calibrating against winners helps.

## Action plan tab

Turn every A and B lead into dated actions on the Action Plan tab. Columns:
- Start by, Finish by, Deadline, Action, Opportunity (ID), Owner, Depends on, Status, Done?

Rules:
- Work backwards from each deadline. Start by = deadline minus the effort (S = 1 week, M = 2 to 3 weeks, L = 4 to 6 weeks), plus time for sign-offs and documents.
- Include the steps people forget:
  - eligibility questions to the funder,
  - partner sign-off,
  - opening the live form to record every question's real limit and answer type,
  - collecting documents,
  - internal review,
  - submission,
  - logging the application with `application-record-keeping`.
- After each submission, add a **result-check row** on the funder's stated decision date (or 8 weeks later if none). The action reads: "Bring the result back and log the learning."
- Sort by Start by. Flag clashes where two big applications overlap in the same week.
- Mirror key dates to the user's calendar only if they ask.
