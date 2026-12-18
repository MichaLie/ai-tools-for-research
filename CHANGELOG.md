# Changelog

## v2026-02 — February 2026 edition

Initial import from `AI_Tools_Scientific_Research.xlsx` (sheet "AI Tools for
Research - version", updated to February 2026): 64 tools, 16 categories.

## v2026-05 — May 2026 edition

20 tools added (incl. new categories: Office Suite AI Integrations, Publisher &
Database AI Assistants, AI Manuscript Review & Disclosure additions, Code
Assistants growth, Ideation & Grant Funding). "Enago" renamed to "Enago AI
Disclosure". Category renames: Writing Assistants + Translation merged into
Writing & Translation; Grounded Knowledge → Grounded Knowledge & Specialized
Databases; AI Manuscript Review → AI Manuscript Review & Disclosure.

## Unreleased — verification sweep 2026-08-18

First full verification pass: all 84 tools checked against the live web
(10 parallel agents + reachability probes). 22 URL corrections, 17 provider
corrections, access model recorded for every tool. Status changes:
ChatGPT Atlas deprecated (discontinued 2026-08); 6 tools now `candidate`
(waitlist-gated: AlphaEvolve+ERA, Gemini Co-Scientist, Literature Insights,
Nature Research Assistant, Potato); 4 `needs-review` for Michaela's decision
(Falcon→Edison Literature rename, You.com enterprise pivot, Le Chat→Vibe
rename, 4o Image Generation superseded).

## Unreleased — task-palette restructure 2026-08-18

Reframed the catalog around task diversity: new `tier` field (46 core / 38
extended), max 6 active core tools per category (validator-enforced), category
blurbs phrased as tasks, and deep-dive links to the companion michalie.github.io
indexes (Autonomous Science Agents, Coding & Data Agents) so this catalog stays
the breadth layer. README and site now lead with the core palette; extended
tools collapse under "More tools for this task."

## Unreleased — discovery sweep 2026-08-18 (task-map expansion)

12 discovery agents mapped uncovered task areas. +66 tools, +12 categories:
Transcription & Qualitative Analysis, Systematic Review & Evidence Synthesis,
OCR & Document Digitization, Staying Current, Conference Prep, LaTeX &
Academic Language, Survey & Experiment Design, Research Communication &
Accessibility, Integrity Screening & Forensics, Lab Bench & Protocols,
Patents & Tech Transfer, Journal Selection & Publishing. SciScore and
RegCheck joined AI Manuscript Review & Disclosure (now 6/6 core). Notable
rejections: RobotReviewer (dead), Researcher app (closed 2024), LabTwin
(dead), Roundtable (dead), Turnitin/GPTZero AI detection (reliability),
Scholarcy (gate-3 fail). Catalog: 150 tools / 29 task categories.

## Unreleased — Grok gap-hunt integration 2026-08-18

External gap report (docs/task-coverage-gaps-2026-08-18.md) independently
re-verified by 6 agents; 26 tools integrated, +6 categories: Instrument Data
Interpretation, Data Management & FAIR, Bioimage Analysis, Behavioral Video
Analysis, De-identification & Data Sharing, Impact & Policy Tracking.
Search-strategy construction added as use cases under Systematic Review
(Polyglot, citationchaser core — 6/6); forced alignment under Transcription.
PowerGPT and RefereeBio enter as candidates (no privacy policy / early
access). BioSketch Builder rejected on the recommendable-gate. Catalog:
176 tools / 35 task categories.

## Unreleased — verification sweep 2026-09-11

Second full sweep (10 parallel agents): all 176 tools re-checked — 150 fetched
directly, 25 bot-blocked sites confirmed alive via search, 1 unreachable
(citationchaser Shiny app). 58 descriptions corrected, mostly by dropping
figures the product page no longer supports; 6 URL, 11 provider and 10 access
corrections. Product renames recorded in `name` (file slugs unchanged):
NotebookLM → Gemini Notebook (2 entries), Le Chat → Vibe, Falcon → Edison
Literature, ScienceDirect AI → LeapSpace, Claude for Chrome → Claude in Chrome,
4o Image Generation → ChatGPT Images, Scopus AI → Scopus with AI, Research Kick →
ChatAcademia, Code Interpreter → Data Analysis, Heureka → Heureka Bench, q.e.d.
→ QED Science. Status changes: Potato, Laser AI and InventGenie promoted
(candidate → active/extended, all five gates pass); Faraday active → candidate
(invite-only alpha); FormatMyPaper deprecated (satire site with no backend — it
held the core slot for journal reformatting, so that task is now unrepresented);
You.com deprecated (consumer answer engine gone, developer API only);
Transcription Pearl rejected (unmaintained since 2024-11, superseded by Archive
Studio); citationchaser and Prophy → needs-review. All four 2026-08-18
needs-review items resolved. 11 candidates re-vetted and kept, reason in notes.

## Unreleased — journal-reformatting follow-up 2026-09-11

Paper Pivot captured as a candidate (waitlist, in development) as the only
genuine journal-reformatting product found; CheckMyManuscript rejected as a
checker, not a reformatter. Writing & Translation blurb now states the honest
market position and points to coding agents (Claude Code, Codex) for
guideline-driven reformatting, so the task stays on the palette without a
placeholder entry.

## Unreleased — verification sweep 2026-10-15

Checked all 177 existing entries (174 distinct catalog URLs), with official
documentation and rendered-browser follow-up for blocked or JavaScript-only
pages. This is a public-source maintenance check, not a functional test or a
benchmark/security audit. The evidence ledger is `audits/2026-10-15.json`.

91 entries have substantive edits: 84 descriptions, 9 URLs, 5 names, 2 providers,
8 access classifications, 7 status changes, 1 tier promotion and 4 moves to extended. Another 7 entries receive
maintenance-note corrections or candidate decisions. Updated verification dates
for 172 entries; preserved older dates for 5 incomplete checks. No tools or
categories were added or deleted. Paper2Video becomes core; the four moves below
are approved for this local proposal. All other tiers are unchanged.

- Apply the approved core review: move Claude for Microsoft 365, Claude Research,
  Gemini Deep Research, and Jenni to extended. Core counts become one Office
  integration, two deep-research tools, and three writing/translation tools.
  Revise all ten reviewed descriptions and evidence notes around distinct tasks.
  Keep STORM for interactive perspective exploration, DeepL for document
  translation, Grammarly for ongoing language correction, and Paperpal for
  source-supported manuscript drafting and submission checks. Choose Microsoft
  Copilot and ChatGPT Deep Research as the Office and delegated-report exemplars.
  Record Gemini's strong institutional provision, Claude's Office pilot, and
  Grammarly's mixed adoption evidence; no measured adoption or quality ranking
  is claimed. Detailed rationale: `audits/core-tool-review-2026-10-15.md`.

- Restore citationchaser to active: its Shiny interface loads again. Searches
  were not submitted; the analysis/network panels still report ongoing updates.
- Flag Edison Literature and Kosmos for re-verification: the platform and the
  exact Try Kosmos route show a temporary service-outage notice. This is not a
  shutdown finding. Also flag Deepwriter (expired HTTPS certificate), FAIR-Checker
  (hosted service timed out; source code remains available), and Web of Science
  Research Assistant (live page could not be fetched despite indexed official
  evidence). Prophy remains needs-review for its existing inclusion decision.
- Correct access: Claude file creation/code execution and GrantBoost are
  freemium; Google Antigravity has free and paid tiers; AIVA has free/trial/paid
  tiers, with sample uploads restricted to trial/paid access; Presidio is free
  open-source software; SciScore's author route now advertises paid report
  credits. Paperclip by GXL has free and paid plans, overlooked in the initial
  proposal despite being present on its product page. Its terms permit training
  on submitted content, so the entry recommends public research material.
  PaperTok's payment status is unknown: its “credits” step means author attribution.
- Update current product scope and naming for Paperclip by GXL, BenchSci / EMET,
  Claude for Microsoft 365, Microsoft Copilot editing in Office, and AI Reference
  Checker (RefCheckAI). Grok's official pages identify SpaceXSI as its provider.
- Re-vet all 13 candidates. Admit Paper2Video for prerecorded conference talks:
  its installable open-source route meets the same specialist-software standard
  as Paper2Poster. Document the setup and recommended 48GB GPU rather than
  treating lack of a hosted service as disqualifying. This sole task representative
  becomes core, raising Conference Prep from two to three core tools without
  displacing another entry. No end-to-end video generation was run.
- Keep 12 candidates on the watchlist. Paper Pivot has an accessible
  privacy policy but is explicitly waitlist-only. Genemod's pages now fetch, but
  prices remain quote-based and its linked signup route returns 404. RefereeBio
  specifies governing law now, but its operator identity remains unresolved.
- Restore task-specific distinctions diluted in the initial prose cleanup:
  Consensus Meter, Rayyan's blinded screening, source-linked Notebook audio,
  BenchSci's reagent/resource evidence, and SciScore's concrete reporting checks.
- Remove stale model labels, unconfirmed prices/counts, and benchmark claims
  presented without their evaluation context. Correct Transcription Pearl's last
  commit to 29 April 2025; retain its existing retired status.
- Bring the three remaining descriptions over 40 words within the catalog limit.
- Correct generated header wording: the newest successful verification date no
  longer claims every entry was successfully verified on that date.
- Correct the task-coverage generator: only active entries count as available
  examples. List candidates and needs-review entries separately, exclude retired
  tools from coverage, and use current descriptions instead of historical
  discovery notes. Label the old gap list as historical rather than newly verified.

Catalog remains 177 records / 35 categories: 155 active, 6 needs-review,
12 candidates and 4 retired. The main catalog displays 161 records
(active plus needs-review).

## Unreleased — outside review 2026-11-05

Read-only review by a visiting Claude Code session, delivered as branch
`claude/fervent-cray-64d8ti` for Quill to merge or reject. No tool data or
category changed. Findings, numbers and task-gap leads:
`audits/outside-review-2026-11-05.md`.

- Fix the README task map: 22 of its 35 category links pointed at anchors GitHub
  never generates (a heading with "&" slugs to a double hyphen; an em dash is
  dropped). `build.py` now derives anchors with GitHub's own rule.
- Encode five AGENTS.md rules the validator did not check: description ≤ 40
  words, category blurbs start with "The task:", waitlist-gated tools cannot be
  `active`, retired tools carry an epitaph, candidates cannot hold core. Three
  editorial rules (marketing adjectives, core slot without evidence notes, more
  than three core tools in a deep-dive category) are warnings; `--strict` turns
  them into failures. The summary line reports status counts and the oldest
  verification date.
- Site: the four filters are mirrored in the URL hash
  (`#cat=…&acc=…&dom=…&q=…`), so a slide can link straight to one task's view; a
  new field filter isolates the life-sciences entries.

## Unreleased — verification sweep 2026-12-02

Checked 177 entries against the tools' own pages (six parallel checkers; the
Sciloom candidate was not part of this sweep). This is a public-source
maintenance check, not a functional test. 151 entries were verified, 22 partly,
and 4 could not be reached (FormatMyPaper, Instrumentl, Julius, SciSpace); those
four are left untouched for a look in a browser.

