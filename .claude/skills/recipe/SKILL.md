---
name: recipe
description: Publish the current recipe from conversation context as a self-contained HTML page, commit it to public/recipes/, push to main, deploy to kevinrocci.com/cooking/, and return the live URL. Invoke when Kevin says "publish the recipe", "finalize the recipe", "give me the final recipe", "save this recipe", or "drop the recipe".
---

# Recipe Publish Skill

Publish the current recipe from conversation context as a self-contained HTML page, push it to the repo, deploy it, and return the live URL.

## Live base URL

```
https://kevinrocci.com/cooking
```

The site is hosted on Bluehost. `./deploy.sh` uploads it over SFTP. Links must stay relative: the site lives under `/cooking/`, so a root-absolute link like `/public/...` breaks.

## Steps

1. Extract from conversation context:
   - `recipe_name` — e.g., "Pasta alla Gricia"
   - `date` — today's date as YYYY-MM-DD (e.g., "2026-06-08")
   - `slug` — lowercase hyphenated name (e.g., "pasta-alla-gricia")
   - `serves` — number of servings
   - `cuisine` — one of: italian, japanese, mexican, chinese, indian, thai, other
   - `type` — one or more of: pasta, braise, weeknight, weekend, bread, pizza, soup, salad, fermentation, other
   - `course` — exactly one of: mains, sides, sauces, breakfast, baking, bases. It sets the landing-page section. Sauces covers dips, dressings, condiments, and ferments. Bases covers doughs, crusts, and mixes that other recipes use.
   - `main_ingredient` — primary ingredient, lowercase (e.g., "guanciale")
   - `tags` — comma-separated: cuisine + type + main_ingredient combined

2. Construct the filename: `{date}-{slug}.html` (e.g., `2026-06-08-pasta-alla-gricia.html`)

3. Write the file to `public/recipes/{filename}` using the HTML template below. Fill every placeholder with real content — never leave `{recipe_name}` or any other `{variable}` in the output. Build the At a Glance table by following the **At a Glance Table** rules below.

4. Rebuild `index.html`. Never edit it by hand. The script reads every page's meta tags, groups the pages by course, and lists the 5 newest under Recent. It stops if a page has no valid `recipe-course`:
   ```bash
   python3 .claude/skills/recipe/build_index.py
   ```

5. Shade and check the table, then commit and deploy. Fix any table error before going on:
   ```bash
   python3 .claude/skills/recipe/shade_table.py public/recipes/{filename}
   python3 .claude/skills/recipe/check_table.py public/recipes/{filename}
   git add public/recipes/{filename} index.html
   git commit -m "feat: add recipe {recipe_name}"
   git push
   ./deploy.sh
   ```

   If `./deploy.sh` fails, report the error. Do not claim the recipe is live.

6. Post the URL in the conversation:
   ```
   Recipe published:
   https://kevinrocci.com/cooking/public/recipes/{filename}
   ```

## HTML Template

