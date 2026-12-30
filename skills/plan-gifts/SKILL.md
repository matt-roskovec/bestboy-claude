---
name: plan-gifts
description: Plan gifts with Bestboy and keep track of them - gift ideas by person, what has been bought or given, and the birthdays, sizes, hobbies and budgets the user has noted. Use when the user asks what to get someone, which birthdays are coming up, wants a gift budget, says they bought or gave something, or tells you something to remember about a person or about their own sizes and hobbies.
---

# Plan gifts with Bestboy

1. For a named person or relationship, start with `get_person` for their interests, sizes and budget. Pass the returned person ID to `list_gift_ideas` for their saved ideas. Use `list_people` for a plan across several people or to find upcoming birthdays. Read every page needed before calling a plan complete.
2. Use saved occasions, budgets, and past gifts to make suggestions. Ask one question if a missing detail would change the plan. Show what still needs buying from saved statuses and identify any price estimates. Keep totals by currency unless the user asks for conversion.
3. If the user asks to save a new idea, use `add_gift_idea`. If they only asked what to get, give suggestions and leave their lists as they are.

## Keeping track

- “I bought it,” “it arrived,” “we gave Dad the grill” use `set_gift_idea_status`. Match the saved idea first and ask if several fit. Resolve relative dates such as “last year” from the current date. Ask if the year of a past gift is unclear. If Bestboy says the idea is filed under several people and its status cannot be set here, point the user to the app.
- “That would work for Tom too” uses `set_gift_idea_also_for`. It stays one private idea, shown under both people in the app. A chat lookup for Tom can omit ideas linked this way, so avoid claiming he has none. Confirm before removing the extra association.
- "Mom's a size 38 now", "Chuck's birthday is 3 May": `update_person`. Hobbies and favorite brands replace the saved list, so read `get_person` first and pass the whole list when adding one.
- "Remove Sam from my people": `delete_person`, after a clear yes. It goes to Trash for 30 days.

## The user's own details

- `get_my_gift_profile` and `update_my_gift_profile` hold the user's own birthday, sizes, hobbies, favorite brands and reading list.
- A detail that already shows on a public wishlist, the user's or a person's, can't be changed from here, because strangers would see it immediately. When a tool says so, tell the user to edit it in the Bestboy app. Do not look for another way to write it.
- Mailing addresses are not available. Do not put an address into another field.

Gift ideas are private to the user. Never suggest sharing them with the recipient.

If the person has a public Bestboy wishlist, its share link shows what they actually asked for (see the share-and-reserve skill). Prefer that over guessing.

Always ask before deleting anything, releasing a reservation or inviting someone. Publish a list only when the user asks; it takes effect right away. Invites are sent right away, so confirm the email address first.