52 entries have substantive edits: 40 descriptions, 8 names, 4 URLs, 6
providers, 7 access classifications, 2 domains and 5 status changes. Another 12
entries receive maintenance notes only. Updated verification dates for 159
entries; 18 keep their older date. No tools or categories were added or
deleted, and no tier changed.

- Renamed (file slugs unchanged): Cursor → Grok Build (formerly Cursor). The
  rename took effect on 30 November 2026; provider is now SpaceXSI (formerly
  Anysphere) and the URL is grok.com/product/build. The entry stays separate
  from Grok; merging the two is Michaela's call. Also: ChatGPT Images
  (gpt-image-2.5) → ChatGPT Images (Images 2.6), with URL and description moved
  to the 4 November 2026 launch post; BIOS / BioAgents → BIOS; CAS SciFinder
  Prior Art → CAS SciFinder Prior Art Analysis; Claude Code Interpreter → Claude
  file creation and code execution, with the URL moved to the support article;
  Gemini Co-Scientist → Co-Scientist (Google Labs); Overleaf AI Assist →
  Overleaf AI; PatSnap → Patsnap.
- Provider changes: Digital Science announced the acquisition of Jenni AI on
  29 October 2026; Jenni continues as a standalone product, so its status stays
  active. Handwriting OCR is operated by Automatic Eye Ltd. Covidence, PQAI and
  Review-it now follow the wording on their own sites.
