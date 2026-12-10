---
description: Plan your drafts into a posting schedule
argument-hint: [number of days to plan]
---

The user wants to schedule their drafts. Their input, if any, is the text after the command.

1. Fetch drafts with `opentweet_list_tweets` and `status: "draft"`. If there are none, say so and offer to write some.
2. Get good posting times with `opentweet_get_best_times`.
3. Show the drafts as a numbered list and propose a schedule across the requested days (default 7) at those times.
4. Ask the user to confirm or adjust.
5. Once confirmed, schedule them in one call with `opentweet_batch_schedule`, then list what is scheduled and when.
