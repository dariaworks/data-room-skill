# Data Room — a Claude Code & Codex skill for M&A and fundraising data rooms

> **Status: in development.** The skill content is not published yet. This repo reserves the
> home for it; the canonical bundle lives at [report-skills](https://github.com/dashaworks/report-skills).

Turn the pile of documents a raise or a sale actually requires — metrics, cap table, contracts,
customer proof — into **one live, tracked index page** you send as a single link.

Built for founders and operators who are mid-raise and do not want to spend a weekend
formatting a folder tree, and who want to know whether the investor on the other end
actually opened it.

## What it will do

- Take the documents and numbers you already have and assemble a clean, navigable
  **data room index page** — sections, descriptions, and links, not a naked file dump.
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

Part of the [report-skills](https://github.com/dashaworks/report-skills) family. Once published:

```bash
/plugin marketplace add dashaworks/data-room-skill
```

Want every report and deck skill instead of just this one?
Install the bundle: [`dashaworks/report-skills`](https://github.com/dashaworks/report-skills).

## How it works

Publishes through the **ReportRoom MCP server** — the agent fetches the design system,
authors the page, lints it, and publishes to a live URL with analytics attached.
See [reportroom.io](https://reportroom.io).

## License

MIT — see [LICENSE](LICENSE).
