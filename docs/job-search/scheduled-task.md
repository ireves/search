# Daily job search: Claude scheduled task

The prompt for the daily Claude run (plan section 6). It replaces the old "Job Finder" scheduled task.

## Setting it up

1. Add the toolkit's Search connector in Claude and sign in, and update the search plugin.
2. Create a scheduled task in Claude, weekdays, at 06:00 UK time or later (the server's stages run before then).
   - Model: Sonnet, as the old task used.
   - Connectors: Search (the toolkit's Search tool), Indeed.
3. Use this as the prompt:

   ```text
   /job-search
   ```

## The instructions

The daily instructions live in the `/job-search` skill: [`skills/job-search/SKILL.md`](../../skills/job-search/SKILL.md). Change them there, not in the scheduled task, and bump its `Skill version:` line.

The skill only runs when typed as `/job-search`, so Claude never starts it, or the `run_job_search` tool, on its own. If your scheduled task doesn't run the skill from `/job-search`, paste the skill's text (everything after the `Skill version:` line) as the prompt instead.
