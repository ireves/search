# Setting up the Search connector

The Search connector is one Claude connector that combines Exa and Parallel. It runs on your own Vercel account and connects straight to Claude: no Composio, and no separate Exa or Parallel connectors.

It comes with two skills:

- **better-search**: everyday searching. Type `/better-search` followed by your question and pick **Auto** or **Deep**. Useful links, no formal citations.
- **uni-search**: for when every fact needs a source. Type `/uni-search` and pick **Auto** or **Research** (a cited report of up to 3 pages, as a Claude Doc or in the chat). Sources can be given as links or as Harvard references.

Both hand the searching to Haiku workers where the Claude app supports them. Version 1 (web-search and deep-search) is kept as a backup: see [`v1/README.md`](../v1/README.md).

You'll need: a Vercel account (the free plan works), an Exa account and a Parallel account.

## 1. Get your API keys

1. Exa: sign in at [dashboard.exa.ai/api-keys](https://dashboard.exa.ai/api-keys) and create a key. Exa gives $10 of free credit each month.
2. Parallel: sign in at [platform.parallel.ai](https://platform.parallel.ai) and create a key.
3. Optional, TinyFish: sign in at [agent.tinyfish.ai/api-keys](https://agent.tinyfish.ai/api-keys) and create a key. When it's added, TinyFish reads web pages (including PDFs) before the others and adds Google-style results to searches. It is free for 1,000 pages and 12,000 searches a day, so it saves Exa, Parallel and Firecrawl usage. When the day's allowance runs out, the others take over until midnight UTC.
4. Optional, Firecrawl: sign in at [firecrawl.dev/app/api-keys](https://www.firecrawl.dev/app/api-keys) and copy your key. When it's added, Firecrawl reads web pages first, which saves Exa and Parallel usage, and adds a second opinion to searches. Its free plan gives 1,000 credits a month: a page read costs 1 credit and a search 2.
5. Optional, Apify: sign in at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) and copy your personal API token. When it's added, jobs searches also bring back live adverts from LinkedIn, Indeed, Glassdoor and Totaljobs (Totaljobs only for UK searches). Each jobs search costs about 1 to 5 cents and takes up to a minute longer.
6. Optional, OpenAlex: create a free account at [openalex.org](https://openalex.org), then copy your key from [openalex.org/settings/api](https://openalex.org/settings/api). When it's added, `/uni-search` searches for research papers look in OpenAlex first, a free index of about 300 million papers, and show citation counts and links to free copies. Claude can also read the full text of papers OpenAlex keeps a copy of, including many behind paywalls, for $0.01 each. The free key covers about 1,000 searches, or about 100 full-text reads, a day at no charge.
7. Keep the keys somewhere safe for step 3. You won't need the Vercel dashboard to add them.

## 2. Put the connector on Vercel (one time)

Already done for your account: the project is at [search-connector.vercel.app](https://search-connector.vercel.app) with private key storage connected. Only the admin password is left:

1. Open [the project's environment variables](https://vercel.com/iuri7/search-connector/settings/environment-variables).
2. Add `ADMIN_PASSWORD` with a password of at least 12 characters. Tick **Sensitive** so it can't be read back.
3. Ask Claude to redeploy the connector, or open **Deployments** and redeploy the latest one.

To set it up on another account, ask Claude (with the Vercel connector switched on), or:

1. Go to [vercel.com/new](https://vercel.com/new) and import the GitHub repository `ireves/search`.
2. Under **Root Directory**, choose `connector`.
3. Under **Environment Variables**, add one:
   - Name: `ADMIN_PASSWORD`
   - Value: a password of at least 12 characters. You'll type it when connecting Claude and when managing keys.
4. Select **Deploy** and wait for it to finish.
5. Add storage for your keys:
   - Open the project's **Storage** tab and select **Create**, then **Blob**.
   - Set access to **Private**, then connect it to this project.
   - Open **Deployments** and redeploy the latest one, so it picks up the storage.
6. Under **Settings**, then **Deployment Protection**, set Vercel Authentication to **Only Preview Deployments**. Otherwise Vercel puts its own login in front of the connector and Claude can't reach it.
7. Note your project's main address, shown under **Domains**, for example `https://search-yourname.vercel.app`. Use this one, not the long address of a single deployment: Vercel puts a login in front of those.

This is the only time you need the Vercel dashboard. If you ever change `ADMIN_PASSWORD`, every Claude connection signs out and saved keys need adding again.

## 3. Add your keys (no dashboard needed)

1. Open `https://<your-address>/settings` and sign in with your admin password.
2. Paste the Exa key into **Exa API key** and select **Save**. Do the same for Parallel, and for TinyFish, Firecrawl, Apify and OpenAlex if you have keys.
3. Select **Check keys work**. Each key you added should show **works**.

Then add a passkey, so you can sign in with Face ID, Touch ID or a security key:

4. On the same page, under **Passkeys**, type a name (for example "iPhone") and select **Add a passkey**.
5. Follow your device's prompt.
   - On an iPhone, iPad or Mac, the passkey is saved in iCloud Keychain and works on all your Apple devices.
   - On another computer, choose "use a phone or tablet" and scan the QR code with your phone.
6. From now on, sign-in uses the passkey only. The admin password no longer signs in, so someone who learns it still can't get in.

About passkeys:

- A passkey only works at `search-connector.vercel.app`, so a fake lookalike site can't use it. Always open the connector at that address.
- You can add up to 5, for example a phone and a hardware security key as a backup.
- Lost every passkey? In Vercel, add the setting `ALLOW_PASSWORD_SIGN_IN` with the value `true` and redeploy. Sign in with the password, remove the old passkey, add a new one, then delete the setting.

How the keys are protected:

- They're encrypted before they're stored, in private storage that only this project can read.
- Once saved, a key can be replaced or removed, but never displayed again: not on the settings page, not to Claude, not anywhere.
- The settings page only opens with your passkey (or, before you add one, your admin password), and blocks repeated wrong guesses.
- You can add other secrets the same way under **Add another secret**.

## 4. Connect Claude

### Claude apps (web, desktop, mobile) and Cowork

1. Go to [claude.ai/customize/connectors](https://claude.ai/customize/connectors) and add a custom connector.
2. Name it `Search` and paste `https://<your-address>/mcp` as the address.
3. Select **Connect**. A page from your connector opens: select **Connect with passkey** (or, if you haven't added one, type your admin password).
4. Remove the old Exa and Parallel connectors (and any Composio search tools), so Claude doesn't see two sets of search tools.

### Claude Code

Run this once in a terminal, then type `/mcp` inside Claude Code and sign in with your passkey in the browser window that opens:

```
claude mcp add --transport http search https://<your-address>/mcp
```

## 5. Install the skills

The skills install as one plugin straight from this GitHub repository, so later changes arrive on their own.

### Claude apps and Cowork

1. If you uploaded the skills before, delete those copies under **Customize**, then **Skills**.
2. Open **Customize**, then **Plugins**, and select **Add marketplace**.
3. Enter `ireves/search` and turn on **Sync automatically**.
4. Find **search** in the list and select **Install**. Its skills also work in chat and Claude Code.

To get a change straight away, select **Check for updates** on the marketplace.

### Claude Code

```
/plugin marketplace add ireves/search
/plugin install search@ireves-search
```

Then, in `/plugin`, open **Marketplaces**, select **ireves-search** and choose **Enable auto-update**.

## 6. Stay in control of searches

`/better-search` and `/uni-search` run when you type them. Claude can also suggest one when it would help, but it must ask you first, unless you've already used or approved that skill in the same conversation. This rule is written in each skill's description and in its first step, and in the connector's own instructions. It is an instruction to Claude rather than a technical block: the block (`disable-model-invocation: true` in `SKILL.md`) was removed on 31 December 2026 because it also stopped Claude from suggesting the skills. `/job-pick` and `/search-report` still have it.

`/job-search` runs only when you or the daily scheduled task type it.

To stop Claude calling the connector's tools without a skill:

1. Go to [claude.ai/customize/connectors](https://claude.ai/customize/connectors) and open the Search connector.
2. Under its tool permissions, set `search`, `fetch`, `verify` and `research` to need your approval.
3. You can also turn the connector off in a chat's tools menu and switch it on only when you want it.

The Claude app's own web search is separate. Turn off **Web search** in the chat's tools menu if you don't want Claude searching at all unless asked.

## 7. Check it works

1. In a new chat, ask: "What's the latest version of Blender?"
   - Claude should **not** load better-search or call the connector without asking you first.
2. Type `/better-search auto: What's the latest version of Blender?`
   - Claude should start a worker that searches and confirms the version on blender.org.
3. Type `/uni-search` followed by a question.
   - Claude should ask **Auto** or **Research** before searching.
   - With Research, it should then ask **Claude Doc** or **Chat**.
   - With Claude Doc, the doc should appear first and fill in as the research progresses.

## 8. Problem log Claude can read (optional)

This lets Claude read back what went wrong in earlier searches, with each search's engines, settings and errors. It uses a free Supabase project.

1. Make the tables:
   - In Supabase, open your project and go to **SQL Editor**.
   - Paste the contents of [`connector/supabase/problem-log.sql`](../connector/supabase/problem-log.sql) and select **Run**.
   - If it complains about `cron`, turn on **pg_cron** under **Database > Extensions** and run it again.
2. Copy two values from the project's **Settings > API Keys** page:
   - the project URL (like `https://abcd.supabase.co`)
   - the **publishable** key (starts `sb_publishable_`). Never use the secret key.
3. On the connector's settings page, save them as **Supabase project URL** and **Supabase publishable key**.
4. In Claude, switch on the Supabase connector where you want Claude to read the log.
5. To check: run a search, then ask Claude to read the newest rows of `search_calls`.

The publishable key can only add rows to these two tables. It can't read them or touch anything else in the project.

## Costs (approximate, October 2026)

| Action | Cost |
|---|---|
| A normal `search` (both engines) | about $0.008 |
| A `fetch` of one page | about $0.001 to $0.002 |
| A `fetch` of a paper from OpenAlex's full-text copy | $0.01 |
| `verify`, per claim | about $0.008 |
| `research` quick / standard / deep | about $0.03 / $0.10 / up to $1.10 |

Vercel's free plan covers personal use of the connector itself.

## Problems

| What you see | What to do |
|---|---|
| "has no API key" | Add the key on the settings page. |
| "rejected the API key" or "out of credit" | Replace the key, or top up the account with Exa, Parallel, Firecrawl or Apify. If it's TinyFish, Firecrawl, Apify or OpenAlex, Exa and Parallel still search and read pages. For TinyFish, "out of credit" means the free daily allowance is used up; it resets at midnight UTC. |
| "OpenAlex rate limit reached" | The OpenAlex key has used its free $1 for the day. It resets at midnight UTC; paper searches still work through Exa until then. |
| "Storage not connected" on the settings page | Connect a private Blob store (step 2, sub-step 5). |
| You want to see what went wrong in earlier searches | The skills save errors to a problem log. With Supabase set up (step 8), ask Claude to "check the search problem log": it reads it with the Supabase connector. Otherwise, in Vercel, open the project's **Storage** tab, select the Blob store and, in its list of files, open `search-connector/issues`. There is one folder per day and one file per search that had problems; `/search-report` reports are the `.md` files beside their entries. |
| Claude asks you to reconnect | Normal after "Sign out all connections" or a password change. Reconnect in Claude's connector settings. |
| "Setup needed" page | `ADMIN_PASSWORD` is missing or shorter than 12 characters. Add it in Vercel and redeploy. |
