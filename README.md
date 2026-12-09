# daily-brief

AI, technology and software development news, summarised every morning by Claude. Leadership & management, psychology and investing are added on Mondays.

Shown at **https://martinjordanovski.com/daily-brief/**. The page reads `data/index.json` and `briefs/*.json` straight from this repo. An RSS feed of the briefs is in `feed.xml`.

## How it runs

`.github/workflows/daily-brief.yml`, every day at 05:13 UTC:

1. **Tripwire**: lists any commit since the last run that changed `.github/`, `scripts/` or `sources.json`. If there is one, the run fails at the end (after publishing), so GitHub emails you. After your own edits that's expected; otherwise disable the federation rule in the Claude Console (Settings > Workload identity). The tripwire is a self-check: someone who can push can also edit it, so it catches careless attackers, not careful ones.
2. **Fetch**: `scripts/fetch.py` reads the sources in `sources.json` (RSS/Atom, Hacker News, github-radar), keeps the last 26 hours (7 days for weekly sections), removes duplicates. Broken sources are skipped and listed in `data/health.json`.
3. **Summarize**: `scripts/summarize.py` sends each section to Claude and validates the answer. It signs in without an API key: GitHub issues a short-lived identity token, which Anthropic swaps for a ~10-minute access token (Workload Identity Federation).
4. **Commit**: `briefs/YYYY-MM-DD.json`, `data/index.json`, `data/health.json`, `feed.xml`.

"Run workflow" with **check_only** ticked tests the sources without calling Claude or saving anything.

## Security

What's protected, what it relies on, what can still happen, and how to report a problem: see [SECURITY.md](SECURITY.md). In short:

- No third-party GitHub Actions: the job clones the repo with plain `git` and runs Python standard library only.
- No API key is stored. The Claude Console federation rule only accepts identity tokens from this repo's `main` branch, and maps them to a dedicated workspace with a $10 monthly limit. The rule, organization and workspace IDs are repository variables (not secrets).
- News text is untrusted, and prompt injection is handled in layers:
  - The model has no tools and must answer in a fixed JSON format. Anything that doesn't validate is dropped, story by story.
  - News text reaches the model as JSON with `<` and `>` encoded, so it can't break out of its block. Items that address an AI ("ignore previous instructions", "system prompt:") are sent with their title only.
  - The model returns item ids instead of links. Ids must exist in today's items and can back one story only. Links come only from the fetched feeds, and a feed's links must stay on its own site (or the hosts in its `link_hosts`).
  - A story must share words with the items it cites. Stories with meta-talk, promotion or "visit this site" are dropped and logged.
  - All text is cut to fixed lengths and stripped of markup, angle brackets and URLs. The page shows it as plain text under a strict Content Security Policy, and `feed.xml` escapes it so feed readers show it as text too.
  - Preview images are fetched over https only, redirects included, and never from IP addresses or local hosts.
  - What's left: injected text can still slant the wording of a summary. The rules above keep that rare, logged and link-free.
- Force-pushes to `main` are blocked by a ruleset, so a malicious commit can't be erased from history.
- The job clones without a token; the write token is used only for the final push, so it is never on disk while feeds are parsed. Feeds and pages are fetched over https only, redirects included.

## Editing sources

Add or remove entries in `sources.json`. Types: `rss` (any RSS/Atom feed, `https` only; article links must be on the feed's own site, so list other hosts in `link_hosts`, e.g. `["bbc.co.uk", "bbc.com"]`), `hn` (Hacker News front page, optional `min_points` and `keywords`), `github_radar`. Each section has a `stories` limit and a `cadence` of `daily` or `weekly`.