- Status changes: Web of Science Research Assistant, Deepwriter AI and
  FAIR-Checker return to active because their pages are reachable again
  (FAIR-Checker reports a cyber attack on 30 November 2026 and is back online).
  Potato moves from active to candidate: every tier is now by request. ChatSlide
  moves from active to needs-review: the vendor's own pages contradict each
  other on print-size poster export. Edison Literature stays needs-review until
  someone has seen the app in a browser. Kosmos stays needs-review with access
  now waitlist; the sweep recommends candidate, but Kosmos holds a core slot and
  the validator does not accept a candidate there, so the slot is Michaela's
  decision.
- Access changes: Google AI Studio, Heureka Bench and PQAI free → freemium;
  Reviewer3 and LeapSpace paid → freemium (LeapSpace's free plan is labelled as
  available for a limited time); Kosmos paid → waitlist; Potato freemium →
  waitlist.
- Domain changes: Heureka Bench general → life-sciences; K-Dense life-sciences →
  general.
- Notable description corrections: Synthetic Users (annual plans start at
  $12,500 and the vendor quotes $40-63 per typical interview; "$2-60 per
  interview" is gone); Scite (the deep-learning claim and the 317M+ article
  count removed; two reads of the new count disagreed, so no count is given);
  Listening (up to 3x speed, was 4x); R Discovery (300M+ papers, was 250M+);
  Claude for Microsoft 365 (Outlook is no longer beta); Yoodli (webcam,
  uploaded-video and eye-contact claims removed); Wondercraft (WAV export, voice
  cloning and word-by-word editing removed); CAS SciFinder Prior Art Analysis
  (the analysis starts from a patent record); Nano Banana Pro (marketing
  adjective and the Google Search claim removed); PQAI (free search is capped
  at 20 results per query). The October outage sentences left the public
  descriptions of Kosmos, Edison Literature, Deepwriter AI and Web of Science
  Research Assistant. JSTOR AI Research Tool and Litmaps were cut to two
  sentences.
