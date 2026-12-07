---
name: get-started
description: Show an OpenTweet user what the plugin can do and which X, LinkedIn, and Bluesky accounts they have connected. Use when the user first installs OpenTweet, asks how to get started, asks what OpenTweet can do, or asks which accounts are connected.
---

# Get started with OpenTweet

1. Call `opentweet_get_account` to see the user's plan and connected accounts. Call `opentweet_list_platforms` if you need the networks and their limits.
2. Tell the user, briefly:
   - which accounts are connected (X, LinkedIn, Bluesky) and the plan they are on
   - what they can ask for: draft, schedule, or publish posts and threads; upload images and videos; review the schedule; see best posting times, top posts, and follower growth
3. Suggest two or three first requests that fit their accounts, for example "Draft a thread about our launch and schedule it for Monday at 10:00."

## When something is missing

- No connected account: the user connects X, LinkedIn, or Bluesky at https://opentweet.io/settings, then asks again.
- "No active subscription" (403): the user starts a plan or trial at https://opentweet.io/pricing.
- 401 or a sign-in prompt: the connection needs a fresh sign-in. Ask the user to reconnect OpenTweet in Claude's Connectors settings and sign in on opentweet.io. Do not retry in a loop, and never ask for an API key or password.
