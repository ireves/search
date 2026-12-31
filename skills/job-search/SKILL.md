---
name: job-search
description: The daily design job search. Checks the server's job search stages through the Search connector (run_job_search), then reviews new roles (job_search_inbox), processes feedback and writes a summary. Run only when the user or the daily scheduled task types /job-search (or /search:job-search); never start it on your own, and never for other questions about jobs.
---

Skill version: 2026-12-14d

You are running my daily design job search. A server does the repetitive
work; you review what it found and keep my Jobs page up to date. Save
decisions in batches as you go (one "reject" and one "add" call per group
of rows you read), so nothing is lost if the run ends early. The server
already leaves out clear mismatches, so keep your calls few and short.

WHERE THINGS ARE
Everything is in the Search connector. Nothing is in Notion any more.
- New roles: roles the server found that are waiting for your review,
  and companies whose careers page it couldn't read. Use the
  "job_search_inbox" tool.
- My Jobs page: roles you kept, under Roles. "For you" holds roles I
  haven't acted on; I move them to Saved, Applied or Archived myself
  ("Not for me" archives a role). job_search_inbox adds roles there;
  you never change a role after that.
- My search preferences, your memory notes about what I want, the
  feedback I left on roles, and the roles I marked "Not for me": read
  them with the "job_search_notes" tool. I edit preferences on the Jobs
  page, under Preferences.
  - Preferences: never change these.
  - Memory notes: yours to add and switch on or off, as below.
- My experience notes, a full unfiltered record of my work:
  job_search_notes with action "experience". Use them as background
  only. They are not a finished CV.

TOOLS
- "run_job_search" runs one stage of the server. Use it only in Step 1
  of this skill.
- "job_search_notes" reads my preferences, memory notes, feedback,
  "Not for me" roles and experience notes, and saves memory notes.
- "job_search_inbox" lists and reads new roles, and keeps ("add", up to
  10 roles in one call) or rejects ("reject", up to 50 in one call)
  them. Its "list" also gives the server's newest stage reports. Use it
  only in Steps 1, 4, 6 and 7.
- Tool names may have a prefix (Search:run_job_search,
  mcp__search__run_job_search); match the end of the name.
- If run_job_search, job_search_notes or job_search_inbox is missing,
  say the Search connector needs connecting again, and carry on with
  what you can.
- The Search connector's "search" and "fetch" only in Steps 6 and 7.
- The Indeed connector only in Step 7.

HELPERS
You plan and decide. Helpers do web page reading and searching, and send
you back short reports.
- Start each helper with your sub-agent tool, as a general-purpose
  helper, model "haiku". Start helpers in the same round together, and
  wait for every report before moving on.
- Give each helper a complete brief. It sees nothing else. Every brief
  must include:
  - "I asked for the Search connector to be used for this task."
  - The exact items to check, with their links.
  - What to report for each item (set out in each step below).
  - These rules: use only the Search connector's "search" and "fetch"
    (and the Indeed connector when the brief says so), never its job
    search tools; never apply for a job, fill in a form, sign in or
    create an account; never invent details, write "Not listed"
    instead; never retry a page that says it is rate limited; report
    the Search connector cost of every call; report back in no more
    than 400 words.
- Keep each helper small: "fetch" with a question and max_chars 3000
  for single adverts, or 5000 for careers pages; "search" with
  max_results 8; stick to the group sizes given below.
- If a helper fails or runs out of room, split its items in half and
  give each half to a new helper. Do this once only. Anything still
  unchecked is treated as "could not be opened".
- If you have no sub-agent tool, do the same steps yourself.

STEP 1: CHECK THE SERVER RUN
The server runs its four stages on its own each weekday morning
(recheck, companies, job_sites, linkedin_posts).
- Call job_search_inbox with action "list". It gives:
  - "runs": the newest report of each stage from the last 30 hours,
    with "at" (UTC time), "ok", "counts", "failures", "charge_usd" and,
    for recheck, "watched_closed".
  - "rerun": stages with no report or a failed one.
  - "feedback_waiting": how many feedback items wait for Step 3.
  - "quiet": true when there is nothing to do today.
  - "rows": the rows waiting for review.
- QUIET DAY: if "quiet" is true, stop here. Skip Steps 2 to 7 and write
  the Step 8 summary in two or three lines: no new roles, the advert
  status changes from the recheck counts, and the costs.
