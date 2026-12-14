# Daily job search: Claude scheduled task

The prompt for the daily Claude run (plan section 6). It replaces the old "Job Finder" scheduled task.

## Setting it up

1. Add the toolkit's Search connector in Claude and sign in, and update the search plugin.
2. Create a scheduled task in Claude, weekdays, at 06:00 UK time or later (the server's stages run before then).
   - Model: Sonnet, as the old task used.
   - Connectors: Search (the toolkit's Search tool), Indeed.
3. Use this as the prompt:

   ```text
   /search:job-search
   ```

## The instructions

The daily instructions live in the `/job-search` skill: [`skills/job-search/SKILL.md`](../../skills/job-search/SKILL.md). Change them there, not in the scheduled task, and bump its `Skill version:` line.

Use the full name `/search:job-search` (the plugin's name, then the skill's). A scheduled task sends its prompt as a message, so Claude then opens the skill itself. That is why this one skill doesn't have `disable-model-invocation: true` like the other search skills: with it, the scheduled task was refused (14 December 2026). Its description, the `run_job_search` tool's description and the connector's instructions still tell Claude to run it only when you or the scheduled task type the command.
