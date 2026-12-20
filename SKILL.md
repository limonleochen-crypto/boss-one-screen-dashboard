---
name: boss-one-screen-dashboard
description: Free template pack — a one-screen dashboard a busy owner actually reads on their phone. Big result numbers, blockers in red at the top, almost no prose. Design rules, a card spec, and a copy-paste template.
version: 1.0.0
license: MIT (see LICENSE)
---

# Boss One-Screen Dashboard (Free Edition)

## The failure this fixes

Team dashboards fill up with progress narration: who did what, what's
being worked on, paragraphs of status. The owner opens it, can't find the
three things they need — *is anything waiting on me, are we okay, did the
numbers move* — and goes back to asking people in chat. A dashboard the
owner has to interrogate is a failed dashboard.

This free pack is the narrow, opinionated version of a fuller dashboard
design method: **one screen, result numbers, blockers first.**

## The rules

1. **5-second rule.** Within 5 seconds of opening, the reader must see:
   anything waiting on them (red), overall health (green/yellow/red), and
   whether the money/result numbers moved (big digits). If they can't,
   the design failed — not the reader.
2. **One card, one big number.** Each card answers one question. The
   number is the largest thing on the card (think ≥40px — Markdown can't
   set font sizes, so apply this in whatever renders the board: HTML,
   slides, or a dashboard tool). Label ≤6 words.
   One small line under it: a comparison or a status. Nothing else.
3. **Abnormal first.** Blockers go top-left with a red frame. Normal
   things recede; stuck things shout. Never let green bury red.
4. **Colour is meaning.** Green = fine · Yellow = attention / waiting on
   someone external · Red = blocked / waiting on the owner. Always pair
   colour with a word or shape — colour alone excludes colour-blind
   readers.
5. **Draw it, don't write it.** Completion → ring or gauge bar. Change →
   mini trend (only with ≥6 data points — don't fake a trend from two).
   Mix → donut. Funnel → funnel. Sentences are for the detail layer,
   never the first screen.
6. **Phone first.** The owner reads on a phone: 4–6 cards on the first
   screen, two-column grid, single scroll. Desktop is the same screen,
   bigger — not a different dashboard.

## The one-screen structure

First screen, in this order — blockers first, always:

| Slot | Content |
|---|---|
| **Blockers** | What's stuck, grouped by *who it's waiting on* — red frame, top of the screen |
| **Today's results** | The day's outcome numbers (done / sold / asked / earned) — results, not activity; each number with its source and date |
| **Waiting on the owner** | Only items needing the owner's own action or decision — nothing else earns this slot |
| **Lines at a glance** | One row per workstream: status light **with a word** (🟢 OK / 🟡 Attention / 🔴 Blocked) + one result number with source and date |

Everything else — department narration, approved wording, history —
lives folded in a detail layer below. Narration has no data source and
goes stale silently; **never let narration impersonate a result.**

## Data discipline (short version)

- Every number carries its source and date (small print in the card
  corner or footer). No source → write "not measured yet", never an
  estimate wearing a suit.
- Test/sandbox figures are labelled as such, on the card.
- Numbers get a sanity check before they go up (denominator, sample,
  same-record pairing) — a wrong big number is worse than a missing one.

## Operations discipline (the part everyone skips)

- **Update when it happens**, not on a schedule: whoever finishes
  something updates the board in the same motion. Scheduled refreshes are
  a safety net, not the mechanism.
- A refresh that ends with "check assigned" is not a refresh. A refresh
  reads the source → diffs against the board → writes the change → **reads
  back and verifies the timestamp moved**. If verification fails, it
  reports failure — loudly.
- Silent stalls must alarm: if the update log stops growing, someone
  hears about it the same day.

## Template

`dashboard-template.md` in this pack is a fill-in skeleton implementing
the structure above — copy it, rename the cards, wire your numbers in.

---

*Free edition. The full method adds multi-board governance, refresh
watchdogs and per-team operating cadences. Current tools from the same
workshop — and how to reach us about the full method — are listed at
[superlistskills.gumroad.com](https://superlistskills.gumroad.com).*
