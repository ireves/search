# Search for Claude

Web research for Claude using Exa and Parallel (with optional TinyFish, Firecrawl, Apify and OpenAlex), through one custom connector you host on Vercel ([`connector/`](connector/)).

- **Skills (version 2):** [`skills/better-search`](skills/better-search) (everyday, `/better-search`) and [`skills/uni-search`](skills/uni-search) (sourced research and large fact checks, `/uni-search`). Both run when you type the command. Claude can also suggest one, but it asks you first.
- **Diagnostics:** [`skills/search-report`](skills/search-report) (`/search-report`) writes a step-by-step record of a search run, including every tool call and worker output, lists likely problems, and saves the report to the problem log.
- **Problem log review:** [`skills/search-log`](skills/search-log) (`/search-log`, or ask Claude to review the search problem log) reads the log through the Search connector, groups the problems, explains likely causes and suggests fixes, then waits for your go-ahead before changing anything.
- **Job Pick:** [`skills/job-pick`](skills/job-pick) (`/job-pick`) researches a job you picked from the daily job search (hiring process, reviews, company health, pay), writes a tailored CV from your experience notes and adds the role to Saved on your Jobs page, with its own Haiku worker ([`agents/job-pick-worker.md`](agents/job-pick-worker.md)). Runs only when you type the command.
- **Worker:** [`agents/search-worker.md`](agents/search-worker.md), a Haiku worker that runs the searches and returns short fact lists, so the main Claude's memory stays clear.
- **Version 1 backup:** [`v1/`](v1) (web-search and deep-search, no workers), installable as the `search-v1` plugin.
- **Problem log:** the search skills save errors and failures, and search-report saves its whole report, to the connector's problem log, for later troubleshooting. The connector also records every search call (engines, settings, timings, errors). Since 14 December 2026 the log is kept in the toolkit Search tool's own Cloudflare database, and Claude reads it back with the connector's `search_log` tool.
- **Job search:** [`skills/job-search`](skills/job-search) (`/job-search`) is the daily job search, run by a scheduled task. It reviews the roles the toolkit's Search tool found that morning (and reruns any stage that failed through `run_job_search`, which nothing else uses). Runs only when you or the scheduled task type the command. How it works: [`docs/job-search/README.md`](docs/job-search/README.md); setup: [`docs/job-search/setup.md`](docs/job-search/setup.md).
- **API keys:** added on the connector's own settings page; write-only.
- **Setup guide:** [`docs/connector-setup.md`](docs/connector-setup.md).

The connector does the engine-specific work itself (choosing the engine, trimming results, removing duplicates, reading Reddit threads with comments), so the skills only describe what Claude should find, not how each engine works. Details: [`connector/README.md`](connector/README.md).

What the skills do, in plain English: [`docs/skills-guide.md`](docs/skills-guide.md).

Research behind the connector and skills: [`docs/research-findings.md`](docs/research-findings.md).
