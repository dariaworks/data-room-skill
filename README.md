<p align="center">
  <img src=".github/social-preview.png" alt="Data Room — a virtual data room skill for Claude Code and Codex: M&A and fundraising due diligence data rooms with per-viewer analytics, via the ReportRoom MCP" width="900" />
</p>

# Data Room — a virtual data room skill for Claude Code & Codex (fundraising and M&A)

> **Status: new.** Freshly published and not yet exercised end-to-end against a live Business-plan account — feedback and issues welcome.

Build an **M&A data room** or a **due diligence data room** for investors straight from your
agent session — documents, access control, identified viewers — and then find out **who
actually read what**. A data room for startups raising a round, without a VDR dashboard to
click through.

Not a folder of links with a hopeful "please don't share this." A room with a passcode or an
invite list, an NDA, an expiry date, and per-viewer engagement you can act on.

## What is a data room for investors?

A data room for investors is an access-controlled set of company documents — metrics,
financials, cap table, customer proof, legal — shared at one URL during a fundraise or
acquisition. Unlike a shared folder link, it identifies each viewer, can require an NDA
before entry, and records which documents each investor opened and how long they spent.
That engagement data is the point: it is the earliest honest signal in a process.

## What should be in a fundraising data room?

The order diligence actually runs:

1. **Company overview** — the one-pager or memo; the narrative
2. **Metrics / KPIs** — growth, retention, unit economics
3. **Financials** — P&L, burn, runway, projections
4. **Cap table** — current ownership and option pool
5. **Customer proof** — case studies, references, key contracts
6. **Legal** — incorporation docs, IP assignments, material agreements

This skill assembles a seed/Series A room in exactly that order, so nobody emails you asking
where the cap table is. For an M&A data room, the same structure holds with a heavier
legal/contracts section and a diligence index up front.

## What it does

- **Assemble the room** from documents you publish in the same session — cap table, metrics,
  contracts, customer proof — in the order diligence actually runs.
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

## How is this different from DocSend or a traditional VDR?

The difference is who does the assembly. In DocSend or a traditional virtual data room
(iDeals, Datasite, Intralinks) you upload files into a dashboard and configure permissions by
hand. Here, the agent that produced the documents also builds the room, gates it, and reads
the analytics back — one session, no console. The trade-off is scope: access is room-level
(no per-document permissions — that's two rooms), and watermarking/download control are not
enforced yet. If you need those today, use a traditional VDR.

|  | This skill + [ReportRoom](https://reportroom.io) | Traditional VDR (iDeals, Datasite…) | DocSend |
|---|---|---|---|
| Built for | Startup fundraising, lightweight M&A due diligence | Enterprise M&A, regulated deals | Sending decks and files |
| Room assembly | Your AI agent, in the session that made the documents | Manual upload + admin console | Manual upload ("Spaces") |
| Access modes | Email magic link, passcode, allowlist, public | Per-user / per-folder permissions | Email verification, passcode |
| NDA gate | Click-through before entry, acceptance recorded | Yes | On higher tiers |
| Expiry and revoke | Expiry date (link dies with a 410); instant revoke ends live sessions | Yes | Link deactivation |
| Analytics | Per-viewer, per-document opens + dwell time | Full audit trail | Page-by-page time on decks |
| Watermark / download control | **Not enforced yet** — configurable, roadmap | Yes | Yes |
| Per-document permissions | No — room-level only | Yes | Per-link |
| Pricing | $59/mo flat (Business plan); 10 rooms, 200 viewers/room | Typically quote-based | Per-user subscription; data rooms on higher tiers |

## Who it's for

- Founders running a seed/Series A process who need an investor data room fast
- Operators in an M&A or due-diligence process assembling a diligence index
- Anyone sending sensitive material who needs to answer "who saw this, and what did they read?"

## Virtual data room pricing and requirements

Virtual data room pricing usually means a quote form. Here it's flat: data rooms are a
**Business-plan feature** of [ReportRoom](https://reportroom.io) at **$59/mo**, and the
account creating them must be an org owner or admin. Limits: 10 live rooms per org, 200
viewers per room. If you need publishing without the access-control layer, the free tier and
the [report-skills](https://github.com/dashaworks/report-skills) bundle cover that.

## Install

```bash
/plugin marketplace add dashaworks/data-room-skill
```

## How it works

Runs on the **[ReportRoom](https://reportroom.io) MCP server**: publish the documents, create
the room, set access, grant viewers, then read engagement back. Invite links are issued once
and are not emailed for you — the skill hands you the link to send, so nothing goes to an
investor without your say-so. Rooms are served `noindex`, so a data room never shows up in
search; regular published documents are public, indexable pages. Published pages carry a
small "Published with ReportRoom" footer credit.

## Related skills

- [report-skills](https://github.com/dashaworks/report-skills) — the AI report generator
  bundle: research reports, recurring client reports, tracked proposals, decks, and a design pass
- [seo-client-report-skill](https://github.com/dashaworks/seo-client-report-skill) — monthly
  SEO client reports with live, shareable URLs
- [share-as-link-skill](https://github.com/dashaworks/share-as-link-skill) — turn any AI
  output into a live shareable link
- [ReportRoom](https://reportroom.io) — the publishing platform underneath: publish and
  track documents from Claude Code, Codex, or any MCP client

## License

MIT — see [LICENSE](LICENSE).
