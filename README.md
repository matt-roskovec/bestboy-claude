# Bestboy for Claude

I'm Bestboy, your assistant to get and give better gifts. This plugin connects Claude to your Bestboy account, so you can save wishes, keep the hints people drop and plan what to give by just asking.

## Try asking

- "Save this lamp to my Home list."
- "My sister would love a night off. Save an offer to babysit as a gift idea for her."
- "Which birthdays are coming up, and what gifts do I still need to buy?"

## What's inside

- `.mcp.json` connects one remote MCP server, `https://bestboy.app/mcp`. You sign in to Bestboy with OAuth.
- `skills/save-wishes-and-gift-ideas` tells a wish of yours from a gift idea for someone else.
- `skills/plan-gifts` plans what to give from what you've saved, and tracks what you've bought or given.
- `skills/share-and-reserve` covers share links, following, reservations, invites and collaborators.
- `skills/edit-and-tidy-wishes` covers finding, editing, organizing and archiving, and deleting to Trash.

## What it runs, sends and fetches

The plugin runs no code on your computer. Its server is `https://bestboy.app/mcp`, and what you ask Claude to save or change is sent there. Sign-in goes through `tcwbpxdiutixaoxwqtpo.supabase.co`, the Supabase project that holds Bestboy accounts and data.

When you save a link, Bestboy's server reads that page to fill in the title, photo and price. A wish without a photo can get an illustrative one from Bestboy's own photo catalog or from Unsplash.

## You stay in charge

When you connect, you choose **View and edit** or **View only**. A list is shared only when you ask for it. An invite is sent after you confirm the email address in chat. Deleted wishes, lists and people go to Trash for 30 days. You can disconnect any time in Bestboy under Settings > Connect AI.

- Docs: https://bestboy.app/docs/mcp
- Privacy: https://bestboy.app/privacy
- Terms: https://bestboy.app/terms
- Support: https://bestboy.app/help or yo@bestboy.app
