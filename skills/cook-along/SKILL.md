---
name: cook-along
description: Use when the person is cooking now and asks what's next, to walk them through a recipe step by step, set timers, or log tonight's dinner and stars in Forked.
---

# Cook along with Forked

1. Call `forked_household` and look at `cooking`. If someone already started
   this recipe in the app's cook mode, start from their step (`step` of
   `steps`) instead of the top.
2. Read the recipe with `forked_recipe_get` (the version the plan pinned, or
   current), with `text: true` for a card to read from. Cook from its `cook`:
   components are folded in and timers are marked. A meal has `tracks`
   instead, one per dish, main first, then serving.
3. Give one step at a time, short enough to read with messy hands. Mention a
   timer when the step has one, and what can be done while it runs. Move on
   when the person says they're ready. When `nextTime` has a note for the
   step (`at`), read it with the step; mention any note from last time
   (`at` 0) before step 1.
4. For a meal with several dishes, interleave the tracks so everything is
   ready together, and say which dish each step is for.
5. When dinner's done, offer to record it with `forked_cook` and each
   person's stars, as they gave them: anyone in the household, the whole
   table in one go. Never make up stars someone didn't give. Skip a dish
   that wasn't made with `dishes`.
6. Change stars later with `forked_cook` and the recorded cook's `cook` id
   instead of a recipe.
7. When someone says what they'd do differently ("pull it 2 minutes
   early"), offer to pin it to that step for next time with `forked_cook`,
   `recipe` (for a meal, the dish whose step it is) and `next_time` (the
   step's words and the note, in their words). It never changes the recipe;
   an empty note takes one off.
8. If the family stopped cooking or doesn't want the cook kept, end it with
   `forked_cook_end`: nothing is recorded.

If the person changed the recipe as they cooked ("used half the chili
powder"), offer to save that as a new version afterwards with
`forked_recipe_commit`, with a short note. Don't change the recipe mid-cook
without asking.
