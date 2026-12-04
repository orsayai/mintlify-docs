# PlugKit

The `plugkit` MCP server (`https://api.plugkit.co/mcp`) acts on the social
accounts linked in the user's PlugKit workspace: Instagram, Facebook, TikTok,
YouTube, X, LinkedIn, Bluesky, WhatsApp and Telegram, plus Meta Ads and Google
Ads ad accounts. The first time, run `/mcp auth plugkit` to sign in with OAuth.

1. Start with `whoami`: it returns the profiles, their connected accounts and
   what each platform supports. Nearly every other tool needs a `profileId` or
   an `accountId` from it.
2. Publishing, sending messages and replying to comments are public actions
   under the user's name. Show the exact content and the target accounts, and
   wait for an explicit yes before calling `create_post`, `publish_post`,
   `send_message`, `reply_to_engagement` or `reply_to_comment`.
3. Media must be hosted by PlugKit: look in `list_media` first, or use
   `upload_media` with a direct file URL.
4. Ad campaigns are created paused and budgets are in minor units
   (2000 = 20.00). Never set `status: "ACTIVE"` without the user's approval of
   the amount and the audience.

WhatsApp and Telegram send messages, not posts. A LinkedIn account is the
member's profile. A Bluesky post is 300 characters at most.

Tool reference: https://docs.plugkit.co/mcp/tools
