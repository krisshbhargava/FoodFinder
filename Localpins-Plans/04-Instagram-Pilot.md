# 04 | Instagram pilot runbook

**Question:** Of 20 representative shares, how often can we preserve a useful reference and identify a branch from the evidence we receive?

## Track A · Account setup

- [ ] Create a dedicated professional account and keep the personal account as sender.
- [ ] In [Meta for Developers](https://developers.facebook.com/), create an app and configure Instagram with Instagram Login. Confirm current development roles, tester invitations and message access settings.
- [ ] Check the app’s current requirements for instagram_business_basic and instagram_business_manage_messages. Record the actual API version and granted scopes. Keep secrets outside source control.
- [ ] Connect the receiving account. Register the public HTTPS callback and verification token. Subscribe to messages in the dashboard and verify the account subscription separately, checking subscribed_apps where applicable.
- [ ] Send a real text DM from an authorized tester. A dashboard sample alone does not establish delivery. Recheck roles, access and subscriptions if nothing arrives.

## Track B · Receiver

1. Implement GET /health and GET /webhooks/instagram. For a valid subscription request, check mode and verification token and return the challenge. Reject mismatches.
2. For POST /webhooks/instagram, authenticate the unmodified request body using the app secret and X-Hub-Signature-256. Compare with a constant-time library function. Reject failed checks before storage.
3. Split batches. Ignore outbound echoes and filter unexpected receivers and senders. Store minimal permitted event data. Handle unknown attachment types explicitly.
4. Commit the event and durable processing job together, then return HTTP 200 promptly. If storage fails, return a retryable error. Acknowledge valid duplicate deliveries without duplicating work.
5. A worker records content and personal interest, then schedules enrichment. Keep slow model calls outside the request. Use a temporary HTTPS tunnel during development and close it after testing.

## Pilot procedure

Use [07-Pilot.csv](07-Pilot.csv). Send four detailed-caption Reels, four video-only Reels, three roundups, three promotions, two carousels, two image posts, one deliberate repeat and one unavailable case. Use a controlled fixture for the unavailable case if needed and label it separately from live traffic.

- Before each send, log the expected branch or reason to abstain. Add a short note to one share to see how it arrives.
- Record actual attachment type, stable ID, link, title, full caption, creator, publication date, media and audio availability, tagged accounts, location and accompanying note. Use yes, no or unknown. A URL alone does not establish usable video.
- Check ig_reel, ig_post and any legacy or unknown shapes empirically. Keep only redacted fixtures. Record latency from send to durable storage.
- Replay a captured, sanitized event internally. Confirm the event, save and job counts stay unchanged. Then resend the same Reel intentionally. Expect one content identity and a distinct interaction.
- Record whether a human could identify the branch from the received data alone. Keep research-assisted answers separate.

## Decision after 20 cases

| Finding | Next investment |
|---|---|
| Captions identify most branches | Start with inexpensive text extraction and measure errors. |
| Video adds branch evidence consistently | Test authorized audio transcription and selected frames on video-only cases. |
| Most items contain links alone | Prioritize menu and newsletter matching plus a one-line user note. |
| Delivery gaps dominate | Fix access or webhook configuration before evaluating extraction. |

Report the actual numerator and denominator by case type. Separate unavailable content from transport failure. Do not generalize a small, deliberately mixed pilot to all Instagram traffic.

## Implementation references

Recheck current behavior before deployment. See [Meta webhook setup](https://developers.facebook.com/docs/graph-api/webhooks/getting-started), [Instagram messaging changes](https://developers.secure.facebook.com/documentation/business-messaging/instagram-messaging/changelog/) and [Meta’s Instagram API collection](https://www.postman.com/meta/instagram/collection/6yqw8pt/instagram-api).
