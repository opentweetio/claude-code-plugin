---
name: review-performance
description: Show how a user's posts and accounts are performing with OpenTweet, including top posts, follower growth, posting stats, best times to post, and content gaps. Use when the user asks what is working, which posts did best, how their account is growing, or when they should post.
---

# Review performance

- Top posts: `opentweet_get_top_posts`, sorted by `engagement`, `likes`, `impressions`, or `recent`, with an optional date range or `min_likes`. It includes posts made directly on X.
- Follower growth and engagement rate: `opentweet_get_profile_growth`.
- Posting stats and streaks: `opentweet_get_analytics`.
- When to post: `opentweet_get_best_times`. If there is no result yet, `opentweet_analyze_best_times` computes it.
- Topic ideas: `opentweet_get_content_gaps` finds topics the user reads about on X but rarely posts on.

Lead with the numbers, then one or two takeaways the user can act on, such as the format or time that does best. Offer to draft a post in that style, but do not create one unless asked. Metrics come from X and refresh automatically; LinkedIn and Bluesky have fewer metrics.
