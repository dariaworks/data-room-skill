# Data Room — a Claude Code & Codex skill for M&A and fundraising data rooms

> **Status: new.** Freshly published and not yet exercised end-to-end against a live Business-plan account — feedback and issues welcome.

Assemble a real data room from your agent session — documents, access control, identified
viewers — and then find out **who actually read what**.

Not a folder of links with a hopeful "please don't share this." A room with a passcode or an
invite list, an NDA, an expiry date, and per-viewer engagement you can act on.

## What it does

- **Assemble the room** from documents you publish in the same session — cap table, metrics,
  contracts, customer proof — in the order diligence actually runs, so nobody emails you
  asking where the cap table is.
- **Gate it properly.** Choose how viewers get in: a magic-link by email, a shared passcode,
  or a strict allowlist. Add an NDA they accept before entry and an expiry date. (Watermarking
  and download control are on the roadmap — configurable today but not yet enforced.)
- **Invite named viewers** one email at a time, and revoke any of them instantly — revocation
  ends their live sessions, not just future ones.
- **Report per-viewer engagement**: for each identified viewer and each document, opens and
  dwell time. "The lead spent nine minutes on pricing and never opened the deck" is a
  follow-up plan, not a vanity metric.
- **Keep your documents standalone.** Adding a document to a room never unpublishes or moves
  it — it stays a first-class page you can share separately.

## Who it's for

- Founders running a seed/Series A process who need an investor-ready room fast
- Operators in an M&A or due-diligence process assembling a diligence index
- Anyone sending sensitive material who needs to answer "who saw this, and what did they read?"

## Requirements

Data rooms are a **Business-plan feature** of [ReportRoom](https://reportroom.io), and the
account creating them must be an org owner or admin. Limits: 10 live rooms per org, 200 viewers
per room. If you need publishing without the access-control layer, the free tier and the
[report-skills](https://github.com/dashaworks/report-skills) bundle cover that.

## Install

```bash
/plugin marketplace add dashaworks/data-room-skill
```

## How it works

Runs on the **[ReportRoom](https://reportroom.io) MCP server**: publish the documents, create
the room, set access, grant viewers, then read engagement back. Invite links are issued once
and are not emailed for you — the skill hands you the link to send, so nothing goes to an
investor without your say-so. Published pages carry a small "Published with ReportRoom"
footer credit.

## Related skills

- [report-skills](https://github.com/dashaworks/report-skills) — the general bundle:
  research reports, recurring client reports, tracked proposals, decks, and a design pass
- [seo-client-report-skill](https://github.com/dashaworks/seo-client-report-skill) — monthly SEO client reporting
- [share-as-link-skill](https://github.com/dashaworks/share-as-link-skill) — any AI output → a live URL

## License

MIT — see [LICENSE](LICENSE).