```html
<!--
  recipe: {recipe_name}
  date: {date}
  serves: {serves}
  cuisine: {cuisine}
  type: {type}
  course: {course}
  main-ingredient: {main_ingredient}
  tags: {tags}
-->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="recipe-tags" content="{tags}">
  <meta name="recipe-cuisine" content="{cuisine}">
  <meta name="recipe-type" content="{type}">
  <meta name="recipe-main-ingredient" content="{main_ingredient}">
  <meta name="recipe-course" content="{course}">
  <title>{recipe_name}</title>
  <style>
    /* Palette from kevinrocci.com/work (yellow-billed magpie).
       c50–c950: one tinted scale on the hue of the wing blue (#1A5F92),
       near-white to near-black. Every neutral comes from it. */
    :root {
      --c50: #F5FAFE; --c100: #EDF2F7; --c200: #DDE4EA; --c300: #C6CFD7;
      --c400: #9FABB6; --c500: #768593; --c600: #576878; --c700: #404F5C;
      --c800: #2B3741; --c900: #192229; --c950: #0E151B;
      --accent: #1A5F92;  /* wing blue: links */
      --spark: #F0AD1B;   /* eye ring: one mark on the title rule */
    }
    body { font-family: Georgia, serif; max-width: 680px; margin: 40px auto; padding: 0 20px; color: var(--c900); background: var(--c50); line-height: 1.7; }
    h1 { font-size: 1.8rem; padding-bottom: 8px; margin-bottom: 0.3rem; background: linear-gradient(to right, var(--spark) 0 3rem, var(--c900) 3rem) left bottom / 100% 2px no-repeat; }
    .meta { font-size: 0.85rem; color: var(--c600); margin-bottom: 2rem; }
    h2 { font-size: 1.1rem; margin-top: 2rem; color: var(--c700); text-transform: uppercase; letter-spacing: 0.05em; }
    h3 { font-size: 0.95rem; margin: 1.4rem 0 0.3rem; color: var(--c600); }
    ul, ol { padding-left: 1.4rem; }
    li { margin-bottom: 0.4rem; }
    .note { border-left: 3px solid var(--c200); padding-left: 1rem; margin: 1.5rem 0; font-size: 0.95rem; color: var(--c700); }
    .keys { background: var(--c100); border-left: 3px solid var(--c900); padding: 0.4rem 1rem 0.5rem; margin: 1.5rem 0 0; }
    .keys h2 { margin-top: 0.6rem; }
    .keys p { margin: 0.5rem 0 0; }
    .keys ul { margin: 0.4rem 0 0.2rem; }
    a { color: var(--accent); }
    nav { margin-top: 3rem; font-size: 0.85rem; }
    nav a { color: var(--c600); text-decoration: none; }
    nav a:hover { text-decoration: underline; }
    .recipe-table-wrap { overflow-x: auto; margin: 1rem 0 0; }
    .recipe-table { border-collapse: collapse; border: 2px solid var(--c900); font-size: 0.85rem; line-height: 1.35; width: 100%; }
    .recipe-table td { border: 1px solid var(--c300); padding: 6px; text-align: center; vertical-align: middle; }
    .recipe-table td.ing { text-align: left; min-width: 7.5rem; }
    .recipe-table td.ol { border-left-style: hidden; }
    .recipe-table td.or { border-right-style: hidden; }
    .recipe-table td.prep { text-align: left; }
    .recipe-table td.t3 { background: var(--c200); }
    .recipe-table td.setup { background: var(--c100); border-bottom: 2px solid var(--c900); }
    .recipe-table tr.group > td { border-top: 2px solid var(--c900); }
    /* print:start: paper layout. Screen view is unchanged. */
    @page {
      size: letter; margin: 0.6in 0.65in 0.7in;
      @bottom-left { content: "kevinrocci.com/cooking"; font: 8pt Georgia, serif; color: var(--c600); }
      @bottom-right { content: "page " counter(page) " of " counter(pages); font: 8pt Georgia, serif; color: var(--c600); }
    }
    @media print {
      body { max-width: none; margin: 0; padding: 0; background: none; color: var(--c950); font-size: 10.5pt; line-height: 1.35; }
      h1 { font-size: 18pt; margin: 0 0 0.2rem; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
      .meta { margin-bottom: 0.6rem; }
      h2 { font-size: 10.5pt; margin: 1rem 0 0.35rem; break-after: avoid; }
      h3 { font-size: 10pt; margin: 0.6rem 0 0.2rem; break-after: avoid; }
      ul, ol { margin: 0.25rem 0; }
      li { margin-bottom: 0.15rem; break-inside: avoid; }
      body > ul:has(> li:nth-child(7)) { column-count: 2; column-gap: 2rem; }
      .note { margin: 0.4rem 0; padding-left: 0.8rem; font-size: 9.5pt; }
      .note p { margin: 0 0 0.4rem; break-inside: avoid; }
      .keys { padding: 0.2rem 0.8rem 0.3rem; margin: 0.4rem 0 0; break-inside: avoid; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
      .keys h2 { margin-top: 0.3rem; }
      a { color: inherit; text-decoration: none; }
      nav { display: none; }
      .recipe-table-wrap { overflow: visible; break-inside: avoid; }
      .recipe-table { font-size: 8pt; line-height: 1.2; }
      .recipe-table td { padding: 2px 5px; }
      .recipe-table td.t3, .recipe-table td.setup { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    }
    /* print:end */
  </style>
</head>
<body>
  <h1>{recipe_name}</h1>
  <p class="meta">{date} &middot; Serves {serves}</p>

  <div class="keys">
    <h2>Before You Start</h2>
    <p>{keys_intro}</p>
    <ul>
      {keys_as_li_items}
    </ul>
  </div>

  <h2>Ingredients</h2>
  <ul>
    {ingredients_as_li_items}
  </ul>

  <h2>Method</h2>
  <ol>
    {method_as_li_items}
  </ol>

  <h2>At a Glance</h2>
  <div class="recipe-table-wrap">
  <table class="recipe-table">
    {table_rows}
  </table>
  </div>

  <h2>Notes</h2>
  <div class="note">
    {technique_notes}
  </div>

  <nav><a href="../../">← All recipes</a></nav>
</body>
</html>
```

