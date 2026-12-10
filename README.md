# OpenTweet for Claude

Write, schedule, and publish posts and threads to X, LinkedIn, and Bluesky from Claude, and see what's working with your post analytics. Works in Claude (web, desktop, mobile), Cowork, and Claude Code.

## What's inside

- **Connector:** the hosted OpenTweet connector. You sign in with your OpenTweet account. No X developer account is needed.
- **Skills:**
  - `get-started`: what OpenTweet can do and which accounts you have connected
  - `schedule-posts`: drafts, scheduled posts, immediate posts, threads, and X Articles
  - `manage-scheduled-posts`: review, edit, reschedule, publish, or delete queued posts
  - `create-post-media`: attach images and videos from a link
  - `review-performance`: top posts, follower growth, and best posting times
- **Commands:** `/opentweet:post`, `/opentweet:schedule`, `/opentweet:analytics`, `/opentweet:evergreen`

## Getting started

Find **OpenTweet** in the Claude Directory, add it, then connect OpenTweet under **Connectors** and sign in.

## Requirements

An OpenTweet account with an active plan or the 7-day free trial, and at least one connected X, LinkedIn, or Bluesky account.

## What it runs and sends

- The plugin runs no code on your computer.
- The only service it uses is the OpenTweet connector. Claude sends it the requests you make, such as post text, schedules, and media links, and it returns your accounts, posts, and analytics.
- Nothing is published unless you ask for it.
- OpenTweet only accesses the accounts, posts, media, and analytics in your own workspace. You can revoke access at any time in your OpenTweet developer settings.

## Support

- Docs: [opentweet.io/twitter-mcp-server](https://opentweet.io/twitter-mcp-server)
- Help: [opentweet.io/help](https://opentweet.io/help)
- Privacy: [opentweet.io/privacy](https://opentweet.io/privacy)
- Terms: [opentweet.io/tos](https://opentweet.io/tos)

## License

MIT
