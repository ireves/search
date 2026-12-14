# Notes for Claude

## Change history (problem log context)

Every merged change to the connector (now in ireves/toolkit, `apps/search`) or the skills here gets a row in the problem log's change history, added after the merge with the Search connector's `search_log` tool, action `add_change` (the log moved from Supabase to the connector's own Cloudflare database on 14 December 2026):
- `at` (merge time, UTC), `repo` (ireves/toolkit or ireves/search), `pr`, `sha` (short commit), `title`, `areas` (connector, skills, worker, logging, jobs, docs), `summary`.
- `effects`: how it changes search output or the problem log, and what entries logged before it will lack.
- `addresses`: ids of problem log entries it was meant to fix.

Any change to a skill's SKILL.md also bumps its `Skill version:` line (date, plus a letter for a second change that day). The skills pass it to `log_issue`, so the log shows which version ran.

The search-log skill reads this history to judge each log entry against what the tool did at the time.
