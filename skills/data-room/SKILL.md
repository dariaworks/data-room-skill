---
name: data-room
description: Build and run a fundraising or M&A data room — assemble published documents into one access-controlled room, gate it with email/passcode/allowlist plus NDA and expiry, invite named viewers, and read per-viewer engagement back to drive follow-ups. Use when the user says "data room", "virtual data room", "VDR", "diligence", "send this to investors", "share with the buyer", or asks "who opened it / what did they read". Requires a ReportRoom Business plan. Not for a single shareable report (use report-publisher) or a one-off tracked proposal (use proposal-tracker).
---

# Data Room

A data room is a named, access-controlled bundle of documents at one URL, shared with
**identified** external viewers — investors, buyers, clients. The point is not storage. The
point is that afterwards you know who read what, and can act on it.

The whole loop runs through the ReportRoom MCP: you assemble the room, gate it, grant named
viewers, then read engagement back.

## When to use

- Fundraising: a seed/Series A room for investors
- M&A or due diligence: a diligence index for a buyer or their advisors
- Any sensitive send where "who exactly saw this, and what did they open?" matters
- The user asks about engagement on an existing room ("did they look at it?") → go straight
  to `get_room_analytics`

## Before anything: check the gate

Call `account_status`. Data rooms require:

- the **Business plan** (not Free, Pro, or Team), and
- the caller to be the org **owner or an admin**.

If either is missing, say so plainly and offer the alternative — publishing the documents
normally, or a tracked proposal — rather than retrying. Never imply a room exists when the
entitlement check failed. Limits: **10 live rooms per org, 200 viewers per room.**

## Steps

1. **Agree the contents first.** List what goes in the room before publishing anything.
   For a raise that is usually: company overview → metrics/KPIs → financials → cap table →
   customer proof → legal/incorporation. Ask what is missing rather than inventing sections.
2. **Publish each document.** Room documents are ordinary published documents: fetch
   `get_design_system`, author self-contained HTML, run `lint_document`, then `publish`.
   Collect each returned `document_id`. Documents stay first-class — being in a room never
   changes or unpublishes their standalone URL.
3. **Create the room.** `create_data_room` with a name, an optional slug, and the access
   mode. It lives at `<handle>.reportroom.io/room/<slug>`.
4. **Add documents in diligence order.** `add_documents_to_room` with `document_ids` in
   display order. This **replaces the whole set** — always send the complete ordered list,
   never a delta.
5. **Set the deal controls.** Via `create_data_room` settings or `set_room_access` later:
   `nda_text` (click-through, recorded before entry) and `expires_at` — both fully enforced.
   `allow_download` and `watermark` can also be set, but are **not enforced yet** (Phase 2),
   so don't rely on or advertise them.
6. **Approval gate.** Before granting a single viewer, show the user: room name and URL, the
   ordered document list, the access mode, and every deal control that is set. Granting
   access to an investor is not undoable in the social sense — they saw it.
7. **Grant viewers.** `grant_room_access` per email. It returns a single-use invite link
   **once**, and ReportRoom does **not** send it. Hand the link to the user to deliver.
   Re-granting the same email reissues a fresh link.
8. **Read engagement and act.** `get_room_analytics` returns per-viewer, per-document opens,
   event counts, and dwell. Translate it into a next action — "they spent nine minutes on
   pricing and never opened the deck" is a follow-up plan. `list_room_viewers` shows the
   roster with verification, NDA, and revocation state.
9. **Revoke when the process ends.** `revoke_room_access` instantly kills that viewer's live
   sessions. Confirm with the user first — it takes effect immediately.

## Choosing the access mode

| Mode | Who gets in | Use when |
|---|---|---|
| `email` (default) | Anyone who can receive mail at the address they enter — magic link | Broad investor outreach where you want identity, not a wall |
| `passcode` | Anyone with the shared passcode | A banker-run process where one code circulates |
| `allowlist` | Only emails you granted in advance | Named diligence — the tightest option |
| `public` | Anyone with the link (still recorded anonymously) | Rarely right for a data room; say so if asked |

Rooms are served `noindex` and private-cached, so they will not turn up in search.

## Hard rules

- **Access is room-level, not per-document.** Every granted viewer sees every document in
  the room. If two investors should see different things, that is **two rooms** — never
  imply per-document permissions exist.
- **`watermark` and `allow_download` are not enforced yet (Phase 2).** They can be set, but
  today they have **no effect** at serve time — no overlay, no download block. Never tell a
  user their documents are watermarked, download-restricted, or protected from copying; say
  only what's live (passcode/allowlist/NDA/expiry/revoke).
- **Never fabricate or estimate diligence material.** Metrics, financials, and cap-table
  figures go in exactly as the user supplies them. If a number is missing, ask — a padded
  number in a data room is a misrepresentation to an investor, not a formatting choice.
- **Scan every document before it goes in.** Room documents are published pages. Check for
  secrets, keys, unredacted personal data, and third-party confidential material, and stop
  and ask if you find any.
- **Never email an investor or buyer on the user's behalf** unless they explicitly ask.
  Hand over the invite link; they decide how it gets sent.
- Invite links are unrecoverable once shown. If the user loses one, re-grant that email —
  do not claim it can be retrieved.
- While a document is in a live room, its own standalone URL is gated too — opening it
  directly hits the room gate, so the room can't be bypassed. Don't tell users to "publish
  unlisted" (that isn't an option on a normal account): a published document is public by
  default, and it's the room membership that provides the privacy while the room is live.
