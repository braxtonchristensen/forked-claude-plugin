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
