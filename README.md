# Data Room — a Claude Code & Codex skill for M&A and fundraising data rooms

> **Status: in development.** The skill content is not published yet.

Turn the pile of documents a raise or a sale actually requires — metrics, cap table, contracts,
customer proof — into **one live, tracked index page** you send as a single link.

Built for founders and operators who are mid-raise and do not want to spend a weekend
formatting a folder tree, and who want to know whether the investor on the other end
actually opened it.

## What it will do

- Take the documents and numbers you already have and assemble a clean, navigable
  **data room index page** — sections, descriptions, and links, not a naked file dump.
- Structure it the way diligence actually runs: the index mirrors what an investor asks
  for in order, so nobody emails you asking where the cap table is.
- Publish it to a live URL you control, so updating a number does not mean re-sending
  a new attachment to twelve people.
- Report back **view analytics**, so "did they look at it?" has an answer.
- Keep the link unlisted (hard-to-guess), with a clear-eyed explanation of what that
  does and does not protect.

## Who it's for

- Founders running a seed/Series A process who need an investor-ready room fast
- Operators in an M&A or due-diligence process assembling a diligence index
- Anyone who has been asked for "a data room" and does not want to buy a VDR seat

## Install

```bash
/plugin marketplace add dashaworks/data-room-skill
```

## How it works

Publishes through the **[ReportRoom](https://reportroom.io) MCP server** — the agent fetches
the design system, authors the page, lints it, and publishes to a live URL with analytics
attached. ReportRoom is a hosted service; the skill provisions a free account in-conversation
on first use, and published pages carry a small "Published with ReportRoom" footer credit.

## Related skills

- [report-skills](https://github.com/dashaworks/report-skills) — the general bundle:
  research reports, recurring client reports, tracked proposals, decks, and a design pass
- [seo-client-report-skill](https://github.com/dashaworks/seo-client-report-skill) — monthly SEO client reporting
- [share-as-link-skill](https://github.com/dashaworks/share-as-link-skill) — any AI output → a live URL

## License

MIT — see [LICENSE](LICENSE).
