---
name: set-up-the-family
description: Use when the person wants to set up or change their family in Forked - who avoids what (gluten, dairy, nuts), picky eaters, leftovers nights, which stores they shop at and on which days, a second grocery list (warehouse store, farmers market), or teaching Forked their usual groceries from past orders.
---

# Set up the family in Forked

Forked plans dinners around the people at the table and the days the family
shops. Getting these right makes every plan and list better.

Start with `forked_household`: it shows who you are, your role, everyone in
the family with what they avoid, the lists and shopping days, and settings.
Show the person what's there before changing anything.

## People

`forked_member` sets one person's `avoid` list, whether they're `picky`, and
how much their stars count (`weight`, 0 to 5).

- Anyone sets their own avoid list. An owner or adult sets anyone's, plus
  picky and weight.
- Only set what the family tells you. Never guess an allergy or a diet from
  a name, an age or a recipe someone skipped.
- Food needs are serious: repeat back exactly what you set ("Sam avoids
  peanut and tree-nut").
- `avoid` replaces the whole list, so pass everything the person avoids, not
  just the new one.

## Leftovers nights

`forked_settings` with `leftoversNights` (0, 1 or 2; a new family has 0). These are
nights with nothing to cook or buy, on the last night a shopping trip feeds.

## Lists and shopping days

Each grocery list is one store. The dinner list carries the dinners; others
carry staples and extras.

1. `forked_lists` shows the lists and their weekly `trips`: a `weekday`
   (0 = Sunday, or a day name) and, on the dinner list, how many `dinners`
   that trip buys for.
2. `forked_list_save` with no `list` adds one ("Costco", `store`, `trips`).
   With `list`, it changes that one; `trips` replaces all of its trips.
3. Changing shopping days moves what each trip buys. Say what will change
   and ask before saving. Ask before `delete` too: its staples go back to the
   dinner list. The dinner list can't be deleted.

## Usual groceries

Forked learns staples (what the family buys most weeks) from past orders.
If the person gives you an order history (a store export, receipts, a
pasted list), turn it into a CSV and send it with `forked_import_orders`:

- `date,item` rows for past orders, or `name,category,orders` rows for
  staples they already know.
- Item names and dates only. Leave out prices, totals, card numbers,
  addresses, names and order numbers, even if the export has them.
- Set `source` to the store's name.

Afterwards `forked_grocery` shows the staples on the list; move one to
another store with `forked_grocery_item` and `move_to_list`, or have one
come back every so often (coffee every 2 weeks) with `cadence` `due` and
`days`.

## Roles

Kids and helpers can set their own avoid list and nothing else here. A
refused call says what the role can't do: say so plainly and don't try
another tool. Adding or removing people happens in the app, not here.
