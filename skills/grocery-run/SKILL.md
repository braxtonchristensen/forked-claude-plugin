---
name: grocery-run
description: Use when the person asks for the grocery list, what to order or buy, to add or remove something from the list, or to tick items off while shopping or putting groceries away in Forked.
---

# Groceries with Forked

Forked builds each shopping trip's list from the planned dinners (the exact
versions and diet branches), plus staples the household buys often and
one-off extras.

1. `forked_lists` shows the household's lists (one per store) and their
   shopping days.
2. `forked_grocery` shows the list, split by shopping trip, grouped in store
   order. Use `text: true` for a list to paste into a store's app.
3. Change one item with `forked_grocery_item`, using its name exactly as
   `forked_grocery` shows it. `add` a one-off (a trip's list stays open
   through its shopping day; after that, the item goes on the next trip), or
   `remove` anything from a trip; adding it again puts it back. `aisle` keeps
   an item in the aisle the family wants from now on.
4. While shopping or unpacking, tick items with `check` (and `uncheck`). The
   family sees ticks in the app right away. The item has to be on that trip's
   list. To buy something else instead, use `rename` with `name`; the recipe
   stays as it is.
5. Staples come from past orders. Move one to another store's list with
   `move_to_list`. To teach Forked the staples, turn an order history
   the person gives you into a CSV (date, item) for `forked_import_orders`;
   only item names and dates go in, never prices or addresses.
6. Set how often a staple comes back with `cadence`: `every` trip,
   `weekly`, or `due` with `days` ("every 2 weeks" is 14) for things like
   coffee or dish soap. A due staple goes on the first trip on or after
   that many days since it was last ticked off or ordered, and its
   `rhythm` says so. An item that isn't a staple yet becomes one. Ask the
   family before changing how often something comes back.

Forked doesn't place orders. When the person wants to order and a grocery
connector like Instacart is connected, offer to put what's left into its
cart: read the list, search each item with its amount, show the picks and
leave checkout to them. Never tick an item in Forked until it's in the cart
or they say so. Without one, "Shop online" on the Grocery screen walks the
list through the store's search, or give them the list.
