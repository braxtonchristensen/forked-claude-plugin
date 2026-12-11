# Forked for Claude

Forked's plugin connects Claude to your household in Forked. Claude signs in
with your own Forked account and can only do what your role in the household
allows: owners and adults plan and edit, kids and helpers read, cook and tick
the grocery list.

## What's inside

- **Connector:** Forked's MCP server at `/mcp`. Claude asks you to sign in to
  Forked the first time and shows what it will be allowed to do.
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

## Install

Open Forked, go to **Connect Claude** and follow the steps for your Claude:

- **Claude Code:** `claude plugin marketplace add braxtonchristensen/forked-claude-plugin`
  (or `<forked>/claude/forked.git` from the Connect page), then
  `claude plugin install forked@forked`.
- **Claude Desktop (Cowork):** download `forked.plugin` from the Connect page
  and drop it into a Cowork chat to install it.
- **Claude.ai:** add Forked as a custom connector with the URL on the Connect
  page, and upload the skills from the same page if you want them.

You can turn a connection off any time on the Connect page.

## What Claude sends and where

The plugin talks to one place: Forked's server at `https://forked.eat/mcp`,
signed in as you. The skills are instructions only; they run no code and
fetch nothing themselves.

- **What goes to Forked:** what you ask Claude to save or change: recipes,
  dinner plans, stars, grocery items, your family's food needs and shopping
  days. When you import grocery history, only item names and dates go in,
  never prices, addresses or card details.
- **Links and files:** when you bring recipes in from a web page or another
  app's export, Claude reads them with its own tools and sends Forked only
  the recipe itself, with the link it came from.
- **Who sees it:** your family. A recipe or cookbook you make public can be
  seen and forked by other Forked families; Claude asks before sharing.
- **What Forked keeps:** see the privacy policy at https://forked.eat/privacy.
