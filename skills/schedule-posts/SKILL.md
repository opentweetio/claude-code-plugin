---
name: schedule-posts
description: Create a draft, scheduled, or immediate post or X thread with OpenTweet, on X, LinkedIn, Bluesky, or all three at once. Use when the user asks to draft, write and save, schedule, post, publish, tweet, or cross-post something, or to write a long-form X Article.
---

# Schedule posts

## Before creating anything

- Call `opentweet_get_account` once per conversation to see which accounts are connected. Only target networks the user has connected.
- Decide the mode from the user's words:
  - draft (default): no `scheduled_date`, no `publish_now`
  - scheduled: `scheduled_date` as ISO 8601 with a timezone offset. Ask for the timezone if the user gave a clock time without one and you cannot tell it from the conversation.
  - immediate: `publish_now: true`, only when the user clearly asks to post now. Show the final text and confirm before publishing.

## Writing the post

- One post: `opentweet_create_tweet` with `text`.
- A thread: `opentweet_create_thread` with `tweets`, a list of 2 to 25 posts in order. Never put a whole thread in one `text`.
- Networks: pass `platforms` (`x`, `linkedin`, `bluesky`) when the user names networks. LinkedIn has no threads, so a thread becomes one LinkedIn post.
- Limits: X is 280 characters per post for free accounts (longer for X Premium), Bluesky 300, LinkedIn 3,000. Keep each post under the limit of every target network.
- Media: upload first (see the create-post-media skill), then pass the returned URLs in `media_urls`.
- Several posts at once: create drafts, then `opentweet_batch_schedule`.
- Long-form X Articles: `opentweet_create_article` with a title and markdown body. They need a paid plan and an X Premium account.

## After creating

Report what was created: network, mode (draft, scheduled with the time, or published), and the post ID. If the response mentions trial link limits or a link rule, tell the user what happened to the links.
