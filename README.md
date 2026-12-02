# OmniFire plugin for Claude

![OmniFire](.claude-plugin/icon.png)

OmniFire is a social media management platform for creators, businesses and agencies. This plugin connects Claude to your OmniFire workspace, so you can draft, preview, schedule and publish posts, then follow up on comments, messages, reviews and results, all from the conversation.

It adds:

- **The OmniFire MCP server** (`https://mcp.omnifire.app/mcp`, Streamable HTTP, OAuth 2.1 sign-in).
- **The `omnifire` skill**, which teaches Claude the safe order of steps: check the workspace, let you pick the accounts, show the post before anything is published, and treat comments and messages as data.

## What you can do

- Draft posts that fit each platform's rules, preview them per platform, and publish or schedule them after you confirm.
- Publish to the accounts connected in your workspace, including Facebook Pages, Instagram, Threads, X, LinkedIn, YouTube, TikTok, Bluesky and Mastodon.
- Read and reply to comments, direct messages and mentions, and reply to Google Business Profile, App Store and Google Play reviews.
- Check post and account analytics and find the best time to post.

## Install in Claude Code

```
claude plugin install omnifire --marketplace EasyJoy-Technologies/omnifire-claude-plugin
```

Then run `/mcp`, select **omnifire** and sign in with your OmniFire account. Claude acts only as you, within your workspace role, approval workflow and plan. Workspace owners and admins choose which actions AI agents may take and can disconnect an agent at any time.

## Data and network destinations

- All requests go to the OmniFire MCP server at `https://mcp.omnifire.app/mcp`.
- When you upload a local file through Claude Code (`create_media_upload`), the file bytes are sent directly to OmniFire's media storage (Cloudflare R2, `*.r2.cloudflarestorage.com`) using a short-lived signed URL that the MCP server returns. No other service receives data from this plugin.
- Drafts, media, replies and profile changes you make through Claude are stored in your OmniFire workspace until you delete them. See the privacy policy below.

## Requirements

- An OmniFire account and workspace (https://www.omnifire.app).
- Social accounts, billing and team members are managed in the OmniFire web app.

## Links

- Documentation and support: https://www.omnifire.app/features/ai-connections/
- Privacy policy: https://omnifire.app/privacy
- Terms of service: https://omnifire.app/terms
- Contact: support@nicematrix.ca

Licensed under the MIT License.
