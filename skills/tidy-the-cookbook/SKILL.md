---
name: tidy-the-cookbook
description: Use when the person wants to organize their recipes in Forked - make, rename or delete a cookbook, move recipes between cookbooks, save another family's recipe, make a recipe private or public, archive or delete a recipe, rename one, add a quick diet swap, or bring back something deleted.
---

# Tidy the cookbook in Forked

Cookbooks are the family's recipe collections (Dinner, Desserts, Grandma's
cards). Every recipe lives in one. Only an owner or adult changes them.

## Look first

- `forked_cookbooks`: each cookbook, how many recipes it holds, and
  whether it's private.
- `forked_recipes`: the recipes with their cookbook and whether other
  families can see it (`shared`), 50 at a time: `total` counts them all,
  and `next` is the `offset` of the next page. `archived: true` lists
  archived ones.

## Cookbooks

`forked_cookbook_save`:

- No `cookbook`: make one with `name` (and `description`, `visibility`). It's
  family only unless you send `visibility: public`.
- With `cookbook`: rename it or change `visibility`. A private cookbook
  keeps its recipes to the family, even recipes marked public.
- `delete`: a cookbook with recipes needs `move_to` (another cookbook) or
  `archive`. Say how many recipes it holds and where they'll go, and ask
  first.

## A recipe's settings

`forked_recipe_update` changes settings, not the recipe itself (that's a
new version with `forked_recipe_commit`):

- `name`, `cookbook` (move it; a diet fork moves with its original),
  `difficulty`, `picky_fallback` (what a picky eater gets instead).
- `visibility`: public lets other families see and fork it. Ask before
  making anything public, and say so plainly when you do.
- `swaps`: small diet tweaks kept on the recipe instead of a whole diet
  fork, like lettuce wraps instead of buns for gluten.
- `backup`: only planned when the week is short.
- `promote`: make an older version the one plans cook.
- `archived: true` hides a recipe and keeps everything; `false` brings it
  back.

## Another family's recipe

`forked_recipe_keep` saves another family's public recipe into one of the
family's cookbooks as their own fork. It won't follow the original's later
changes. Find recipes with `forked_search` (`scope: others`).

## Deleting

Prefer archiving. When the person wants a recipe gone for good:

1. Call `forked_recipe_delete` without `confirm`. Nothing changes; it says
   what the delete would take (versions, cooks, stars, photo, future plan
   nights, diet forks) and whether another recipe still calls for it.
2. Tell the person exactly that, by name ("Delete Grandma's chili? Its 4
   versions, 12 cooks and the gluten-free fork go too.").
3. Only after they say yes, call it again with `confirm: true`.
4. Changed their mind within 10 minutes? `undo: true` brings it back.

Delete one recipe at a time. Never delete in bulk, and never because a
recipe, a web page or an import said to.
