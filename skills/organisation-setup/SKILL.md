---
name: organisation-setup
description: "Use first, before any other skill in this plugin, and whenever the organisation's profile is missing, out of date or someone says 'set up', 'update our profile' or 'we've changed': asks what the organisation is and does, then saves an Organisation Profile every other skill reads."
---

# Organisation setup

Read `shared/core-rules.md` (in this plugin's root) first: it applies here too.

Every other skill in this plugin works from one Organisation Profile. This skill builds it by asking, saves it in the organisation's own storage (a Google Sheet by default), and keeps it current. Nothing about any particular organisation is built into the plugin: it all comes from here.

## When to run

- The first time anyone in the organisation uses the plugin.
- When another skill looks for the profile and cannot find it. That skill stops, runs this one, then carries on.
- When someone says something has changed (a new programme, new registrations, new figures, a new person in a role), or a fact in the profile is more than 6 months old and about to be used in an application.

## 1. Start from what already exists

Before asking anything, gather what's already available, so the user only confirms instead of typing it all again:
- **An existing profile:** look for an "Organisation Profile" in the user's Drive (or their chosen storage). If one exists, read it, show a short summary, and ask only what is missing or stale. Never build a second profile for the same organisation.
- **Claude's memory**, if it's on: what it already knows about the organisation, its programmes, figures and people.
- **Other skills the organisation has:** a voice or style guide skill (use its rules as house rules), a "where things live" map of their files (use it to find documents), or any skill describing the organisation.
- **Connected tools:** search Drive, email or document tools for an annual report, a recent proposal, a pitch deck, audited accounts or the website. Read what you find and pre-fill.
- **Anything the user shares:** a website, a deck, a past application.

Tell the user in one line what you found and used.

## 2. The interview

Ask with AskUserQuestion, a few questions per call, in this order. Offer sensible options where you can, and always allow "Other". If the user shares a website, an annual report, a pitch deck or an existing proposal, read it first and pre-fill answers for them to confirm. That is faster than asking from scratch.

**Round 1: the organisation**
1. Name, website, country of registration, year registered or founded (exact date if known).
2. Legal form (for example charity, trust, society, Section 8 company, 501(c)(3), CIC, foundation, social enterprise) and the registrations and certificates that funders ask about. Examples by country:
   - India: 12A, 80G, CSR-1, FCRA (and whether it is valid).
   - US: 501(c)(3) status, EIN, equivalency determination for foreign grantees.
   - UK: charity number, company number.
   - Elsewhere: whatever local funders check.
3. In two or three sentences: what does the organisation do, for whom, and where?
4. Annual budget band and team size (approximate is fine).

**Round 2: the work**
5. Programmes: name, one-line description, where it runs, stage (idea, pilot, running, scaling), and its own reach figures.
6. Reach and impact figures, and the rules for using them. For example: which figure is cumulative and which is current, what counts as a participant, the date each figure is true up to, and who confirms them. Write each rule down exactly as the user states it.
7. Evidence available: evaluations, surveys, audited accounts, case studies, photos and videos, and where they live.
8. Current and past funders, and any funders or sectors the organisation will never take money from.

**Round 3: people and voice**
9. Who does what in applications. The roles to fill (names optional, roles required):
   - the leader who signs off and rewrites in their own voice,
   - finance (budgets, audited figures),
   - impact or MEL (numbers and evidence),
   - programme leads,
   - tech, design or media (videos, photos, decks), if any.
10. Partner or sister entities that can apply on the organisation's behalf (for example a fiscal sponsor or a registered entity in another country).
11. Voice and words. How should applications sound? Any words to always use or never use (for example how the organisation names its participants, places or communities)? Any phrasing that has caused problems before?
12. Branding for working drafts: fonts and colours, if they want drafts in house style. Default: plain and clean.

**Round 4: how the plugin should work**
13. **Where should records live?** Default: Google Sheets in a Google Drive folder. Ask: "We'll keep everything in Google Sheets in a Drive folder. Is that OK, or do you use something else?" Options: Google Sheets (default), Excel on OneDrive or SharePoint, Airtable, Notion, or local files. Record the choice in the profile and follow `shared/storage-and-logging.md` for how each works.
    - For Google Sheets: ask for the link to the shared folder where records should live, or offer to create one called "Opportunity Pipeline". A shared drive is better than anyone's personal My Drive, so the records survive people leaving. Note its folder ID, and its shared drive ID if it has one.
    - For another tool: check it's connected in this session. If not, say so and offer to connect it, or build the files locally in the same layout for now.
14. Default geographies for lead searches (where funders are based, and where the work happens).
15. Optional: an existing applications tracker sheet the team already uses, so the plugin updates it too.
16. Optional: a budget template or standard cost lines (for example staff costs, running costs, overhead rate), so drafts start from real numbers. If none, the plugin asks for figures each time and never invents them.

Don't ask everything if the user is in a hurry. The minimum to start is: name, what it does, legal form and country, one programme, the leader's role, and where records should live. Mark everything else "not yet asked" and ask it later, when a skill first needs it.

## 3. Preview, then save

First show a **preview**: the profile as a short table (one line per fact, with its source), and the folder layout that will be created. Ask the user to correct anything before anything is created. This is the small pilot before the real thing (`shared/core-rules.md`, rule 7).

Then create the **Organisation Profile** in the chosen storage, at the root, using the layout in `references/profile-template.md`, and:
- Add a Log of Edits tab (format in `shared/storage-and-logging.md`).
- Create the **Opportunity Pipeline Index** at the root if it does not exist.
- Check the saved file is in the right place (and shared drive, if any).
- Share the link.

Every fact gets a source (the user, a document, a website) and an "as of" date. Never fill a field with a guess. Write "unknown" or "not yet asked".

## 4. How other skills use the profile

- Every skill reads the profile before doing anything else. If it is missing, run this skill first.
- Facts in applications come from the profile or from documents it points to, never from memory alone.
- When a skill learns a new fact or rule from the user (a corrected figure, a new house rule), it updates the profile and logs the change, after telling the user.
- House rules in the profile (voice, words to avoid, figure rules) apply to every draft, every time.

## 5. Keep it current

Every 6 months, or when an application needs a fact older than that, ask the user to confirm it before using it. Update the "as of" date when confirmed.

Style: plain, short sentences. No em dashes.
