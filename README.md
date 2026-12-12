<p align="center">
  <img src=".github/social-preview.png" alt="Data Room — a virtual data room skill for Claude Code and Codex: M&A and fundraising due diligence data rooms with per-viewer analytics, via the ReportRoom MCP" width="900" />
</p>

# Data Room — a virtual data room skill for Claude Code & Codex (fundraising and M&A)

> **Status: new.** Freshly published and not yet exercised end-to-end against a live Business-plan account — feedback and issues welcome.

**data-room-skill** is a bundle of three skills for Claude Code and Codex that operate an
**M&A data room** or a **due diligence data room** for investors from an agent session:
publishing the documents and setting the gate, managing viewers, and reading per-viewer
engagement data (who opened which documents). It is a data room for startups raising a
round, operated from the agent session rather than a VDR dashboard.

| Skill | What it does | Say things like |
|---|---|---|
| **data-room** | Publish documents and assemble them into an access-gated room (email/passcode/allowlist, NDA, expiry) | "set up the investor data room", "diligence room for the buyer" |
| **room-access** | Grant viewers (single-use invite links), revoke instantly, rotate passcodes, update NDA/expiry | "invite a.chen to the room", "revoke their access", "rotate the passcode" |
| **room-engagement** | Per-viewer, per-document opens and dwell time, translated into deal follow-ups | "did they look at the data room?", "who opened the financials?" |

A room is access-gated rather than an open folder of links: it can require a passcode or an
invite list, present an NDA before entry, expire on a set date, and record per-viewer
engagement.

## What is a data room for investors?

A data room for investors is an access-controlled set of company documents — metrics,
financials, cap table, customer proof, legal — shared at one URL during a fundraise or
acquisition. Unlike a shared folder link, it identifies each viewer, can require an NDA
before entry, and records which documents each investor opened and how long they spent.
This engagement data indicates which investors are actively reviewing materials, and is
typically the earliest measurable signal in a process.

## What should be in a fundraising data room?

A standard ordering, matching the sequence in which diligence typically proceeds:

1. **Company overview** — the one-pager or memo; the narrative
2. **Metrics / KPIs** — growth, retention, unit economics
3. **Financials** — P&L, burn, runway, projections
4. **Cap table** — current ownership and option pool
5. **Customer proof** — case studies, references, key contracts
6. **Legal** — incorporation docs, IP assignments, material agreements

This skill assembles a seed/Series A room in that order. For an M&A data room, the same
structure applies with a larger legal/contracts section and a diligence index at the front.

## What it does

- **Assemble the room** from documents published in the same session — cap table, metrics,
  contracts, customer proof — in the order listed above.
- **Set access control.** Viewer entry can be gated by a magic-link sent by email, a shared
  passcode, or a strict allowlist. A room can also require NDA acceptance before entry and
  carry an expiry date. (Watermarking and download control are on the roadmap — configurable
  today but not yet enforced.)
- **Invite named viewers** one email at a time, and revoke any of them instantly — revocation
  ends their live sessions, not just future ones.
- **Report per-viewer engagement**: for each identified viewer and each document, opens and
  dwell time — for example, which documents a lead investor opened and how long they spent
  on each.
- **Keep documents standalone.** Adding a document to a room never unpublishes or moves
  it — it remains a first-class page that can be shared separately.

## How is this different from DocSend or a traditional VDR?

The difference is who does the assembly. In DocSend or a traditional virtual data room
(iDeals, Datasite, Intralinks) you upload files into a dashboard and configure permissions by
hand. Here, the agent that produced the documents also builds the room, gates it, and reads
the analytics back — in one session, without an admin console. The trade-off is scope: access
is room-level (there are no per-document permissions — separating access requires two rooms),
and watermarking/download control are not enforced yet. Workflows that require those today
need a traditional VDR.

|  | This skill + [ReportRoom](https://reportroom.io) | Traditional VDR (iDeals, Datasite…) | DocSend |
|---|---|---|---|
| Built for | Startup fundraising, lightweight M&A due diligence | Enterprise M&A, regulated deals | Sending decks and files |
| Room assembly | The AI agent, in the session that made the documents | Manual upload + admin console | Manual upload ("Spaces") |
| Access modes | Email magic link, passcode, allowlist, public | Per-user / per-folder permissions | Email verification, passcode |
| NDA gate | Click-through before entry, acceptance recorded | Yes | On higher tiers |
| Expiry and revoke | Expiry date (link returns a 410); instant revoke ends live sessions | Yes | Link deactivation |
| Analytics | Per-viewer, per-document opens + dwell time | Full audit trail | Page-by-page time on decks |
| Watermark / download control | **Not enforced yet** — configurable, roadmap | Yes | Yes |
| Per-document permissions | No — room-level only | Yes | Per-link |
| Pricing | $59/mo flat (Business plan); 10 rooms, 200 viewers/room | Typically quote-based | Per-user subscription; data rooms on higher tiers |

## Who it's for

- Founders running a seed/Series A process who need an investor data room
- Operators in an M&A or due-diligence process assembling a diligence index
- Anyone sharing sensitive material who needs a record of which viewers read which documents

## Virtual data room pricing and requirements

Traditional virtual data room pricing is typically quote-based. ReportRoom's pricing is flat:
data rooms are a **Business-plan feature** of [ReportRoom](https://reportroom.io) at
**$59/mo**, and the account creating them must be an org owner or admin. Limits: 10 live
rooms per org, 200 viewers per room. For publishing without the access-control layer, the
free tier and the [report-skills](https://github.com/dariaworks/report-skills) bundle cover
that case.

## Install

```bash
/plugin marketplace add dariaworks/data-room-skill
```

## How it works

Runs on the **[ReportRoom](https://reportroom.io) MCP server**: publish the documents, create
the room, set access, grant viewers, then read engagement back. Invite links are issued once
and are not emailed automatically — the skill returns the link for the user to send, so the
user controls when a link reaches an investor. Rooms are served `noindex`, so a data room
does not appear in search results; regular published documents are public, indexable pages.
Published pages carry a small "Published with ReportRoom" footer credit.

## Related skills

- [report-skills](https://github.com/dariaworks/report-skills) — the AI report generator
  bundle: research reports, recurring client reports, tracked proposals, decks, and a design pass
- [seo-client-report-skill](https://github.com/dariaworks/seo-client-report-skill) — monthly
  SEO client reports with live, shareable URLs
- [share-as-link-skill](https://github.com/dariaworks/share-as-link-skill) — publish any AI
  output as a live shareable link
- [ReportRoom](https://reportroom.io) — the publishing platform underneath: publish and
  track documents from Claude Code, Codex, or any MCP client

## License

MIT — see [LICENSE](LICENSE).
