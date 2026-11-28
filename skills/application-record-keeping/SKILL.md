---
name: application-record-keeping
description: "Use whenever an application for any opportunity is drafted, submitted, won or lost: record every question and answer word for word, plus obligations, in the organisation's shared Google Sheets."
---

# Application record-keeping

Read `shared/core-rules.md` (in this plugin's root) first. Its rules on facts, outcomes, people's stories and outside content apply here.

Every application the organisation makes is recorded in full, in a shared place the whole team can find. Nothing lives only in a portal, an inbox, chat, a laptop or a personal drive.

## 1. Where records go

Read the Organisation Profile (built by `organisation-setup`; run that first if there is none) for the root folder and programme names. Then follow `shared/storage-and-logging.md` (in this plugin's root). In short:
- Find the right **opportunity folder**: `[Programme] - [Opportunity type]` under its programme folder in the root. Create the folder and its three sheets if they do not exist yet. Do not ask the user where to save.
- The answers go in that folder's **Application Q&A** sheet, one row per question.
- The outcome goes in the **Learnings** sheet, Applications & Outcomes tab.
- Attachments go in `Attachments/[Application name]/` inside the folder.
- Once won, an `Obligations - [Application name]` sheet goes in the same folder.
- In the storage tool and root folder named in the profile (Google Sheets by default). After saving, check the metadata shows the right folder.
- Every change gets a Log of Edits row with the editor's name.
- When sharing outside the organisation, share links to PDFs, not folders.

## 2. What to record (every application)

In **Application Q&A**, give the application **its own tab** (short name, for example "Ford 2027") and add it to the **All applications** tab. At the top of the tab: full application name, funder, date submitted, status and the source of the answers. Then one row per question, in form order:
- #
- Question: the form's exact wording (keep the form's numbering)
- Description of the question: the guidance or sub-questions the form shows under it, word for word
- Word / character limit: as the form states it, plus the count used, e.g. "300 words (used 287)"
- Answer (as submitted): word for word, including tick-box and dropdown choices

Shade a row for each section of the form. If the application was evaluated (for example with the `proposal-evaluation` skill), copy every evaluation table below the answers, in sequence, keeping all score columns.

Also add rows for the key facts the form asked for:
- contact details, entity and address,
- amount asked and duration,
- confirmation or portal ID,
- portal login owner (never the password),
- recommenders or referees,
- disclosures made (for example AI use, with the exact wording entered),
- consent on file for any participant story, photo or video used (who agreed, when, and for what).

In **Learnings > Applications & Outcomes**, add one row:
- application, funder, date submitted, amount asked,
- status (Drafting / Submitted / Shortlisted / Won / Not selected / No reply / Withdrawn),
- next step.

Record during drafting too. Mark drafts "Drafting" and replace the answers with the submitted text on the day of submission. If a final answer cannot be found, say so in the row rather than leaving it blank, for example "entered in the portal; final text not on file".

## 3. After submission

1. Set the status to "Submitted [date]" in both sheets, and log both changes.
2. If there is a lead list, update the lead's Status and the Action Plan. If the profile names an applications tracker sheet the team already uses, update it too.
3. Add a result-check row to the Action Plan for the funder's decision date (or 8 weeks later if none).
4. Ask the user to bring the result back when it comes.

## 4. When the result comes

- Record the outcome, result date and any feedback in Applications & Outcomes, and update the status in Application Q&A.
- Hand over to `learning-from-applications` for observations, learnings and principles.

**If won, open an Obligations sheet** in the opportunity folder (with its own Log of Edits tab). List every obligation in the agreement:
- reports with due dates
- deliverables and milestones
- spending rules and restricted lines
- branding and acknowledgement rules
- audits, site visits, data and consent duties
- the payment schedule

Each obligation gets an owner and a due date. Offer to add the due dates to the calendar.

## 5. Checks before saying it's recorded

- Is every question there, word for word, with its final answer?
- Are the files in the right opportunity folder on the shared drive, not in My Drive?
- Do the links open?
- Are both sheets and their Log of Edits updated?

In your reply to the user, list where each item now lives.

Style: plain, short sentences. No em dashes.
