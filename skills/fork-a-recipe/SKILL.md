---
name: fork-a-recipe
description: Use when the person asks to fork, copy, adapt, tweak or make a gluten-free (or other diet) version of a recipe, save a recipe from a web page, or see how a recipe changed in Forked.
---

# Fork and change recipes in Forked

Recipes in Forked are versioned lines, like code in git. A change is a new
version on the same line, not a new recipe. A fork is a new line that
remembers where it came from.

- **Change your own recipe:** `forked_recipe_commit` with `changes` (top-level
  fields) or `patch` (RFC 6902 operations), a short `note`, and `bump`
  (`patch` for a typo, `minor` for a tweak, `major` for a different dish).
  Use `keep_current` when this week's plan should stay on the old version.
- **Make someone else's recipe yours:** find it with `forked_search`, read it
  with `forked_recipe_get`, then `forked_recipe_fork`, optionally with a new
  `name` and changes. A meal's dishes come along as your own copies.
- **A diet version of your own recipe:** `forked_recipe_fork` with `branch`
  (for example "Gluten-free") plus `diets` or `free_of`, and the changes
  that make it safe. The plan serves the branch to whoever needs it only
  once its ingredients, steps or parts differ from the recipe it copies;
  a branch made without changes shows as "not made yet" and feeds no one.
- **Save a new recipe:** `forked_recipe_save` with a strict schema.org Recipe.
  From a web page or a copycat, include its `url`, `isBasedOn` and `author`.
  From a photo, a pasted or shared text or anyone else's words, send
  `visibility: private` unless they ask to share it.
- **What changed:** `forked_recipe_history` for where a recipe came from;
  add `changes: true` (or `from` and `to` versions) for what changed between
  two versions, or `original: true` on a fork for what it changed and what
  its original changed since (since `upTo`, when the fork already took the
  original's changes up to that version). Each of the original's changes says whether it
  can come in (`ready`), clashes with the fork's own (`conflict`) or is
  already there (`same`). Tell the family in plain words; they take the ones
  they want on the fork's page. Never change the fork to match unless they
  ask for that change.

Before committing, show the person the change in a sentence or two (what
goes in, what comes out). For a diet branch, list each ingredient you swapped
and flag any you aren't sure about, like soy sauce or oats for gluten, rather
than calling the dish safe.

A refused call means the person's role can't change recipes (kids and
helpers can't). Say so; don't try another tool.