- Flagged in notes for Michaela's review: Yoodli (the homepage now centres on
  enterprise sales role-plays), Synthetic Users (demo-only access at that
  price), BIOS (free access could not be confirmed; the app sits behind a bot
  check) and CAS SciFinder Prior Art Analysis (no official product page found).
- Shutdown notice: OpenAI's launch page states that Prism will shut down on
  January 1, 2027 and asks users to export their projects before then. Prism
  stays active and core until that date and is retired then.
- Five proposals were not applied because the current text is supported by the
  tool's page or the change is cosmetic: aTrain, Enago AI Disclosure and
  RegCheck descriptions, the QuillBot spelling, and the Microsoft Copilot
  editing-in-Office URL. BIOS keeps access free until the app has been checked
  by hand.
- Core slots: Publisher & Database AI Assistants goes from two to three active
  core tools with Web of Science Research Assistant back. No category exceeds
  six.

Catalog is 178 records / 35 categories: 156 active, 4 needs-review,
14 candidates and 4 retired.

## Unreleased — delta update 2026-12-18

A change-only check two weeks after the 2 December sweep: a scripted link check
of all 178 entries, then the tools' own pages for every core entry, every entry
with an older verification date, every candidate and needs-review entry and the
entries with a pending event (Prism, Grok Build, Jenni, Kosmos, Potato, Yoodli,
Synthetic Users, Sciloom); the remaining extended entries got the link check and
a search for shutdown, rename or acquisition news. 129 entries were
confirmed (87 in the full check, 42 in the lighter one), 46 partly, and 3 could
not be confirmed (FAIR-Checker, Instrumentl, QuillBot). 88 entries carry the
new verification date: those confirmed in the full check except one retired
entry, plus ChatSlide and Nano Banana 3, whose corrected texts were confirmed
in full. Entries that only got the lighter check keep their earlier date. No
tools or categories were added or
deleted. One tier changed: Prism, retired, moved to extended.

- Status changes: statcheck moves from active to needs-review because
  statcheck.io returns "404 page not found" (the authors' own Shiny instance and
  the R package are alive; no new address has been announced). FAIR-Checker
  moves from active to needs-review: its team announced the public service is
  offline from 17 December 2026 to 4 January 2027. ChatSlide returns from
  needs-review to active, with the print-size poster claim dropped and the URL
  moved to its research page, which says print-ready poster sizes are not yet
  offered.
- Renamed in place (file slug unchanged): Nano Banana Pro (Gemini) → Nano Banana
  3 (Gemini). Google's Nano Banana Pro page now redirects to Nano Banana 3,
  launched 8 December 2026; access paid → freemium because all adult Gemini
  users get it, with limits by plan.
- Other corrections: Genemod access paid → freemium (a Free plan is now listed);
  Prophy loses the personal-account clause (the registration page is gone);
  Cassyni's provider is now Cassyni Limited, without the founder list; protocols.io summarizes discussion threads, not reviewer feedback;
  Argos moves to its new portal address; FormatMyPaper's historical entry now
  records that the domain redirects to an unrelated site.
- Prism retired (deprecated, moved to extended): prism.openai.com already
  redirects to OpenAI's migration guide, which says "Prism is offline" and asks
  users to request their projects by 1 January 2027, the announced shutdown
  date. LaTeX & Academic Language keeps Overleaf AI and Writefull as core.
- Sciloom vetted for the first time: stays a candidate (no identifiable
  operator behind "Zebra Nine Studio Inc.").
- README and issues: the two README lines that invited tool suggestions now
  ask for corrections and missing research tasks, and say that requests from
  providers to add their own product are closed without a reply. A new issue
  form ("Correction or missing task") replaces the free-text issue.

Catalog is 178 records / 35 categories: 154 active, 5 needs-review,
14 candidates and 5 retired.
