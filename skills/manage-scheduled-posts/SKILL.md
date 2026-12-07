---
name: manage-scheduled-posts
description: Review a user's OpenTweet posts (scheduled, drafts, published, and failed) and change posts that are not published yet. Use when the user asks what is scheduled, what went out, why a post failed, or wants to edit, reschedule, publish now, or delete a queued or draft post.
---

# Manage scheduled posts

## Reviewing

- `opentweet_list_tweets` with `status`: `scheduled` (upcoming), `draft`, `posted`, or `failed`. Page with `page` and `limit` (max 100).
- For a date range, list the status and filter by `scheduled_date` yourself. Show the soonest first.
- `opentweet_get_tweet` for one post's full details, including per-network results and the failure reason.
- When a post failed, explain the reason in plain words and offer a fix (shorten the text, replace the media, reconnect the account, reschedule).

## Changing posts

- Edit text, media, or time: `opentweet_update_tweet`. Published posts cannot be edited.
- Schedule a draft: `opentweet_schedule_tweet`. Unschedule: `opentweet_update_tweet` with `scheduled_date: null`.
- Publish now: `opentweet_publish_tweet`. Confirm with the user first.
- Delete: `opentweet_delete_tweet`. It cannot be undone, and by default it also deletes a published post from X. Confirm first, and say which post you are deleting.

## Teams

Editors and admins can call `opentweet_list_pending_approvals`, then `opentweet_approve_post` or `opentweet_reject_post` (with a note).