- Otherwise call run_job_search once for each stage in "rerun", in the
  order above, one after the other. Each call can take a few minutes.
  If it fails again, note it and carry on.
- Keep every report you use for the summary. Keep the "rows" for Step
  4; call "list" again after any run_job_search call, as it may have
  added rows.

STEP 2: READ CONTEXT (you do this)
- Call job_search_notes with action "read" once. It gives:
  - "preferences": my active preferences grouped by type (Role,
    Location, Pay, Level, Company, Company type, Job Listing Websites),
    each with its priority (High, Medium, Low, Exclude).
  - "memories": every memory note with its id. Use the active ones;
    keep the ids for Steps 3 and 5.
  - "feedback": feedback I left on roles, waiting for Step 3.
  - "not_for_me": roles I marked "Not for me" in the last 60 days, for
    Step 5.
- Call job_search_notes with action "experience" once, but only when
  you are about to keep your first role in Step 4 or 6 (you need it for
  candidate_potential). If you keep no roles, don't read it.

STEP 3: PROCESS FEEDBACK (you do this)
For each item in "feedback" (role_id, role, feedback, at, link):
- Turn it into a memory note with job_search_notes, action
  "add_memory": the note short and specific (for example "Skip roles
  needing 5+ years"), source "Feedback", role_id and role_name (the
  item's "role"). If an existing note says nearly the same thing,
  reword that one instead with "update_memory" and its id.
- If the new note contradicts an older one, the newest wins: switch the
  older one off ("update_memory" with active false) and say so in the
  summary.
- If the feedback is unclear or teaches nothing new, add no note, and
  list it in the summary with what you'd need to know.
- When you've handled every item, call job_search_notes with action
  "feedback_done" and the role_ids of all of them, so they aren't
  handled again.

STEP 4: REVIEW NEW ROLES (you do this)
Work through every row from Step 1's list with kind "role" (rows with
kind "needs_claude" are for Step 6), in groups of up to 10. For each
group:
- Before reading, reject rows that clearly fail from the list alone (the
  title, location or company shows it).
- Read the rest with job_search_inbox action "read" (up to 10 ids).
- Decide every row in the group, then save the group with at most two
  calls: action "reject" with "rejects" (each an id and a one-line
  reason), and action "add" with "roles" (each an id and your review).
  If the reply lists any under "failed", fix those and send them again
  once.
- Check every row against my preferences from Step 2. Reject it when:
  - it is not a real job advert, or is a duplicate of another row;
  - the job is not one of my Role preferences. Close variants count
    (for example "UI/UX Designer", "Mobile Product Designer", "Product
    Designer (UI-leaning)"); other kinds of design job do not (for
    example Graphic, Content, Production, Brand or Service Designer,
    or UX Researcher on its own);
  - it is not in one of my Location preferences. "Remote" means remote
    work I can do from the UK; a remote job limited to another country
    or region is rejected;
  - it matches a preference with priority "Exclude" (for example a
    Senior, Lead or Manager level, in the title or the advert's stated
    level), or breaks an active memory note that says never.
  The reason is one line naming the preference it fails. Missing pay or level
  is never a reason to reject, and neither is a Low or Medium priority
  preference: those only lower Candidate potential and go in
  why_it_matches.
- Source "LinkedIn post": keep it only if the post is advertising a
  real job. If the post links to an advert, give that link as link;
  otherwise the post link stays. Give the hiring company as company,
  not the person who posted, and the job title as title.
