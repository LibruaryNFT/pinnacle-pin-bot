# RESUME: pinnacle-pin-bot

## What this is
Bot that posts Disney Pinnacle sales over $150 to @PinnaclePinBot on X. Runs on vps1 from `/opt/pinnacle-pin-bot`.

## Open: X account lock (first seen 2026-12-24)
Posting returned `403 Your account is temporarily locked` from 2026-12-24 15:33 UTC. State at 2027-01-01 18:25 UTC: unlocked, one post went out at 2026-12-31 22:30:08, no sale over the threshold since. On 12-30 the second post after an unlock was the one that relocked, so the next post is the test.

### Measured (2026-12-31, UTC)
- 2026-12-26 04:00:44: startup `v2.me()` succeeded while locked (post failures on 12-25 22:14 and 12-27 04:34 either side).
- Posting failed at 15:50:30. Image upload with the same keys succeeded at 15:50:30 (0.2 s earlier).
- Read calls with the bot's keys at 16:04 all returned 200: `GET /2/users/me`, `account/verify_credentials`, `account/settings`. `suspended: false`, `needs_phone_verification: false`, access level `read-write`.
- So the lock blocks posting only. A read call or an image upload cannot detect it (issue 178 closed on this).
- Dec 30: unlock, one post at 21:34:24, relocked by the next attempt at 21:53:32.
- Bio at the time: "$150 and above, subject to change / Community-created and open-sourced". It does not say bot or name an operator.
- No X email about the lock in the veerman Gmail inbox (search finds 201 older X emails, newest 2025-08-23, none near the bot's 2025-04-03 signup). The bot's email is another inbox; not identified.

### What X's own pages say
- Liveness checks (help.x.com/en/using-x/liveness-checks, launched about October 2026): accounts flagged for "unusual or automated-looking activity" cannot post, follow or DM until a human passes a check in the mobile app. Matches what was measured.
- docs.x.com/developer-guidelines: automated accounts using the API must enable the Automated label, state in the bio that it is a bot and who runs it, and send no unsolicited @mentions.
- help.x.com/en/rules-and-policies/x-automation: automated mentions need the mentioned account's opt-in; no "duplicative or substantially similar posts".

### Not established
- Which signal flagged the account. X does not say. The three gaps above are rule breaches found, not a proven cause.
- Whether the Automated label is already on (not readable through the API).

### Next steps
1. Merge the PR that removes the `@DisneyPinnacle` mention from the template (branch `fix/no-automated-mention`).
2. Justin: turn on the Automated label and fix the bio (and pass the liveness check in the X phone app again if it relocks).
3. Watch the next three posts. If it relocks with all three gaps closed, appeal at help.x.com/forms/general?subtopic=suspended with the timeline above.

## Read first
- This file, then `monitor.js` (tweet queue near line 96, post call near line 743).
