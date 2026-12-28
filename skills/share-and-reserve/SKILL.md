---
name: share-and-reserve
description: Share a Bestboy wishlist, open or follow someone else's, reserve a gift anonymously, or manage collaborators, invites and followers. Use when the user pastes a Bestboy share link, wants to send their list to someone, asks to reserve or un-reserve a gift, asks who follows a list, or wants to invite someone to help with a list or cancel an invite.
---

# Share lists and reserve gifts

## Someone else's list

- Open a Bestboy share link with `get_shared_wishlist`, not by browsing to the page. It shows what any visitor sees: received gifts are hidden, and so are reserved ones when the owner chose that.
- `follow_wishlist` adds it to the user's Following. Pass the share link the user gave as `shareToken`, not a list ID. `list_followed_wishlists` and `unfollow_wishlist` manage that (ask before unfollowing).
- **Reserving.** Use `reserve_wish` after the user asks to reserve a specific available gift. If the gift is unclear, ask which one. When you confirm it, tell them it can only be undone from this conversation.
- **Undoing.** Ask for confirmation, then call `unreserve_wish` with the `sessionId` that `reserve_wish` returned. Keep that value for the rest of the conversation and out of your replies. If you no longer have it, say the reservation can't be undone from this chat.
- Never try to find out or guess who reserved a gift, and do not reveal reserved status the list hides.

## The user's own lists

- `share_wishlist` returns the link of a list that is already public. It does not publish anything.
- **Publishing** (`update_wishlist` with `is_public: true`) only asks: the user approves it in the Bestboy app under Settings > Connect AI, then the list gets a fresh link. Say plainly that anyone with the link will see the list. Do not claim it is done; check with `get_action_status`.
- **Collaborators.** `invite_wishlist_collaborator` also only asks for approval in the app before any email goes out. Confirm the exact email address first. A collaborator can edit everything on the list except deleting it. `list_wishlist_collaborators` shows who is in; `remove_wishlist_collaborator` needs a clear yes.
- **Invites that are still waiting** are in `list_wishlist_invites`. `revoke_wishlist_invite` cancels one; ask first.
- **Followers.** `list_wishlist_followers` shows who follows a list. `remove_wishlist_follower` removes someone after a clear yes. The share link still opens for them; if the user wants that to stop, the list has to be made private.
- An archived list can't be published until it is unarchived with `set_wishlist_archived`.
- `force_unreserve_wish` releases a stuck reservation on one of the user's own wishes, and `reset_wishlist_reservations` releases every reservation on a list. Ask first, every time: it may undo gifts people already bought, and a reset can't be undone.
