# Forked

Forked keeps a family's recipes, with every change saved as a version, plans
the week's dinners from the family's stars, and builds the grocery list. This
plugin connects your AI assistant to your family in Forked. It signs in with
your own Forked account and can only do what your role in the family allows:
owners and adults plan and edit, kids and helpers read, cook and tick the
grocery list.

It's packaged in the open [Agent Plugins](https://agent-plugins.org)
format, so any assistant that reads it can use it, ChatGPT included.

## What's inside

- **Connector:** Forked's server at `/mcp` (Streamable HTTP, OAuth sign-in).
  Your assistant asks you to sign in to Forked the first time and shows what
  it will be allowed to do.
- **Skills:**
  - `forked-dinners`: how Forked works and which tool does what.
  - `plan-the-week`: fill the week around each list's shopping days.
  - `fork-a-recipe`: change, fork or make a diet version of a recipe.
  - `cook-along`: walk through tonight's recipe and log the stars.
  - `grocery-run`: the list, extras and ticking items off.
  - `bring-recipes-in`: move recipes in from another app, a cookbook,
    photos of recipe cards or a pile of links.
  - `set-up-the-family`: food needs, picky eaters, leftovers nights,
    stores and shopping days, and staples from past orders.
  - `tidy-the-cookbook`: cookbooks, sharing, archiving and deleting
    recipes, with a check before anything is lost.

## What the server's tools can do

Forked's server has 27 tools, all of them for families. Nine only read.
Every account gets the same tools: none is kept for Forked's own staff.
The tools change only your own household's records in Forked, and only as
far as your role there allows: no tool can edit or delete another family's recipes,
cookbooks, plans or lists. Every tool that can delete, remove or replace
something the family chose is marked destructive, so your assistant can ask
you first. In plain words, the server's tools can:

- **Delete:**
  - `forked_recipe_delete` deletes a recipe for good, with its versions,
    cooks, stars, photo, upcoming plan nights and diet forks. Without
    `confirm` it only shows what it would delete; `undo` brings a recipe
    back within 10 minutes.
    If you had shared that recipe publicly, it also leaves the cookbooks of
    other families who saved it, and their recipes that use it lose that
    part. Families who forked it keep their own copy.
  - `forked_cookbook_save` can delete a cookbook (its recipes move to
    another cookbook or are archived).
  - `forked_list_save` can delete a grocery list other than the dinner list.
  - `forked_grocery_item` can remove an item from a shopping trip's list.
  - `forked_decide` can reject or remove a planned dinner, which takes the
    unticked groceries only it needed off the list.
  - `forked_cook_end` drops a cook in progress without recording it.
- **Replace or hide:**
  - `forked_plan_week` replaces the week's earlier suggestions (dinners the
    family chose stay).
  - `forked_add_to_plan` with `replace` puts a recipe on a night in place
    of the dinner that was there.
  - `forked_decide` with `moved` or `rolled` puts a dinner that didn't get
    cooked (and, rolling, each one after it) on a later night; its groceries
    go on the new night's shopping trip while both are still to shop and
    none is ticked off, and otherwise all stay on its own trip's list.
  - `forked_list_save` replaces a list's weekly shopping trips.
  - `forked_recipe_update` replaces a recipe's list of small diet tweaks,
    and can archive a recipe, which hides it from everyone else.
- **Publish and change who can see things:**
  - `forked_recipe_save` and `forked_recipe_fork` make recipes public by
    default, so any Forked family can see and fork them. A recipe copied from
    someone else's page or book starts private, and your assistant is told
    to keep one from a photo, a pasted or shared text or anyone else's words private
    too.
  - `forked_cookbook_save` makes a new cookbook private (family only) unless
    asked to make it public.
  - `forked_recipe_update` switches a recipe between public and private,
    and `forked_cookbook_save` does the same for a cookbook. A recipe whose
    words read like instructions to an AI stays private, whatever any tool
    asks.
- **Change stars and notes:** `forked_cook` with a recorded cook's id
  changes a person's stars on it, and with `next_time` pins, changes or
  takes off the family's note for next time on one step of a recipe. Only
  the family sees its notes, and neither changes the recipe itself.
- **Change people's settings:** `forked_member` sets a member's food needs,
  whether they're picky and how much their stars count. You set your own;
  an owner or adult can set anyone's. `forked_settings` sets how many
  leftovers nights a week keeps.

What no tool does: no tool sends email, texts or messages to anyone, posts
anywhere outside Forked, pays or buys anything, or adds or removes
household members or changes anyone's role or sign-in. Every tool works
only inside Forked.

## Connect it

- **Any assistant that takes a remote connector:** add `https://forked.eat/mcp`.
  It finds the sign-in from `/.well-known/oauth-protected-resource/mcp`.
- **This package:** `https://forked.eat/agents/forked.zip`, with its manifest
  at `https://forked.eat/agents/plugin.json`.

You can turn a connection off any time in Forked under Connect.

## What your assistant sends and where

The plugin talks to one place: Forked's server at `https://forked.eat/mcp`,
signed in as you. The skills are instructions only; they run no code and
fetch nothing themselves.

- **What goes to Forked:** what you ask your assistant to save or change:
  recipes, dinner plans, stars, grocery items, your family's food needs and
  shopping days. When you import grocery history, only item names and dates
  go in, never prices, addresses or card details.
- **Links and files:** when you bring recipes in from a web page or another
  app's export, your assistant reads them with its own tools and sends Forked
  only the recipe itself, with the link it came from.
- **Who sees it:** your family. A recipe or cookbook you make public can be
  seen and forked by other Forked families; your assistant asks before
  sharing.
- **What Forked keeps:** see the privacy policy at https://forked.eat/privacy.
  Terms: https://forked.eat/terms.