## Rules

- Fill every section from conversation context. Never output `{variable}` placeholders in the final HTML — replace them all with real content.
- `{ingredients_as_li_items}`: each ingredient on its own `<li>` line, e.g. `<li>150g guanciale</li>`. For a recipe with separate parts, replace the whole `<ul>` with grouped lists. See **Ingredient groups** below.
- **Ingredient order is mandatory: list ingredients in the exact order they are first incorporated in the Method steps** — not by category, quantity, or importance. Walk the method top to bottom and record each ingredient the first time it's added; that sequence is the ingredient list order. Example: if garlic and ginger go into step 1, they come before the coconut milk added in step 2. Group items added together in the same step in the order the step names them. Finishing/garnish items (added off-heat or "to serve") go last.
- **Before writing the file, run this check:** for each ingredient, note the step number where it first appears, and confirm those step numbers are non-decreasing down the ingredient list. If any ingredient is out of order, reorder the list before generating HTML.
- **Ingredient groups.** Split the ingredient list into groups when the recipe has two or more parts made on their own track: a dressing, sauce, marinade, pickle, crust, filling, or topping. A recipe with one track keeps one flat list.
  - Give each group an `<h3>` with a short Title Case name for the part, then its own `<ul>`:
    ```html
    <h3>Pickled Shallots</h3>
    <ul>
      <li>2 shallots, sliced into thin rings</li>
    </ul>
    <h3>Dressing</h3>
    <ul>
      <li>2 Tbsp citrus juice</li>
    </ul>
    ```
  - Order the groups by when each part starts in the Method. Inside each group, the first-use order rule applies, and the check above runs group by group.
  - Garnishes and finishing salt go in the group they finish, usually the main group (`Salad`, `Filling`). Use a separate `To Finish` group only when they finish more than one part.
  - Drop "for the dressing" style tags. The heading says it. A divided ingredient appears in each group with that group's amount.
  - A part that is its own recipe on the site is one linked line, e.g. `1 disk <a href="2006-10-08-butter-pie-crust-dough.html">Butter Pie Crust Dough</a>`, not a copy of its ingredients.
  - In the Method, start the first step of each part with the group's name in bold: `<strong>Dressing.</strong>`.
  - In the At a Glance table, each ingredient group is a table group (`<tr class="group">`), in the same order as the list.
- `{method_as_li_items}`: each step on its own `<li>` line
- `{keys_intro}` and `{keys_as_li_items}`: the **Before You Start** box. It is optional. See **Before You Start** below. When a recipe does not need it, delete the whole `<div class="keys">` block.
- `{technique_notes}`: what the box does not already say: the source and tribute, deeper reasoning, do-ahead plans, variations and swaps, and how it went when we made it. Notes add to the box. They never repeat it.
- If serves is unknown, omit `&middot; Serves {serves}` from the `.meta` line
- No confirmation step — generate, write, commit, push, deploy, post URL
- `{table_rows}`: the `<tr>` rows of the At a Glance table. See the next section.
- Keep the print block (`print:start` to `print:end`) in the template as it is. It lays the page out for paper: white background, two-column ingredients, no steps or tables split across pages, and a footer with page numbers.

## Before You Start

An optional box at the top. Use it only when a cook could miss something and the recipe would fail or the timing would fall apart. If nothing is that crucial, leave the box out. Most quick sauces, salads, and simple weeknight dishes do not need one.

