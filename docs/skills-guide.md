# Your search skills: a guide

This explains what the search skills do and how to use them. This is version 2. Version 1 (web-search and deep-search) is kept as a backup in the [`v1`](../v1) folder.

Both skills use your Search connector, which combines two search engines:

- **Exa** finds pages by meaning. It's best for articles, research papers, people, companies, job listings and official pages.
- **Parallel** reaches places Exa can't, such as Reddit, X, Glassdoor and Trustpilot, and is used as a backup reader.
- **TinyFish** (optional) is free for 1,000 page reads and 12,000 searches a day. When its key is added, it reads web pages (including PDFs) before anything else, and gives the Google-style second opinion on searches described under Firecrawl below. This keeps the paid engines for what they do best.
- **Firecrawl** (optional) reads web pages when TinyFish can't, so Exa and Parallel are used less. It also gives a second opinion on everyday, discussion and review searches, and steps in when Exa and Parallel find little, whenever TinyFish isn't set up or fails. It ranks like Google, so it finds forum threads and popular recommendations that Exa can miss.
- **Apify** (optional) adds live job adverts from LinkedIn, Indeed, Glassdoor and Totaljobs to job searches when its key is added. Each board runs its own scraper, so job searches take up to a minute longer and cost a few cents.
- **OpenAlex** (optional, uni-search only) adds a free index of about 300 million research papers when its key is added. For questions about studies and research, uni-search's paper searches show OpenAlex's papers first and Exa's after. Each paper comes with its journal, how often it has been cited, and a link to a free copy when one exists. When OpenAlex keeps its own copy of a paper (about 60 million, including many behind paywalls), Claude can read the whole paper from that copy for $0.01.

The connector decides which engine to use, removes duplicates and trims results, so Claude only sees what's relevant.

**Problem log.** When something goes wrong during a search (an engine is down, a key is rejected, a page can't be read, a worker stops early), every search skill saves a short note of it to your connector's problem log (search-report saves its whole report there too), without asking or interrupting the answer. The note says what you asked, whether it followed earlier questions (and what they were), and which call failed. The connector itself records each call's search engines, settings and errors, so the note stays short. Claude can read the log back with `/search-log`. This makes later problems easier to track down. It is kept in the toolkit Search tool's own database.

A few habits help with answers that aren't clear-cut:

- Every search is set to the UK, so shops, prices and rules come from UK sites where possible.
- Questions asking for recommendations ("app like X", "worth it") also search Reddit and forums. Product questions use a shopping search, where the Google-style results (TinyFish or Firecrawl) count most.
- When no page states the answer outright, Claude reads the two or three closest pages and gives the best-supported answer, saying how sure it is and what's missing, instead of stopping at "couldn't find".

## What's new in version 2

**Workers do the searching.** A worker is a smaller, cheaper Claude model (Haiku 5.5) that Claude hands simple jobs to. Claude always uses workers when they're available, including for follow-up questions.

1. The main Claude plans what to look for.
2. It sends workers a short list of searches and page reads.
   - Several workers run at the same time when a question has more than one angle. Claude starts them all at once in the background, then waits until every one has reported back before answering.
3. Each worker runs its searches and sends back a short list of facts, each with its link and date.
   - The long search results stay with the worker, so the main Claude's memory isn't filled with them.
4. The main Claude decides what's true, fills gaps and writes the answer.

**Workers never run out of room.** Each worker's memory must stay well under 100,000 tokens (roughly 75,000 words). Before handing out jobs, Claude estimates how much text each search and page read will bring back. If one worker's share would be too large, Claude splits the jobs across more workers that run at the same time, so nothing is dropped. If a worker still sees it is running short, it hands back the jobs it hasn't done and Claude gives them to a fresh worker.

**Facts come from proper sources.** Auction and second-hand listings (eBay, Vinted, Gumtree, Facebook Marketplace, Etsy) are left out of searches and never used as evidence, except for second-hand prices when you're buying used.

**Pages that won't load don't hold things up.** A page read gives up after about 30 seconds in total (45 seconds for live prices), instead of trying each reading service in turn for up to two minutes. Claude also only reads links that came from search results, never guessed addresses.

**Research papers and long PDFs.** For specific facts, a worker asks the page a narrow question and gets the matching passages from anywhere in the document. To understand a whole paper (a summary, its methods or limits), a worker reads it in full: up to 60,000 characters at once, which covers most papers. Longer documents are read in parts, each part by its own worker if needed, so no worker runs short of room.

**Where workers run:** in the Claude app wherever Cowork features are available, and in Claude Code. If workers aren't available (for example in a plain chat where Cowork features haven't reached your account yet), Claude does the searches itself, the same way version 1 did. The answer is the same; it just uses more of the main Claude's memory.

