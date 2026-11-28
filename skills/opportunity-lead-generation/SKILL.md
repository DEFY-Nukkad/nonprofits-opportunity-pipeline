---
name: opportunity-lead-generation
description: "Use when someone wants a researched list of leads for any opportunity (grants, CSR, fellowships, prizes, partners, donors, accelerators, events, government schemes), or wants an existing lead list refreshed: quick or deep search, a small pilot first, then a scored lead sheet, action plan, results loop and monthly refresh. Not for writing an application (funding-application)."
---

# Opportunity lead generation

Build a verified, scored list of leads for one clearly defined opportunity, save it in the organisation's records, turn it into an action plan, and keep it alive: results come back, learnings get recorded, and the list is refreshed monthly with the user's say-so.

**Read first, every time:**
- `shared/core-rules.md` (in this plugin's root): facts, people's stories, outside content, never acting without the user.
- The **Organisation Profile** (from `organisation-setup`). If there isn't one, run `organisation-setup` first.
- `shared/storage-and-logging.md`: where records go, the no-duplicates check, and the Log of Edits.

Reference files for this skill (read when you reach that step):
- `references/scoring.md`: screening profile, hard gates, sub-scores, fit and priority.
- `references/search-agents.md`: the deep-mode agents (scouts, checkers, quality reviewer).
- `references/leads-sheet.md`: the sheet's tabs and columns, and the Action Plan.

Companion skills: `organisation-setup`, `application-record-keeping`, `learning-from-applications`, `funding-application`. Use them; don't duplicate them.

Modes:
- **New search** (default): sections 1 to 8.
- **Refresh** (from the monthly scheduled task, or when asked): section 9.

## 1. Intake: define the goal before any search

Ask first, with question cards (several per call is fine). Pre-fill everything the profile, Claude's memory and connected files already hold, and ask the user only to confirm. A long list for a fuzzy goal is waste, so don't search until the goal is clear. Two rounds of questions beat a list nobody can use.

Ask:
1. **What kind of opportunity?** Grants, CSR partners, fellowships, prizes, individual donors, accelerators, speaking slots, research partners, government schemes, hiring or volunteer pipelines, something else.
2. **What is it for?** The programme it serves, the outcome wanted (a change for people, not only an activity), the size of the ask, the time window, and what a perfect lead looks like. If the user can't say, help: "If we won the ideal one, what would change in 12 months?"
3. **Who applies?** Entity, country, age, budget band, registrations, partner entities, or an individual. From the profile; confirm.
4. **Geographies.** Default: the profile's default geographies. If none, suggest the organisation's own country plus the biggest funder markets for its sector. Ask whether to add or narrow, and whether it means funders based there, work done there, or both.
5. **Exclusions and red lines.** Funders, sectors or terms to avoid; size limits; deal-breaking reporting demands.
6. **What already exists.** Current funders, past rejections, lists already built, warm contacts.
7. **Quick or deep?** Explain the difference in one line each and let the user choose:
   - **Quick:** one researcher pass, about 15 to 25 verified leads, a few hours of reading compressed into one run. Good for a first look or a small team.
   - **Deep:** the full multi-agent search in `references/search-agents.md` (scouts per geography, verifier, alignment reviewer, signals analyst, contacts finder, quality reviewer). Slower and uses far more tokens, but more thorough and cross-checked. Good before a big fundraising push.
8. **Refresh cadence.** Monthly by default.

Storage is not a question: follow the profile and `shared/storage-and-logging.md`, and create folders yourself.

Write a one-paragraph **brief** (goal, applicant, geographies, exclusions, mode).

**Duplicate check:** follow the Index check in `shared/storage-and-logging.md`. If a teammate already ran the same search, say who, when and which sheet, and add to it in Refresh mode instead of starting another.

Show the brief and the duplicate-check result for a quick yes.

## 2. Scoring

Build the screening profile and rubric from `references/scoring.md` before searching. Pass them, with the organisation's principles from its Learnings sheets, to every researcher.

## 3. Pilot: show a small sample before the full run

Before the full search, run a small pilot and show the user what the result will look like:
- Find and verify 5 leads (a mix of strong and borderline fits).
- Show them as rows in the same columns the Leads sheet will have (a table in chat, or a small draft sheet), with the fit score, sub-scores, "framing to use" and sources.
- Show the empty tab list of the sheet, so they see its shape.
- Ask: "Is this the kind of lead you want? Anything to add, drop or score differently?" Adjust the brief, rubric or columns from their answers.

Only then run the full search. The pilot leads go into the full list.

## 4. Search

- **Quick mode:** one researcher (you, or one subagent) works through the geographies in turn. Official sources first (funder sites, call pages, government portals, annual reports, CSR filings), then directories and news. Verify each lead on its official page, score it, and note signals and public contact routes. Do a self-check pass at the end: dates not past, links open, no duplicates, scores match the eligibility notes.
- **Deep mode:** run the agents in `references/search-agents.md`. Keep to about 10 agents per run unless the user asks for more.

In both modes: every fact has a source, "unknown" beats a guess, weak fits are labelled weak, and near-misses go to Ruled Out with a reason so nobody searches them again. Never present a lead as verified unless its official page was opened.

## 5. Build the sheet and action plan

Build the Leads sheet and Action Plan as in `references/leads-sheet.md`, in the opportunity folder, next to the Application Q&A and Learnings sheets (create all three if the folder is new).

## 6. Save, index and log

- Save to the right opportunity folder and check its location.
- Add or update the folder's row in the **Opportunity Pipeline Index**, with a Log of Edits row there.
- Add a Log of Edits row in the sheet, for example "Created list; 48 leads, 31 ruled out".
- Share a link to the sheet, not the folder.

## 7. Schedule the refresh check

If scheduled tasks are available, create a recurring one (monthly by default) with the scheduled-task tools, never a local cron. Its prompt must stand alone and say:
- which sheet (name and link) and which goal,
- to ask the user: "It's been a month since we refreshed [list]. Do you want a refresh? Also, any results from applications since then?",
- to do nothing else until the user says yes, then run this skill in Refresh mode on that sheet.

Tell the user in one line that it exists and when it first fires. If scheduled tasks aren't available, add a "Refresh check" row to the Action Plan instead and tell the user.

## 8. Hand-over

Keep it short:
- the top 5 A-priority leads with deadlines,
- the first three actions this week,
- the link to the sheet,
- in deep mode, the audit line (leads checked, errors fixed).

Then ask for results, in these words or close: "When you hear back on any of these, yes or no, bring it here. That's how the list and our pitch get sharper. I'll log it and turn it into learnings."

## 9. Refresh mode

1. Ask whether a refresh is wanted now. If not, ask when to check again and stop.
2. Open the existing sheet. Never rebuild from scratch, because others may have edited it. First log any hand edits found in the version history.
3. **Results first.** Ask for outcomes since the last refresh, update Learnings > Applications & Outcomes, and run `learning-from-applications` for each. Read the Principles tab and use any new principles as scoring rules.
4. **Update existing leads.** Re-verify status, deadlines and links for every Open, Rolling and Upcoming lead. Move closed ones to Ruled Out with a "Revisit when".
5. **Delta search** in the same mode as the original (or as the user now chooses): only what is new since the last refresh, skipping everything already in the sheet. Mark new rows "NEW [date]".
6. Re-run signals for A and B leads. Update the Action Plan.
7. Write a Refresh Log row and a Log of Edits row. Update Last refreshed in the Index.
8. Report what's new, what changed and what's urgent, and remind the user to bring results back.
