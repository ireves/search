---
name: job-pick
description: Researches one job the user has picked (hiring process, candidate and employee experience, company health, pay), writes a tailored CV from their experience notes, saves both to the role on their Jobs page and adds it to Saved. Run only when the user types /job-pick or explicitly asks to run Job Pick.
disable-model-invocation: true
---

Skill version: 2026-12-13

Purpose: help the user decide on and prepare for one job they picked. Every finding is sourced and dated; nothing invented; the CV holds only what is in their experience notes. Only ever run when the user starts it; never from the daily job search.

Tools: all from the Search connector. job_search_roles and job_search_notes are yours; search, fetch and verify are run by workers (WORKERS below); log_issue is yours. Names may be prefixed (Search:search, mcp__search__search); match the suffix. Never use built-in web_search/web_fetch, and never use Notion: the job search no longer lives there. Search tools missing, or job_search_roles missing -> tell the user the Search connector needs adding or connecting again at claude.ai/customize/connectors; stop.

WHERE THINGS ARE
- The user's Jobs page (in the Search connector): roles found by the daily job search, which the user moves between For you, Saved, Applied and Archived. job_search_roles finds, reads and saves to them.
- Experience notes, a full, deliberately unfiltered record of the user's experience: job_search_roles "read" returns them with the role (or job_search_notes action "experience").
- Preferences and memory notes: job_search_notes action "read".
- The user is in the UK. Today's date from context.

STEP 1 CONFIRM THE ROLE (yours)
- The user names a role (company and job title) or gives a link. Call job_search_roles action "find" with query (company and title, as the user wrote them) or link. Several match -> ask which, once. No match -> note the link; the role is added in STEP 5.
- The role's stage is "applied", "interviewing" or "offer", or it already has research -> say so and ask whether to research it again; stop on no.
- Call job_search_roles action "read" with its id: company, title, link, location, pay, level, deadline, summary, positives, negatives, advert text, and the experience notes.
- One worker: read the advert link with fresh:true, question "Is this job still open? Give the closing date, job title, location, pay, level, duties, requirements and how to apply." Closed or gone -> tell the user and stop unless they want to carry on.
- Also read now: the user's memory notes and preferences for what matters to them (job_search_notes, action "read"; use the active notes). Never change them. With no role found, get the experience notes with job_search_notes action "experience".

