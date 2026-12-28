---
name: plan-the-week
description: Use when the person asks to plan this week's dinners or other meals, fill the week, redo the plan, swap a night, put more than one thing on a day (sides for a party, a batch for the neighbors), or decide what's for dinner in Forked.
---

# Plan the week in Forked

Forked plans the next seven days around the household's shopping trips.
Each trip buys for the days it covers, and its list stays open through
its shopping day. A day holds any number of things to cook (`items`), each
for a meal (`slot`: breakfast, lunch, dinner, snack, or `none` for cooking
that isn't a meal) with an optional `label` of the family's ("for the
neighbors", "party").

1. Call `forked_household` for who eats here, each person's avoid list and
   diet branches, and `forked_week` for what's already on each day.
2. Call `forked_lists` to see each list's shopping days (`trips`). A night
   whose trip is already done stays as it is; anything added there is
   bought on the next trip.
3. Fill nights with no dinner with `forked_plan_week`. It plans dinners
   only, keeps dinners someone already accepted, leaves leftovers nights
   without dinner, and never touches the day's other items. Use `shuffle` for a different
   draw when the person doesn't like the first one. When the family's own
   dinners run out, it suggests other families' public ones (`from` names
   whose): say so. Nothing is saved until someone accepts it.
4. Explain picks from `forked_recipes` with `suggest: true`: its stars and
   reasons come from the family's own cooks, so quote them rather than
   inventing reasons. A pick that uses something already on the list and not
   used by another dinner says so (`spareItems`); prefer those when choosing
   between close picks.
5. When the person names a dish, put it on a day with `forked_add_to_plan`
   (a public recipe from another household is forked into the family's
   cookbook and the fork is planned; one forked before is reused). It goes
   alongside what's already there: two sides for a party are two adds, and
   20 cookies for the neighbors is one add with `servings` 20, `slot`
   `none` and `label` "for the neighbors". Never bundle separate recipes
   into a made-up meal to fit them on a day. Leave `slot` out to take the
   recipe's own (breakfast recipes on breakfast, the rest dinner), and set
   a `label` only when they gave one. Use `replace` only when they asked to
   swap something out (`expect.entry` names which). A dish already on another
   day stays there too; to move it, use `forked_decide` `moved`. When they say how many it's for ("double it", "for 10"),
   pass `servings` or `scale`; to change an item already planned (how much,
   which meal, its label), use `forked_plan_servings` with its `entry`. Planning is the time to ask about or suggest
   making more or less of a dinner; set it only when someone says so. Never
   change a recipe's own amounts or how much of a part it takes: recipes
   stay as written.
6. Record what someone in the household said about a suggestion with
   `forked_decide` (`accepted`, `rejected`, or `removed` to take it off the
   plan), by `entry` (its id on `forked_week`), or `night` when the dish is
   on more than one day. Never accept,
   reject or remove on your own judgment.
7. When a dinner didn't get cooked ("we skipped Tuesday"), move it with
   `forked_decide`: `moved` with `to` for a later day (it joins what's
   there), or `rolled` to move that night's dinners and each night's dinners
   after them one night later (dinners only; leftovers nights, cooked
   dinners, a dinner cooking now, past nights and everything that isn't a
   dinner stay put). Last
   night's uncooked dinner is `lastNight` on `forked_week`. Put it on a
   leftovers night only when someone picks that night. Tell them where each
   dinner landed and what `moved` says about its groceries: they go on the
   new night's list (`moved`), or stay on the list they were on because
   they're bought (`bought`) or something of them is ticked off (`kept`).
8. Finish with the week in a short list, one day per line (its things to
   cook in meal order), and anything
   that still needs a choice before the next shopping trip.

Later weeks, up to four from today: `week: "next"` or a date (YYYY-MM-DD)
on `forked_week` and `forked_plan_week`. Planning one week leaves the others
alone.

Respect diet needs: if someone avoids an ingredient and the dinner has no
branch for them, say so and offer to make one (`forked_recipe_fork` with
`branch` and `free_of`, see the fork-a-recipe skill) or pick another dish.

Ask before planning over a night someone already accepted.
