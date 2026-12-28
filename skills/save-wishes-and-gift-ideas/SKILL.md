---
name: save-wishes-and-gift-ideas
description: Save a personal wish or a private gift idea in Bestboy. Use when the user asks to save, add, or remember a gift hint, product link, experience, or list of ideas.
---

# Save wishes and gift ideas in Bestboy

Bestboy keeps two different things apart. Get this right before calling any tool.

- **Wishes** are things the user wants for themselves. They live on the user's own wishlists (`add_wish`, `list_wishes`).
- **Gift ideas** are things the user plans to give someone else. They live on that person's private gift-ideas list, which the person never sees (`list_people`, `add_gift_idea`). An offer to babysit or a shared experience counts too.

## Who is it for?

1. If the request does not make the recipient clear ("add a new bike", "save this link"), ask: for you, or for someone else?
2. **For someone else:** call `add_gift_idea` with `personName` set to the name or relationship they said ("Penny", "my sister"). Bestboy finds the person, so don't list their people first. If several people match, ask which one. If nobody matches, offer to add them with `add_person` and wait for a yes. Never fall back to `add_wish` for someone else's gift.
3. **For the user:** if they named a list, find it with `list_my_wishlists`, ignoring case and accents. If it does not exist, show their lists and ask whether to use one or create a list with that name (`create_wishlist`). If they did not choose a destination, offer their lists or saving without a list. Only use `link_wish_to_list` to put a gift idea on an ordinary wishlist at the user's request.
4. **Several items:** ask any shared question once. Use `generate_wishlist` when the user asks to turn pasted item names or links into a new list. If the user also asks to publish it, check the approval with `get_action_status` after they approve it in Bestboy.

## Let Bestboy fill in the details

- **Links.** Pass the link as the user gave it, adding `https://` if it has no scheme. Bestboy reads the page itself and fills in the title, photo and price, so don't open or search the page first, even if you have web tools.
- **Names.** With a link, the name is optional. Pass one only when the user said what it is ("the green one", "Loop desk lamp"). Their words are kept.
- **When a link can't be read** (`link_preview` says so), the wish is still saved. Say so in one sentence and offer to add a name or price.
- **Photos and prices.** Pass an image or emoji only when the user supplies or requests one; otherwise Bestboy can pick an illustrative photo. Keep prices and currencies the user gives and don't convert them. Describe a photo or price as coming from the product page only when the tool reports that.
- **Public lists.** Anyone with the share link sees what's on them. Before adding anything to one, say so and wait for a yes; for a gift idea, add that the recipient could see it.

## Reporting back

Say what was saved and where. For example, “I added the Loop desk lamp to Home for €89.” If the tool says the item was created but could not be attached to a list, explain that and avoid creating a duplicate. Keep internal IDs out of the reply.
