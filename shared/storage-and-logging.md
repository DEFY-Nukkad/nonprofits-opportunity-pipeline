# Storage, folders, no-duplicates and the Log of Edits

Every skill in this plugin follows this file when it creates, updates or saves a record.

## Where records live

**Default: Google Sheets** in a Google Drive root folder the organisation chooses (a shared drive is best, so records outlive any one person). Its link, folder ID and shared drive ID (if any) are in the **Organisation Profile**, built by `organisation-setup`. If there is no profile yet, run `organisation-setup` first.

**If the organisation doesn't use Google Sheets,** `organisation-setup` asks what it does use and records the choice in the profile. Supported options:

| Storage | Folders become | Sheets become | Log of Edits | Notes |
|---|---|---|---|---|
| Google Sheets (default) | Drive folders | Google Sheets, one tab per section below | Last tab | Revision history is used to find hand edits |
| Excel on OneDrive or SharePoint | OneDrive / SharePoint folders | .xlsx workbooks, same tabs | Last tab | Use version history if the connector allows it; otherwise ask people to log hand edits |
| Airtable | One base per programme | One table per tab below | A "Log of Edits" table | Use linked records for application to lead |
| Notion | Pages per programme and opportunity type | One database per tab below | A "Log of Edits" database | Use database properties for the columns |
| Local files | Folders on the user's computer | One .xlsx workbook per sheet (or CSV per tab if no spreadsheet tool) | Last tab | Remind the user to back the folder up and share it with the team |

Whatever the tool, keep the same structure, names, columns and Log of Edits described below, so the skills work the same way. If the chosen tool isn't connected in this session, say so, offer to connect it, and meanwhile build the files locally in the same layout for the user to upload.

Never keep records only in chat. Avoid anyone's personal space (personal My Drive, a personal laptop folder) unless the organisation chose it on purpose.

The rest of this file uses Google Sheets words ("sheet", "tab", "Drive"). Read them as the equivalent in the chosen tool.

## Folder structure

Create folders yourself. The user never chooses or makes one. Before creating a folder or file, search its parent for one with the same name and reuse it.

```
ROOT/
  Organisation Profile                (Google Sheet: built by organisation-setup)
  Opportunity Pipeline Index          (Google Sheet: one row per opportunity folder)
  [Programme A]/                      (programme folder, named as in the profile)
    [Programme A] - Grants/           (opportunity folder = programme + opportunity type)
      [Programme A] - Grants - Leads
      [Programme A] - Grants - Application Q&A
      [Programme A] - Grants - Learnings
      Attachments/[Application name]/        (budgets, videos, decks, letters, PDFs sent)
      Obligations - [Application name]       (Google Sheet, only once won)
    [Programme A] - CSR/   (same three sheets)
    [Programme A] - Individual donors/   (same three sheets)
  [Programme B]/
    [Programme B] - Grants/  ...
  Organisation-wide/                  (for unrestricted or whole-organisation asks)
  [Leader name] - Fellowships/        (personal opportunities sit in a top-level folder of their own)
  Team Opportunities/                 (team members' own opportunities: one subfolder per person and type, e.g. "Asha - Fellowships")
```

- **Programme folder:** the programme or person the opportunity serves, named as in the Organisation Profile. Create a new one when a new programme or person comes up, and add the programme to the profile. A team member's personal opportunities go under Team Opportunities, not at the root.
- **Opportunity folder:** `[Programme] - [Opportunity type]`, for example "Literacy Clubs - Prizes" or "Organisation-wide - Government schemes".
- **Every opportunity folder holds exactly three sheets**, named `[Programme] - [Type] - Leads`, `- Application Q&A` and `- Learnings`. Create all three the first time the folder is used, even if two start empty.

Naming rules: full names, not abbreviations; no "final" in file names; dates as YYYY-MM-DD.

After every save, check the file's location (in Drive: its metadata). Its parent must be the right folder, and its shared drive ID must match the profile if the root is on a shared drive. If it landed elsewhere, move it and say so.

## The three sheets