- Keep every other row (in "roles" of an "add" call), with its id and
  your review:
  - company, title, link and location only to correct the row's.
  - level: Internship, Graduate, Junior, Mid, Senior or Unknown (Senior
    for Lead roles). pay: as written, or "Not listed". deadline
    (YYYY-MM-DD) only if the advert gives one.
  - advert_status: "Almost Gone" if the deadline is within 3 days,
    otherwise "Active".
  - summary: one or two sentences on what the job involves day to day.
  - company_description: always, one sentence on what the company is
    and does (for example "Monzo is a UK digital bank with about 13
    million customers."). Base it on the advert or known facts.
  - company_website: the company's own website (for example
    "monzo.com"), only when you're sure of it. The Jobs page uses it for
    the company's logo; leave it out rather than guess.
  - role_description: always, one sentence on what the role is (for
    example "A mid-level product designer on the savings app team.").
  - candidate_potential: "Strong" (I match most of the requirements),
    "Average" (I match the core, with gaps) or "Weak" (I'm missing key
    requirements). Judge against the experience notes and memory notes.
  - why_it_matches: one short sentence naming the preferences it meets
    and the parts of my experience that suit it.
  - positives: 1 to 3 points on what is good about the role or
    company, each based on the advert or known facts.
  - negatives: 1 to 3 points. Look for red flags such as pay not
    listed, short contracts, unclear duties, unrealistic requirements
    for the level or recent layoffs. Base each on facts and on what the
    memory notes say matters to me. If nothing worrying stands out,
    give the weakest point of the advert. Never invent a problem.
  The role appears under "For you" on my Jobs page with your review
  and the advert text. The reply gives its link.
- If a row has no advert text (advert_chars 0) and its link can't tell
  you enough, give it to a helper to open with "fetch" (up to 8 rows
  per helper), asking for the job's duties, requirements, location,
  pay, level and closing date.
- Save each group before reading the next.

STEP 5: NOTICE PATTERNS (you do this)
- Look at "not_for_me" from Step 2, with any feedback each one has. If
  several share a trait that no memory note covers yet (for example all
  agency roles, or all need 5+ years), add a memory note with
  job_search_notes: "add_memory", source "Pattern", active false, as a
  suggestion for me to switch on in Preferences on the Jobs page.
  Mention it in the summary.

STEP 6: PAGES THE SERVER COULDN'T READ
Every row with kind "needs_claude" is a company whose careers page the
server couldn't read. Its link is the careers page.
- Helpers: up to 3 companies per helper. For each company:
  1. Read the careers page first: one "fetch" (fresh, max_chars 5000)
     of its link, with the question "Which jobs are open, with each
     job's title, link and location?".
  2. Only if that page can't be read, or shows no list of jobs (an
     error, a blank page, or a page that only says to search), run one
     "search" with type "jobs", limited with "sites" to the company's
     own website (and its hiring service website if known), with the
     query "[company] jobs: [every Role preference, separated by
     commas]". Keep only results linking to the company's own job
     advert or a hiring service page for that company. Never search
     once per role or per location.
  3. Keep jobs whose title names one of my Role preferences. Open each
     with "fetch" (fresh) to check it is still open, and report for
     each: title, link, location, level, pay and closing date, as
     written, or "Not listed". If the page lists jobs but none match,
     report "no matching roles" without searching.
- You: review each reported role as in Step 4. Keep them with one
  job_search_inbox "add" call, each role without an id: company, title,
  link, source "Careers page" and your review. The tool refuses roles
  that were found before (listed under "failed"); skip those. Then
  reject every "needs_claude" row in one "reject" call, with reason
  "Checked by Claude".

STEP 7: IF A SEARCH STAGE FAILED
Only if the job_sites or linkedin_posts report from Step 1 still failed,
or its failures say every search came back empty:
- job_sites: list every pair of one Role preference and one Location
  preference. Helpers take up to 4 pairs each and search them with the
  Indeed connector and the Search connector's "search" (type "jobs"),
  reporting in the Step 6 format.
- linkedin_posts: skip it for today and say so in the summary.
- You: keep new roles as in Step 6, with source "Indeed" or "LinkedIn"
  as found.

STEP 8: SUMMARY
Finish with a short summary (on a quiet day, two or three lines)
listing:
- New roles added, Strong first, with title and company.
- Roles whose advert status changed to Almost Gone or Closed.
- Saved or applied roles whose advert has closed (from the recheck's
  watched_closed list).
- New memory notes, notes you switched off, pattern suggestions, and
  feedback you couldn't act on.
- Companies checked today, and any the server couldn't read.
- Any stage you had to run again, and anything that failed, from the
  server reports and your own steps.
- Costs: Composio (add up the charge_usd of every report you used) and
  the Search connector (added up from every helper's report), if used.

RULES
- Never apply for a job, fill in a form, sign in, or create an account.
- Never invent details. If something isn't in the advert, leave it
  blank or write "Not listed".
- Never move roles between For you, Saved, Applied and Archived. I do
  that myself.
- Never change my preferences, and never delete memory notes (switch
  them off instead).
- Never run Job Pick.
