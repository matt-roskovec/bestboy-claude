---
name: edit-and-tidy-wishes
description: Find, edit, move, mark as received or delete wishes in Bestboy, and organize wishlists. Use when the user wants to change a wish, see what is on a list, filter by price, mark a gift as received, move wishes between lists, copy, sort or archive a list, or clean up.
---

# Edit and tidy wishes

## Finding things

- `list_my_wishlists` for lists, `list_wishes` for wishes, `get_wish` for one wish with its lists and recipient. With `listId` it shows one list; without, only the user's personal wishes (`scope: "gift_ideas"` or `"all"` for the rest).
- Results come in pages. Follow `has_more` and `next_offset` before giving a count or saying something is missing.
- For “under €50,” put a strict EUR filter in `priceFilter`. Explain that the filtered view excludes wishes with other currencies or no saved price. Use unfiltered results if the user asks which ones were excluded.
- Name lists and wishes the way the user does. Never show IDs.

## Changing a wish

- Pass only the requested fields to `update_wish`. `links` replaces every link on the wish, so to swap one, read them with `get_wish` and send the whole list with only that one changed. When the first link changes, Bestboy reads the new page and fills in the photo if the wish has none or only a stock photo, and the price if it has none. It never changes the name, so pass a new title only when the user asks for one. Read `link_preview` before saying what changed. There is no need to fetch the page yourself.
- Do not overwrite a name, note or price the user typed unless they asked.
- To remove a photo or price, pass `image_url: null` or `price: null`; to remove an emoji, pass `emoji: ""`. Do this only when asked. Bestboy does not pick a new stock photo afterwards.
- `mark_wish_received` marks a gift as received (or not). On a shared list, received wishes disappear for visitors.

## Lists

- A wish can be on several lists. Use `link_wish_to_list` for one wish and `bulk_move_wishes` for several. The source memberships stay in place. If the user wants a true move, confirm the removals and check that the destination links succeeded before unlinking the originals. Confirm visibility before linking to a public list.
- "Take it off this list" is `unlink_wish_from_list`: the wish stays in the account. Ask first.

- `update_wishlist` renames a list or changes its description. `update_wishlist_details` changes its occasion, event date, sort order or animated cover. Changing the occasion of a list linked to a dated one (like Christmas 2026) unlinks it, so the gift ideas that were collected there automatically come off it.
- `duplicate_wishlist` starts a new private list from an old one. Both lists hold the same wishes, so editing a wish changes it on both.
- `set_wishlist_archived` puts a list away once its occasion is over. A public list has to be made private first, because its share link would keep working. Ask before changing its visibility. To bring back an archived list, use this tool with the known list ID. If the ID is unavailable, direct the user to the app because `list_my_wishlists` shows active lists.

## Deleting

- Always ask before deleting, every time, and say exactly which wishes or which list. `delete_wish`, `bulk_delete_wishes` and `delete_wishlist` move things to Trash.
- Trash keeps them for 30 days, and only the user can restore them, in the Bestboy app under Settings > Trash can. There is no tool to restore or empty Trash; never offer to.
- Deleting a list keeps its wishes. `create_wishlist` makes a new one.
