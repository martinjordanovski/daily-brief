# Security

This repo builds a public daily news brief with Claude: GitHub Actions fetches news feeds, Claude summarises
them, and the results are committed here and shown at https://martinjordanovski.com/daily-brief/.
The news text comes from the open internet, so it is treated as untrusted input from start to finish.

This page says what the defences cover, what they rely on, and what can still go wrong.

## What is protected

**Prompt injection from news text** (hidden instructions in an article, aimed at the model):

- **The model can't take actions.** It gets no tools and answers in a fixed JSON format. Anything that doesn't
  validate is dropped, story by story.
- **The model can't add links.** It returns item ids, never URLs. Ids must exist in today's items, and each item
  can back only one story. Links come only from the fetched feeds, and an RSS feed's links must stay on its own site.
- **News text can't pose as instructions.** It reaches the model as JSON with `<` and `>` encoded, inside a block
  the system prompt marks as data. Items that address an AI ("ignore previous instructions", "system prompt:")
  are sent with their title only.
- **Odd output is dropped.** A story must share words with the items it cites. Stories with meta-talk, promotion
  or "visit this site" are dropped, and every drop is logged in the run.
- **Text stays text.** Every field is cut to a fixed length and stripped of markup, angle brackets and URLs.
  The page inserts it escaped, under a Content Security Policy that blocks inline scripts, and `feed.xml`
  escapes it so feed readers show it as text.

**Credentials:**

- **No API key exists.** The job signs in with Workload Identity Federation: GitHub's short-lived identity token
  is swapped for a roughly 10-minute Anthropic token. The Claude Console rule accepts tokens only from this
  repo's `main` branch and maps them to a workspace with a $10 monthly spend limit.
- **The write token is used only to push.** The job clones without it, so it is never on disk while feeds are parsed.
- **Nothing third-party runs in the job.** No third-party GitHub Actions, and Python's standard library only.

**Network:**

- Feeds and pages are fetched over https only, redirects included, and responses are size-capped. Pages read for
  preview images are never fetched from IP addresses or local host names, and image addresses must be `https`.

**Tampered data files:**

- If a data file in this repo were changed by hand, the page still shows its content as text only: numbers,
  dates and URLs are checked before they reach the page, and only `https` links are used.

## What it relies on

- **The GitHub account that owns this repo.** Whoever can push to `main` controls the brief and what the page
  shows. Force-pushes to `main` are blocked, and a tripwire step fails the run when code or sources change, so
  unexpected commits show up in a failure email. The tripwire is a self-check: someone who can push can also
  edit it.
- **The `github-radar` repo**, which supplies the trending repos and the "New giants" table.
- **The news sites themselves.** A hijacked feed can still link to bad pages on its own domain.

## What can still happen

- **Slanted wording.** A crafted article can still nudge how a summary is worded: making a story sound bigger,
  vaguer or more favourable than it is. It can't add links, run code or reach credentials, and the summary
  still has to match words in the source. If you spot a summary that misrepresents its source, please report it.
- **Wrong or missing stories.** The model can misread a story, and the filters can drop a legitimate one.
  The brief is a summary with links to the originals, not a replacement for them.

## Reporting a problem

Please use GitHub's private vulnerability reporting: the **Security** tab of this repo, then
**Report a vulnerability**. For a summary that misrepresents its source, a normal issue is fine.