**Leads**: the lead list built by `opportunity-lead-generation` (layout in that skill's `references/leads-sheet.md`).

**Application Q&A**: every application, word for word (filled by `application-record-keeping`). One tab per application, so each can be read on its own.
- First tab **All applications**: `Tab | Application | Funder / programme | Date submitted | Status / outcome | Source of the answers | Evaluations included`.
- Then **one tab per application**, named short (for example "Ford 2027", 31 characters at most). Each tab has:
  - at the top: the application's full name, funder, date submitted, status and source of the answers;
  - a table: `# | Question | Description of the question | Word / character limit | Answer (as submitted)`, in form order, with shaded rows for the form's sections;
  - the limit written as the form states it, with the count used, for example "300 words (used 287)" or "2,500 characters (used 2,255)";
  - tick boxes, dropdowns and radio choices as rows too, with the choice as the answer;
  - below the answers, if any evaluations were done: every evaluation table for that application, in sequence (baseline and each progressive version, scores kept side by side, as in the `proposal-evaluation` skill).
- Last tab: **Log of Edits**.

**Learnings**: filled by `learning-from-applications`. Tabs, in this order:
1. **Applications & Outcomes**: `# | Application | Funder / programme | Date submitted | Amount asked | Status / outcome | Result date | Feedback received | Observations and possible reasons (positive or negative) | Next step`
2. **Learnings**: `Date | Application | Outcome | What we learned | Apply next time | Added by`. A complete list from every application in this folder.
3. **Principles**: `# | Principle | What it means | Source application(s) | Date added | Added by`
4. **Log of Edits**

Principles that hold across programmes are copied into the Principles tab of every Learnings sheet, citing the source application, so each folder stands on its own.

## Opportunity Pipeline Index (the no-duplicates check)

A Google Sheet at the root, one row per opportunity folder:
- Programme, Opportunity type, Goal (one line), Applicant entity, Geographies
- Folder link, Leads link, Application Q&A link, Learnings link
- Created by, Created on, Last refreshed, Next refresh check, Status (active / paused / closed)
- It has a Log of Edits tab.

Before any new search:
1. Read the Index, and list the programme folder in case a folder was never indexed.
2. Compare the new brief with each existing row. It counts as **the same search** when the programme and opportunity type match, or the goal clearly overlaps (for example "grants for our reading clubs" and "funding for community libraries"). A different programme or applicant makes it a different search.
3. If there is a match, tell the user who made it and when, then **add to that same Leads sheet** as a Refresh-mode delta. Widen its Read Me if the new brief is broader. Never create a second sheet.
4. Only if nothing matches, create the opportunity folder and its three sheets, and add an Index row.

Inside a sheet, never duplicate a lead. The key is provider + programme name, normalised: lower case, no punctuation, no year. If a lead turns up again, update its row and write "seen again [date]" in Notes.

## Log of Edits tab (every sheet)

Every sheet this plugin creates or touches has a **Log of Edits** tab as its last tab. Columns:

`Timestamp (YYYY-MM-DD HH:MM, with time zone) | Edited by (full name) | Tool (Claude via [skill] / manual) | Tab | What changed (rows or IDs) | Summary | Reason`

Rules:
- **Every change you make in any skill in this plugin gets a row**, written in the same session as the change:
  - new leads, score changes and status updates,
  - action plan changes,
  - applications, results, learnings and principles,
  - refreshes.
- **Edited by** is the person running the session. Use their name from the connected account. If unsure, ask once.
- Several changes in one run can share a row if the Summary lists them, for example "Added 12 leads (IDs 41-52); moved 3 to Ruled Out".
- **Changes people made by hand:**
  - At the start of every run, check the sheet's revision or version history if the tool offers it (Drive revisions in Google Sheets), which shows who changed it and when. If the tool has no history, skip this and rely on people logging their own edits.
  - Compare it with the latest Log of Edits timestamp.
  - For each later revision by someone other than Claude, add a row with Tool = manual, Edited by = that person, and Summary = "Manual edit found in version history", plus the tabs and rows changed if you can tell.
- The first log row in every sheet ends with: "Anyone editing by hand: add a row here."
- Never delete or rewrite old log rows. They are the audit trail.