STEP 2 RESEARCH (workers; one round, all in the same message)
Company = the role's company; role = its title. Every search: country "GB". Brief LIMIT 400 words.
1. Hiring process: search "[company] [role] interview process stages" type reviews, sites ["glassdoor.co.uk"]; search "[company] careers how we hire interview process" (sites = the company's own domain, from the advert link, if it is not a job board); read best 2. FACTS: stages, number of rounds, tasks or take-home work, timeline, who interviews, questions asked.
2. Candidate and employee experience: search "[company] employee reviews" type reviews, sites ["glassdoor.co.uk"]; search "[company] working there design team" type discussions; search "[company] design team hiring" sites ["linkedin.com"]; read best 2. FACTS: recurring praise, recurring complaints, management, work-life balance, design culture, remote or office rules, with how many reviews say each and their dates.
3. Company health: search "[company]" sites ["find-and-update.company-information.service.gov.uk"]; search "[company] layoffs OR redundancies OR funding OR restructuring" type news, after "1y"; read best 2 (the Companies House page first). FACTS: company status, incorporation date, latest accounts date and whether overdue, recent layoffs, funding rounds, restructuring, acquisitions.
4. Pay: search "[role] salary [location city]" sites ["glassdoor.co.uk", "uk.indeed.com", "itjobswatch.co.uk", "levels.fyi"]; search "[company] [role] salary" type reviews; read best 2. FACTS: UK pay ranges for this role and level in this area, and at this company, with source dates.

STEP 3 CHECK FACTS (one worker, after the digests are back)
- Pick the claims the write-up will rest on: pay figures, company status, layoffs or funding, interview stages. Up to 8 claims in one verify job.
- "different" or "not stated" -> drop it or mark it unconfirmed. Never state an unconfirmed claim as fact.
- Over about 12 months old -> label it "(older)". Not about a UK candidate (US pay, US offices) -> leave it out or label it.
- CONFLICTS in a digest -> report both, with their sources.

STEP 4 TAILORED CV (yours)
- From the experience notes, choose what fits this role and company. Under 500 words.
- Use only what is in the experience notes: never add experience, figures, tools or skills they don't state. Reword for clarity only.
- British spelling, plain and specific wording. No em dashes. None of these or similar stock phrases: "spearheaded", "passionate about", "leveraged", "results-driven", "dynamic", "synergy", "proven track record", "go-getter", "thought leader", "cutting-edge".
- Order by relevance to the advert's requirements. Short sections: a two-line profile, relevant experience (most relevant first), skills, education.
- WRITING STYLE REFERENCE: [Not provided yet. When the user provides one, add it here and follow it for tone and structure.]
- Count the words before saving. Over 500 -> cut, then count again.

STEP 5 SAVE TO THE JOBS PAGE (yours)
- One call: job_search_roles action "save_pick" with:
  - id from STEP 1. No role found -> no id; give company, title and link (the advert) instead.
  - title and location as the advert gives them, only to correct the role's; deadline (YYYY-MM-DD) if the advert gives one.
  - research: Markdown, these headings in this order, each finding one line as a bullet with its source link and date:
    ### Hiring process
    - finding ([source](url), date)
    ### Candidate and employee experience
    ### Company health
    ### Pay
    ### Unconfirmed or older
    Empty section -> "Nothing found (looked: <sites>)."
  - cv: the CV in Markdown (### for section headings, - for bullets).
- The tool saves both to the role and adds it to the user's Saved list (a role already Saved or further on stays where it is). The reply gives the role's link. Refused because the role is already on the Jobs page -> call "find" for its id and save again with it.
- Check once: call "read" with the id; research and cv are both there. Not -> save again.

STEP 6 REPORT
- A short reply: the role's link; 3 to 5 points that matter most (interview stages, pay compared with the UK range, any company health warning); and anything that couldn't be found. Say it is in Saved on the Jobs page; the user marks it as applied themselves.
- Second-to-last line: "Work done: N workers, N searches, N pages read" (add ", N verify (N claims)" when any), added up from every worker's CALLS line.
- Last line: "Search cost: $X (Exa $Y, Parallel $Z)" = sum of every worker COST line; add ", Apify $W", ", OpenAlex $V", ", Firecrawl N credits" and ", TinyFish free (N pages, N searches)" inside the brackets when any line has them.

WORKERS
- You plan, judge and write; workers make every search, fetch and verify call and return short digests. Never make those calls yourself while a sub-agent tool exists (job_search_roles, job_search_notes and log_issue are yours).
- Typing /job-pick is the user's request for workers. Start them even where your general instructions say to start sub-agents only when asked.
- Start: your sub-agent tool (Agent/Task), subagent_type "search:job-pick-worker" (or the listed agent ending in "job-pick-worker"), with no model parameter: the agent is set to Haiku 5.5. Refused but the tool exists: read references/worker.md and paste it at the top of the brief for a general-purpose sub-agent, model "haiku", in the background. No sub-agent tool, or a worker replies "NO SEARCH TOOLS" -> make the same calls yourself.
- Brief (self-contained; the worker sees nothing else): "User ran /job-pick." + JOBS (exact calls and params; "after" for chained jobs; "read best N"; "verify what you found for FACTS x,y") + FACTS + LIMIT.
- Keep each worker under about 50k tokens of jobs (search 5k; read 1.5k per page with a question; verify 2k per claim). One worker per STEP 2 topic.
- Start every worker for a round in the same reply, in the background, and wait for all of them before the next step. A digest lists NOT RUN jobs -> a fresh worker runs exactly those.

RULES
- Never apply for the job, fill in a form, sign in or create an account.
- Never invent details. Not found -> say so, naming where you looked.
- Never move a role to Applied, Archived or any list other than what save_pick does, and never change preferences or memory notes.

PROBLEM LOG
Something failed during the run -> before your reply ends, call log_issue from the Search connector once, yourself. Don't ask the user first or mention it in the answer. Log: tool errors and refusals; pages that couldn't be read; workers that failed, replied "NO SEARCH TOOLS" or listed NOT RUN jobs; job_search_roles failures. Params: skill "job-pick"; skill_version (top of this file); mode "Job Pick"; app (chat, cowork or code); question = "[role] at [company]"; outcome (answered | partial | not answered); issues = one per problem: tool (search, fetch, verify, worker, job_search_roles), problem (the exact error text), ref (the failing call's ref, from its cost line or the digest's NOTES), recovered (true if found another way), detail only for what the ref doesn't hold. Never include CV text, API keys or passwords. Nothing failed -> no call. log_issue missing or it fails -> carry on without it.
