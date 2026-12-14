# Job search: how it works

Since 13 December 2026 the job search runs on the toolkit's Search tool (Cloudflare Workers, in `ireves/toolkit` under `apps/search`), with its own **Jobs page**. Notion is no longer used; the old Job Applications database is kept only as a backup. The server code in this repository's `connector/lib/jobs/` is the old version and is no longer run.

## Each day

1. **The server runs four stages** on its own each weekday morning:
   - **Recheck:** opens every kept role's advert and marks it Active, Almost Gone or Closed, and lists saved or applied roles whose advert closed.
   - **Companies:** reads the job lists of the 12 companies checked longest ago.
   - **Job sites:** searches Indeed, LinkedIn and Glassdoor for each role and place you want.
   - **LinkedIn posts:** finds recent posts from people hiring.
   It filters the results with your preferences, leaves out anything found before, saves each advert's text and keeps new roles waiting for review.
2. **Claude's scheduled task** ([`scheduled-task.md`](scheduled-task.md)) runs the `/job-search` skill. Claude:
   - checks the morning's stage reports, and runs any stage again that failed or didn't run;
   - turns the feedback you left on roles into memory notes;
   - reviews every new role: it rejects non-jobs, duplicates, and roles outside your role, location and Exclude preferences, and keeps the rest with a summary, fit, positives and negatives;
   - reads careers pages the server couldn't;
   - suggests notes from patterns in the roles you marked "Not for me";
   - and ends with a summary, including what it cost.

Kept roles appear under **For you** on the Jobs page. You move them to Saved, Applied or Archived.

## When you pick a role

Type `/job-pick` with the role. Claude researches it (interviews, reviews, company health, pay), writes a tailored CV from your experience notes, saves both on the role and adds it to Saved. See [the skills guide](../skills-guide.md).

## Giving feedback

- Write in "Feedback for Claude" on a role on the Jobs page, or tell Claude in any conversation (for example "remember I don't want agency roles").
- Claude saves it as a memory note and uses it from the next run. You can see, edit or pause notes under Preferences on the Jobs page.
- Your search preferences are yours: you edit them on the same page, and Claude never changes them.

## Costs

- **Server, through Composio:** about $0.0008 a page read, $0.00025 to $0.001 a search. A normal day is a few US cents.
- **Search connector:** only when Claude reads careers pages the server couldn't, or a search stage failed.
- Each day's costs are in Claude's summary.

## More detail

- The old setup and design notes: [`setup.md`](setup.md), [`plan.md`](plan.md) (Notion-era, kept for history)
