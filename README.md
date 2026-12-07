# OpenTweet for Claude

Write, schedule, and publish posts and threads to X, LinkedIn, and Bluesky from Claude, and see what's working with your post analytics. Works in Claude (web, desktop, mobile), Cowork, and Claude Code.

## What's inside

- **Connector:** the hosted OpenTweet MCP server at `https://mcp.opentweet.io/mcp/claude`. You sign in with your OpenTweet account through OAuth on opentweet.io. No API key or X developer account is needed.
- **Skills:**
  - `get-started`: what OpenTweet can do and which accounts you have connected
  - `schedule-posts`: drafts, scheduled posts, immediate posts, threads, and X Articles
  - `manage-scheduled-posts`: review, edit, reschedule, publish, or delete queued posts
  - `create-post-media`: attach images and videos from a link
  - `review-performance`: top posts, follower growth, and best posting times
- **Commands (Claude Code and Cowork):** `/opentweet:post`, `/opentweet:schedule`, `/opentweet:analytics`, `/opentweet:evergreen`

## Install

**Claude and Cowork:** find **OpenTweet** in the Claude Directory, add it, then connect OpenTweet under **Connectors** on the plugin's page and sign in.

**Claude Code:**

```bash
/plugin marketplace add opentweetio/claude-code-plugin
/plugin install opentweet@opentweet-claude-code-plugin
```

Then run `/mcp`, pick **opentweet**, and sign in.

## Requirements

An OpenTweet account ([opentweet.io](https://opentweet.io)) with an active plan or the 7-day free trial, and at least one connected X, LinkedIn, or Bluesky account.

## What it runs and sends

- The plugin runs no code on your computer. It has no hooks, scripts, or local servers.
- The only network service it uses is the OpenTweet MCP server above. Claude sends it the requests you make, such as post text, schedules, and media links, and it returns your accounts, posts, and analytics.
- Nothing is published unless you ask for it.
- OpenTweet only accesses the accounts, posts, media, and analytics in your own workspace. You can revoke access at any time on [opentweet.io/developer](https://opentweet.io/developer).

## Upgrading from 1.x

Version 1.x ran the MCP server locally with `npx` and an `OPENTWEET_API_KEY`. Version 2.0 uses the hosted server with OAuth, so you can remove the API key from your environment. If you still want the local server, see [@opentweet/mcp-server](https://www.npmjs.com/package/@opentweet/mcp-server).

## Support

- Docs: [opentweet.io/twitter-mcp-server](https://opentweet.io/twitter-mcp-server)
- Help: [opentweet.io/help](https://opentweet.io/help) or support@opentweet.io
- Privacy: [opentweet.io/privacy](https://opentweet.io/privacy)
- Terms: [opentweet.io/tos](https://opentweet.io/tos)

## License

MIT