- **What qualifies:** a critical step (cook the custard until it bubbles), lead time (soak overnight, start 3 days ahead), required gear (a 12-inch cast-iron skillet, a scale), a temperature target (pull at 140°F), or a common failure to avoid (scrape the pot or get a burn warning). Interesting but not crucial goes in Notes.
- **Intro:** one or two short sentences in a `<p>` on why the recipe works. This is the core idea, such as "The celery root puree gives the sauce body before any cheese goes in."
- **Bullets:** 1 to 4, most crucial first. Lead time goes first when it decides whether you can start today. Each bullet opens with the action in `<strong>` as a short imperative sentence. At most one short sentence after it says why: `<li><strong>Cook the custard until it bubbles.</strong> If it never boils, it will not set.</li>`.
- Do not repeat ingredient amounts or restate the Method step by step.
- **Notes stay additive.** Anything in the box does not appear again in Notes. Notes may go deeper on a box item, such as the food science behind it or a do-ahead schedule, but they do not restate it.

## At a Glance Table

The At a Glance table shows the whole recipe as one grid, in the tabular style from Cooking for Engineers. Ingredients run down the left. Steps run left to right. Merged cells show where ingredients come together. It goes after Method and before Notes. The Ingredients list and Method stay as they are.

**Structure:**
- Each ingredient gets one row. The first cell is `<td class="ing">` with the quantity and a short name (e.g. `2 Tbsp olive oil`). Leave the prep words out of the name when a step cell covers them.
- Split a divided ingredient into one row per use (e.g. `1 Tbsp olive oil` for the rub, `2 Tbsp olive oil` for the sear).
- Rows follow the order that ingredients enter the pot, not the order they are prepped. Beans soaked the night before still go on the row just above the water they cook in. Ingredients that combine in one step must be on adjacent rows, so a single `rowspan` cell can join them.
- The table rows can differ from the Ingredients list order. The list follows first use in Method. The table follows when each ingredient enters the cooking.
- Each cell to the right is a short step in lowercase, about 2–8 words, with times and temperatures (e.g. `sear 6–8 min, all sides`). Doneness cues and warnings stay in Method.
- When ingredients combine, use one cell with `rowspan` over all of their rows. Each new merge column covers every row the previous merge covered, plus the new rows.
- Merge a cooking step across rows when adjacent ingredients get the same step side by side (pineapple and onion both `char until marked and soft`). Write it once.
- Never merge knife work or measuring. Repeat `chop`, `slice`, `mince` on each row. A short repeated word reads as part of each lane. A merged one reads as a combining step.
- An ingredient that waits for a later step gets an empty cell with `colspan` that reaches the column where it joins. Leave empty cells as plain `<td></td>`. The shading script classes them.
- The last column is usually one cell that spans every row: the final assemble-and-serve step.
- Setup that applies to the whole dish (oven heat, fire, a pan to heat) goes in an optional first row: `<tr><td class="setup" colspan="{total_columns}">Heat oven to 425°F</td></tr>`.

**Groups:**
- A group is a component prepared on its own track: a marinade, a sauce, a garnish, a side, or table condiments. Start each group after the first with `<tr class="group">`. This draws a heavy rule above it.
- A single pot or pan with no separate components needs no group rows.

**Size:**
- Keep the table to 9 columns or fewer, including the ingredient column, so it fits the 680px page on desktop. Merge adjacent short steps to stay under the limit. On phones the table scrolls inside its box.

**Lines and shading:** do not write the `blank`, `prep`, `t3`, `ol`, or `or` classes by hand. Write `class="ing"` and `class="setup"` only. `shade_table.py` sets the rest:
- A lane is an ingredient row up to the step where it joins. The ingredient, its single-row knife or measuring cell (`prep`, left-aligned), and its empty cells have no vertical lines between them. The lane also runs open into a multi-row step.
- Every step keeps its other lines, so a single-row cooking step reads as a box.
- Only the final column is tinted.
- All thin lines are 1px `--c300`, so lines that meet always match. Frame lines (outer border, setup row, group rule) are 2px `--c900`.

**Colors:** never use hex greys in a page. Every neutral comes from the `--c50`…`--c950` scale in the template, links use `--accent`, and `--spark` appears only on the title rule.

**Check:** run `python3 .claude/skills/recipe/check_table.py public/recipes/{filename}`. It fails when a row has a gap, cells overlap, a `rowspan` runs past the last row, or a row does not start with `td.ing`. Fix and rerun until it prints `OK`.