**New names:** `/uni-search` (replaces deep-search) and `/better-search` (replaces web-search). In the Claude app they may show as `/search:uni-search` and `/search:better-search`.

## uni-search: sourced research

**When it's used:** when you type `/uni-search` followed by your question. If Claude thinks it would help and you haven't typed it, Claude asks first and only goes ahead if you say yes. Your yes covers uni-search for the rest of that conversation. If you say no, Claude carries on without it, but it can ask again later in the conversation.

**Rules for both options:**

- Every fact has a source link.
- Claude never states something it can't back up. If it draws its own conclusion, it says so and builds it on cited facts.
- If your question assumes something that turns out to be false, Claude says so first.

**First, it asks how thorough to be** (unless you've already said, for example `/uni-search research: ...`):

- **Auto:** Claude picks the right amount of work for the question.
  - A single fact: one worker searches, reads the official page and checks the fact.
  - A few facts on one topic: two workers search from different angles, then the key facts are checked.
  - A comparison or long list: a research agent, plus workers reading each item's official pages, then gaps are filled and facts checked.
  - The answer appears in the chat with source links and confidence labels.
- **Research:** in-depth research, up to 3 pages.
  1. Claude asks one more question: **Claude Doc** or **Chat**.
     - It asks straight away, before searching, so you're not kept waiting at the end.
     - Skip the question by saying it upfront, for example `/uni-search research, in chat: ...`.
  2. Two independent research agents (one from Exa, one from Parallel) investigate the question.
  3. At the same time, workers search from different angles: official sources, recent news, studies, people's experiences and critics.
  4. Claude compares everything, settles disagreements by reading the original source, and checks every key fact.
  5. **Source check (new):** before writing, a worker opens every page Claude plans to cite and confirms it says what Claude claims. Anything that doesn't match is fixed or removed.
  6. The report has these sections:
     - **Bottom line:** the direct answer.
     - **Key findings:** one fact per point, each with its source.
     - **Analysis** (only when you ask why or how): Claude's reasoning, clearly marked, built on the findings.
     - **Where sources disagree** (only if they do).
     - **Not confirmed** (only if something couldn't be checked).
     - **Sources:** a numbered list.
- **Fact Check:** for very large checking jobs, such as a dissertation chapter, a research report or documentation.
  1. Claude asks one more question: what to check.
     - **Both** (checks claims against the links the document gives, and finds sources for claims with none).
     - **Cited claims only**.
     - **Find sources only**.
     - Skip the question by saying it upfront, for example `/uni-search fact check, cited claims only: ...`.
  2. Give the document by pasting it, attaching it, or linking to it. Links to your sources can be given with it.
  3. Claude opens a Claude Doc straight away. The result always goes there.
  4. Claude lists every claim in the document that can be checked (figures, dates, names, quotes, findings, anything credited to a source). Opinions and arguments are skipped.
  5. Many workers check the claims at the same time, in batches:
     - A claim with a link: a worker opens the linked page and checks it says what the document claims.
     - A claim naming a source without a link (for example "Smith, 2021"): a worker finds that source, then checks it.
     - A claim with no source: a worker looks for a source that states it.
  6. Claims that aren't settled get a second, more careful look. Each claim gets one verdict: supported, partly supported, not in the cited source, contradicted, outdated, source found, no source found, or could not check.
  7. The doc lists problems to fix first (with suggested wording), then new sources found, claims with no source, confirmed claims, and anything that couldn't be checked.
  - **Cost and speed:** it uses the cheapest check that can settle each claim and never uses the costly research agents. A claim with a link costs about $0.002 to check; one that needs a source found costs about $0.02. If a document has more than 200 claims, Claude asks first whether to check them all (with an estimated cost) or only the key ones. It is slower than the other options.

**Harvard references (optional):**

- Choose **Harvard** instead of **Links** when Claude asks how to reference sources. The question is part of a menu Claude already shows, so it doesn't add an extra step.
- Or say it upfront, for example `/uni-search auto, Harvard: ...`. Once chosen, Claude keeps it for the rest of the conversation.
- You get citations in the text, like (Smith, 2024), and a reference list in the Cite Them Right Harvard style, which most UK universities use.
- Before writing, a worker opens every cited page and collects the author, date, title, journal details and DOI. Claude never guesses a missing detail: no author becomes the organisation's name, and no date becomes "n.d."
- The reference list names every author. "et al." is only used in the text, for sources with four or more authors, for example (Smith et al., 2024).

**Confidence labels you'll see:**

- **Confirmed:** from the official source, or two or more independent sources agree.
- **Likely:** one reliable source says so.
- **Unconfirmed:** only hinted at, or sources conflict. Claude says what conflicts.

## better-search: everyday searching

**When it's used:** when you type `/better-search` followed by your question. If Claude thinks it would help and you haven't typed it, Claude asks first and only goes ahead if you say yes. Your yes covers better-search for the rest of that conversation. If you say no, Claude carries on without it, but it can ask again later in the conversation.

**What's different from uni-search:** the answer should still be accurate and useful, but Claude doesn't need to cite every point. It can combine sources, read between the lines, give its own view and make recommendations. Links are added where they help, such as the official page or a useful thread. Specific facts like prices, dates and versions still come from the search, never from memory. The answer reads like a normal chat reply rather than a report: it gets to the point, and anything it couldn't find or confirm gets a sentence or two at most, only when it matters.

**First, it asks how hard to search** (unless you've already said, for example `/better-search deep: ...`, or you've only given a link to read):

- **Auto:** sized to the question. A simple lookup takes one or two searches; a question with several parts gets a search for each part.
- **Deep:** always searches thoroughly, from several angles at once (official pages, people's experiences, reviews, news). The answer is still only as long as the question needs.

## job-pick: preparing for a job you picked

Type `/job-pick` with a role from your Jobs page (or an advert link). Claude:

1. Checks the advert is still open.
2. Researches, with sources and dates: the hiring process and interview stages, what candidates and staff say (Glassdoor, Reddit, LinkedIn), the company's health (Companies House, recent news on layoffs or funding), and pay compared with UK figures for similar roles.
3. Checks the key facts, and marks anything older than about a year or not about the UK.
4. Writes a CV of under 500 words for this job, using only what is in your experience notes.
5. Saves the research and the CV on the role, in its Research and Tailored CV sections on the Jobs page, and adds it to Saved.

It runs only when you type the command; the daily job search never runs it. How the daily job search works: [`job-search/README.md`](job-search/README.md).

## search-log: reviewing the problem log

**When it's used:** when you type `/search-log`, or ask Claude to check or review the search problem log or earlier search errors. In the Claude app it may show as `/search:search-log`. It needs the Search connector switched on.

**What it does:**

1. Reads the problem log through the Search connector (the last 14 days, unless you name another period), including the record of each search that went wrong.
2. Checks each entry against the history of changes to the tool, so it doesn't count something as a fault when it simply didn't exist yet when the entry was logged. Every change is recorded in the log, with what it was meant to fix.
3. Groups the problems by cause and counts how often each happens, and whether earlier fixes worked.
4. Explains the likely cause of each, says whether that's seen in the log or a guess, and suggests a fix.
5. Asks which fixes you want. It changes nothing until you say so.

## search-report: finding problems

**When it's used:** only when you type `/search-report`, in the same conversation as the search you want to look into. In the Claude app it may show as `/search:search-report`.

**What it does:** it writes a report of everything that happened during the search, without searching again.

1. Claude gathers the record.
   - In Claude Code (and in the Claude app when it can run code), it reads the conversation's saved log. This includes each worker's own searches.
   - Otherwise it works from what it can see in the conversation. It can see what it asked each worker and what each worker sent back, but not each worker's individual searches. The report says so.
2. It checks the run against the search skill's own rules, for example whether the right model was used for workers and whether the cost line adds up.
3. The report has these sections:
   - **Summary:** the question, the option used, how many searches, time taken and cost.
   - **Timeline:** every step in order, with who did it, what tool was used and what came back.
   - **Workers:** what each worker was asked, word for word, what it searched and what it sent back, word for word.
   - **Rule check:** each rule, whether it was followed, and the evidence.
   - **Problems:** what went wrong, the evidence, the likely cause and a suggested fix. Each is marked "seen" or "guess".
   - **Final answer** you were given, and anything Claude **couldn't see**.
4. It's saved to the connector's problem log, next to the errors the other skills log, with a short summary in the chat. If the connector can't save it, it's saved as a file when Claude can save files, or else the whole report goes in the chat.

**Tips:**

- Add `last` to report only the most recent search, for example `/search-report last`.
- API keys and passwords are removed from the report.

## Costs

Above the cost line, every answer has one line with the totals for that answer, such as "Work done: 3 workers, 5 searches, 7 pages read".

Every answer ends with a line like "Search cost: $0.031 (Exa $0.021, Parallel $0.010)". It adds up every search made for that answer, including the workers' searches. When TinyFish was used, the line also says how many free pages and searches it handled, such as "TinyFish free (2 pages)". It doesn't include Claude's own usage, which comes out of your Claude plan as usual. Workers use Haiku, Anthropic's smallest and cheapest model.

Each search costs a little under one US cent. A uni-search Research report costs up to about $1.40, mostly for the two research agents. Auto usually costs a few cents. Fact Check costs about $0.002 per claim that has a link and about $0.02 per claim that needs a source found, so a 100-claim document costs between about $0.20 and $2.

## If something goes wrong

- **"has no API key" or "rejected the API key":** open your connector's settings page at [search-connector.vercel.app/settings](https://search-connector.vercel.app/settings) and add or replace the key.
- **One engine is unavailable:** Claude carries on with the other and tells you.
- **A page needs a login** (such as LinkedIn): Claude can't read it and will say so.
- **Version 2 misbehaves:** switch back to version 1. Steps are in [`v1/README.md`](../v1/README.md).

## Installing and updating the skills

The skills install as one plugin straight from this GitHub repository. If you already installed the **search** plugin with **Sync automatically** turned on, version 2 arrives on its own. To get it straight away, open **Customize**, then **Plugins**, and select **Check for updates** on the **ireves-search** marketplace.

First-time setup is in [connector-setup.md](connector-setup.md).

## For whoever edits the skills

- The worker's instructions are in [`agents/search-worker.md`](../agents/search-worker.md).
- A copy sits in each skill's `references/worker.md`, for when Claude has to brief a general worker instead.
- After changing the worker's instructions, run `sh scripts/check-worker-copies.sh --write` to update the copies.

## Where things are

- Your connector: [search-connector.vercel.app](https://search-connector.vercel.app)
- Settings page for API keys: [search-connector.vercel.app/settings](https://search-connector.vercel.app/settings)
- Address to give Claude as a connector: `https://search-connector.vercel.app/mcp`
- Full setup steps: [connector-setup.md](connector-setup.md)
