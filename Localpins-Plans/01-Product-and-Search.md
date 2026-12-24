# 01 | Product and search

**Product promise.** Save a recommendation in the moment. Later, retrieve it alongside current evidence about price, location and availability. Begin with Atlanta restaurants and reuse the same pipeline for San Francisco and travel.

## Three everyday workflows

1. **Save.** Send the bot a Reel or post with an optional note. Preserve the original link, creator, reason for interest and each identifiable branch. Acknowledge receipt separately from identification.
2. **Discover.** Monitor selected creators, menus and newsletters. Bring forward openings, pop-ups and discounts, especially offers at saved places. Keep a visible distinction between a save and an independent discovery.
3. **Decide.** Search by text or map. Show the matching dish, price, restrictions, evidence date and original post. Collect visited, favorite, rating and dismiss actions.

## What “cheap dinner” should mean

The prototype defaults to $20 or less per listed item in USD, before taxes and tips. “Under $20” excludes $20. Make the default configurable by city and meal. For a total group budget, ask for party size and what to include. Unknown prices cannot satisfy hard limits.

**Fictional example.** A saved Reel reports $12 for a tofu bowl. A newer menu shows $16. A newsletter lists a $13 Wednesday chicken dinner elsewhere. On an eligible Wednesday, “cheap dinner” returns the saved $16 bowl first, then the $13 discovery. “Dinner under $15” returns only the chicken. The result cites the menu for price and the Reel for personal interest. A lunch promotion never fills a dinner query.

## Query execution

| Step | Rule |
|---|---|
| Interpret | Parse meal, budget, date, location, saved status and preferences into a validated query. Ask for missing context when it affects eligibility. |
| Filter | Enforce currency, amount, branch, time window and explicit exclusions in code. Unknown eligibility stays outside confirmed matches. |
| Retrieve | Use full text for names and dishes, PostGIS for geographic candidates and later embeddings for atmosphere. Verify walking time with a route before promising a 15-minute walk. |
| Rank | Start with personal saves, then lower price. Later test evidence freshness, creator reliability, distance and past ratings. Keep hard filters intact. |
| Explain | Return the evidence link, observation date, restrictions and reason for ranking. If nothing qualifies, offer to relax one constraint. |

Use “no beef” as a configurable personal preference and “vegetarian options for parents” as a separate group context. Require dish-level evidence for dietary constraints. Let users inspect and correct inferred preferences.

## Product surfaces and expansion

- **Map and My Places.** Filter by neighborhood, distance, price, open status, saved, visited and active deals. Each branch has one pin with links to all relevant content.
- **Today, Deals and News.** Show local updates, new openings, closures, special menus and expiring offers. Use opt-in email or push for proactive alerts. Suppress duplicate announcements.
- **Event planning.** Add concerts, markets, sports, community gatherings and pop-ups. Store venue, occurrence, timezone, availability, cost and cancellation evidence. For “Saturday afternoon under $50,” combine eligible stops with travel buffers, opening hours and total price. Flag unknown fees before proposing a complete itinerary.
