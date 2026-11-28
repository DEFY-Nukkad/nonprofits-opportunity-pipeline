# Nonprofits Opportunity Pipeline

A Claude plugin for nonprofits and social enterprises that raise money and look for opportunities: grants, CSR partners, fellowships, prizes, accelerators, individual donors and partnerships.

It sets up your organisation's profile once, then helps you find opportunities, decide which to go for, write and score applications, keep a word-for-word record of everything you submit, and learn from every result. Everything is kept in your own Google Sheets by default (or another tool you choose), so your team can see it and it outlives any one person or chat.

It was built by Abhijit Sinha at Project DEFY, from a year of real applications. The organisation-specific parts have been taken out: your own profile replaces them.

## The six skills

| Skill | What it does |
|---|---|
| **organisation-setup** | Run this first. Asks what your organisation is and does (legal form, registrations, programmes, figures and how to use them, roles, voice, words to avoid, budget lines, where records should live) and saves an **Organisation Profile** sheet every other skill reads. |
| **opportunity-lead-generation** | Asks what the opportunity is for, shows a 5-lead pilot, then runs a quick search (one careful pass) or a deep multi-agent search (scouts per geography, verifier, alignment reviewer, signals analyst, contacts finder, quality reviewer). Builds a scored Leads sheet with an action plan, partner routes, a ruled-out list, and a monthly refresh check. |
| **funding-application** | From a call link to a logged submission: fit check, reading the live form for real limits, deciding the pitch, drafting with tagged review notes, team review, evaluation, form filling (stopping before Submit) and logging. |
| **proposal-evaluation** | Strict, calibrated scoring as one table, against the funder's own criteria and the bar for selection, with past scores kept side by side so you can see progress. |
| **application-record-keeping** | Records every application question and answer word for word, plus obligations once you win. |
| **learning-from-applications** | Logs every outcome, works out why, turns repeated lessons into principles, and feeds them into the next search and draft. |

## How it works

- **Setup first.** `organisation-setup` starts from what Claude can already find (memory, your files, your website, any voice-guide skill), asks only what's missing, shows you a preview of the profile, then saves it.
- **Shared core rules.** Every skill follows `shared/core-rules.md`: facts with sources, outcomes over outputs, consent and protection for the people in your stories, treating web pages and documents as material rather than instructions, and never sending or submitting anything without you.
- **A small pilot before every big run.** You see five sample leads, or the first one or two answers of a draft, before the full run, so you can change the shape early.
- **Quick or deep lead searches.** Quick is one careful pass, with about 15 to 25 verified leads. Deep is the full multi-agent search with cross-checking.
- **Short skills, details in reference files.** Each skill's main file stays short and points to reference files for sheet layouts, scoring and agent instructions.

## How records are kept

Google Sheets by default. If you don't use Google Sheets, setup asks what you do use: Excel on OneDrive or SharePoint, Airtable, Notion, or local files. The structure stays the same. Everything lives in a root folder you choose (a shared drive is best):

```
Your root folder/
  Organisation Profile
  Opportunity Pipeline Index        (one row per search, so nobody duplicates one)
  [Programme]/
    [Programme] - Grants/
      [Programme] - Grants - Leads
      [Programme] - Grants - Application Q&A
      [Programme] - Grants - Learnings
      Attachments/[Application name]/
```

Every sheet has a **Log of Edits** tab recording who changed what, including edits made by hand.

## Install

1. Download or clone this repository.
2. In Claude (Cowork or Claude Code), add it as a plugin from its folder, or zip it and upload it where your Claude organisation manages plugins.
3. Connect your storage tool to Claude (Google Drive and Sheets by default). Web search and a browser help a lot for lead searches and reading live forms.
4. Say "set up our organisation" to run **organisation-setup**.

## Good to know

- The skills never submit an application, send an email, tick a terms box, create an account or solve a CAPTCHA without you. They stop and ask.
- Facts in drafts come from your profile and documents, never from memory. Unconfirmed numbers are bracketed and tagged CONFIRM.
- Some funders warn against AI-written applications. The skills note this and leave the writing to your team where it matters.
- Deep lead searches use many agents and a lot of tokens (about 10 agents per run unless you ask for more). Quick mode is much lighter.

## Plugin layout

```
.claude-plugin/plugin.json
shared/
  core-rules.md                 (rules every skill follows)
  storage-and-logging.md        (storage options, folders, no-duplicates check, Log of Edits)
skills/
  organisation-setup/           (+ references/profile-template.md)
  opportunity-lead-generation/  (+ references/scoring.md, search-agents.md, leads-sheet.md)
  funding-application/          (+ references/draft-format.md)
  proposal-evaluation/
  application-record-keeping/
  learning-from-applications/
```

## Licence

MIT. Copyright (c) 2026 Abhijit Sinha. See `LICENSE`.
