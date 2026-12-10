---
description: Manage your evergreen queue, which recycles your best posts
argument-hint: [status|add|history]
---

The user wants to manage their evergreen queue. Their input, if any, is the text after the command.

- status (default): `opentweet_get_evergreen_settings` for the queue settings, then `opentweet_list_evergreen_posts` for the posts in rotation.
- add: `opentweet_add_to_evergreen` with a post ID. If the user has not picked one, list their top posts with `opentweet_get_top_posts` first.
- history: `opentweet_get_evergreen_history` for recent reposts.

If the user seems new to it, explain that the evergreen queue reposts their best posts on a rotation, with a cooldown so the same post does not repeat too often.
