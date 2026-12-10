---
description: Draft, schedule, or publish a post or thread on X, LinkedIn, or Bluesky
argument-hint: <topic or exact text>
---

The user wants to create a post. Their input is the text after the command.

1. Call `opentweet_get_account` to see which accounts are connected.
2. If the input is a topic, draft 2 or 3 versions and let the user pick. If it is exact text, use it as is. Keep each post under the limit of every target network (X 280 for free accounts, Bluesky 300, LinkedIn 3,000). Use a thread (`opentweet_create_thread`) when the text needs several posts.
3. Ask whether to save a draft, schedule it, or publish now. For scheduling, `opentweet_get_best_times` suggests good slots.
4. Create it with `opentweet_create_tweet` or `opentweet_create_thread`. Publish now only after the user confirms the final text.
5. Report the network, the status (draft, scheduled with the time, or published), and the post ID.
