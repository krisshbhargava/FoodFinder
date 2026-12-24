# 03 | Acquisition plan

Run two paths into the same content store. Personal discovery records an explicit save. Automated discovery contributes evidence without creating a personal endorsement. A match between the two can trigger an alert later.

## Collection priorities

| Priority | Input | Proposed method and cadence |
|---|---|---|
| P0 | Shared Instagram Reels, posts and notes | Incoming messaging webhook, on receipt |
| P0 | Historical saves | One-time JSON import from a personal export |
| P1 | Restaurants and food creators | Test eligible public professional accounts via Business Discovery every 6 hours where permitted |
| P1 | Restaurant menus and specials | Daily checks of permitted public pages |
| P1 | Newsletters | Dedicated opt-in email inbox, on receipt |
| P1 | Local news | Published RSS feeds or permitted pages every 6 hours |
| P2 | Reddit and community sources | Approved API or feed every 6 hours |
| P2 | TikTok, Stories and events | Shared references or supported integrations, daily for event feeds |

Intervals are planning defaults. Check access, retention rules, quotas and publisher preferences before enabling each connector. The messaging pilot does not establish access to other accounts’ media. Do not assume a bot can read personal feeds or saves automatically.

## Atlanta source registry

Use [08-Sources.csv](08-Sources.csv). Allocate 15 food creators, 30 individual restaurants, 5 restaurant groups, 10 neighborhood accounts, 5 publications, 5 newsletters and 5 community sources. These are recruitment targets. Start with one menu, one newsletter and one publication in the same area as the Reel sample.

1. Fill in source identity, URL or handle, geography, topic and proposed method. Verify the publisher and record access status.
2. Run one collection manually. Compare the normalized output against the original. Mark the source enabled only after a successful test.
3. Save the cursor after the batch commits. Use conditional requests where supported. Hash relevant page content to avoid treating ad changes as new menus.
4. Review weekly by useful unique claims, corrections, failures and cost. Slow down low-yield sources and prioritize firsthand evidence about saved places.

## Historical import

Request only saved posts in JSON where available. Keep the export private. Inspect a small sample before assuming field names. Normalize stable links and timestamps, record an import batch ID and preserve each personal save even when the post is inaccessible. Never substitute the save date for publication time. Perform a dry run with counts for new, matched, invalid and unresolved records. Import twice and verify stable totals.

## Connector-specific behavior

- **Email.** Use a dedicated mailbox, deduplicate by message ID, remove unsubscribe tokens and tracking links, and retain only relevant offer text and publication context.
- **News.** Retain publisher, attribution, stable URL and permitted excerpts. Treat a roundup as one source with multiple possible claims.
- **Menus.** Track branch, currency, portions and meal periods. A page change triggers review of affected claims. A missing page alone does not prove closure.
- **Social.** Record native identifiers and authorized evidence. When only a title or link arrives, queue manual review or separately attributed public research. Do not invent missing descriptions or dates.

## First cross-source demonstration

Share a restaurant Reel, then import a dated menu for that branch. Confirm one place, two evidence records and one personal save. Change the menu price and re-run “dinner under $15.” A newer $16 regular price must remove the old $12 match. Preserve both versions so the decision is explainable.
