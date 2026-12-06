---
name: dodojo-page
description: Make a report, a weekly update, an analysis, a comparison or decision, a plan with dates and owners, a dashboard or a small tool as one designed webpage instead of Markdown - the finding first, one picture made for the page, committed color and type, tables and charts that hold up on a phone, every fact once - saved into dodojo as a webpage Note, or as a standalone .html file. Use for 周报, 报告, 分析, 对比, 选型, 计划, 排期, 看板, 小工具 and any write-up or tool someone will look at rather than edit as text; for a trip use dodojo-travel, for a game the dodojo game skills.
license: MIT
---

# dodojo-page

A page is what an agent makes for someone by default: a report, a plan or a
comparison is a page as much as a tool is. People judge it in the first
second, from its first phone screen, as they would judge work from a good
independent studio. Pages written by models are usually competent and
forgettable: a heading, an intro, a row of bordered tiles, a small default
chart, grey capitals on a pale ground. Aim higher. Nothing here is a layout
to copy.

It is one self-contained `.html` file. In [dodojo](https://www.dodojo.ai) it is
shown inside a Note, full height, and the top of the page becomes the Note's
cover in the person's library; outside dodojo the same file opens in any
browser. Keep Markdown for notes the person will edit as text.

## Workflow

1. **Read the request** - the voice (work, everyday or occasion), the reader, the page's single job.
2. **Get the substance right** - everything asked, at an expert's depth, with the derived figures and the thing they have not noticed.
3. **Edit it down** - each fact once, in the one place it belongs; about eight phone screens at most.
4. **Plan the design** - idea, picture, color, type and layout, written into the page before any layout.
5. **Build it not to break** - one file inside dodojo's frame, phone first, tables and charts that hold at 328px.
6. **Check and save** - phone width in both themes, then saved as a dodojo Note with the finding in Markdown.

## 1. Read the request

- **Voice**, which decides how loud the design is:
  - **Work** (a report, a weekly update, a dashboard, a comparison, a plan,
    money, anything shown to colleagues): the standard is the graphics desk
    of a great financial newspaper. True chart forms with no props, fine
    rules, exact alignment, one color leading the marks, dense and ordered.
    The first screen carries the finding as its title, the key figures with
    their change, and the main chart complete with its axis. Asked for plain
    or corporate: white, black, one sober blue, and perfect tables.
  - **Everyday** (learning, habits, recipes, study, hobbies): the idea shows
    in color fields, type and a stylised picture; the working parts stay
    clear.
  - **Occasion** (an invitation, a celebration, a showcase, something for
    children): a poster, exuberant or hushed as the subject is. Only
    children, games and parties want many bright colors.
- **Subject**: one concrete subject, who reads it, and the page's single job.
  Put at least one detail only this subject would have into the page as
  content, not ornament (a café's cups and average ticket, a recipe's oven
  temperature in both units, a reading list's editions and page counts).
- The person's own words on style, their brand or their team's look come
  first; this skill fills the gaps.

## 2. Get the substance right

A striking page thinner than a plain one loses.

- Cover everything asked at the depth an expert would: the derived figures
  (change, share, per head, per day), the thing in the data they have not
  noticed, the field's own terms and units.
- Give each kind the shape its reader needs:
  - a **report or weekly update** leads with the three or four numbers that
    moved and why, then what happens next;
  - a **plan** shows its dates, steps, owners and risks, with a timeline
    people can follow and today marked;
  - a **comparison or decision** puts the recommendation first, then one
    table of the options against the criteria that decide it, with the
    trade-offs in words;
  - a **dashboard** shows what needs attention first and the rest after;
  - a **tool** has what a regular user expects (edit, undo or reset,
    presets, units, the worked sum, empty states) and opens mid-use with
    realistic entries, so the first view shows it working.
- A page that is mostly reading is a document page: open with the answer or
  the key numbers, then sections under real headings (a short contents strip
  when there are more than three), tables and charts where the figures are,
  and the sources with their links and the date checked at the end. Write
  the figures into the HTML; a chart always has its numbers beside it or in
  a table under it.
- Real content throughout: never lorem ipsum, "Coming soon" or placeholder
  images. Write sample content in full and say once, in one small line, what
  is sample. Never invent testimonials, credentials or results; check
  weekdays, sums and plurals. Facts you could not check are labelled as such.

## 3. Edit it down

Scanned, not waded through: each fact appears once, in the one place it
belongs. The same options, phases or people walked through twice (a table,
then a section per row saying it again, then a summary per person) is the
most common way a page goes long; keep the one form that shows them best and
cut the rest. On a phone a page past about eight screens is usually too long:
merge the sections that restate each other, and fold reference matter (the
method, the full source list, a schedule per person) into `<details>` at the
end.

## 4. Plan the design

Follow [references/design.md](references/design.md): the plan written into the
page as a comment (idea, picture, color, type, layout), one large picture
made for this page in its first screen, committed color, a four-size type
scale, a layout that uses the 920px column, three palettes for subjects with
no look of their own, and the marks of a machine-made page to avoid.

## 5. Build it not to break

Write it as one self-contained file inside the rules of
[references/frame.md](references/frame.md) (the skeleton, no network
requests or embeds, remembered state, links, sizing, the first screen as the
cover) and [references/fundamentals.md](references/fundamentals.md) (theme,
phone-first layout, type, charts and tables at phone width, interaction,
copy and sources). Do not repeat the Note's title as an `<h1>`: dodojo shows
it above the page.

## 6. Check and save

- Look at the page as the person will, at 360 and 390px wide in both themes:
  `preview_webpage` in the dodojo desktop app, otherwise
  `node <this skill's folder>/scripts/shoot.mjs <page.html> <prefix> --width 360 --screens`
  (it needs Playwright) and open the images. With neither, check the page
  against this skill once.
- Look for a first screen that carries the finding and makes a good cover,
  hierarchy, contrast in both themes, anything cut or scrolling sideways, and
  figures that add up. Use every control once. Fix what you find, then look
  again at what you changed.
- Save it as [references/save-to-dodojo.md](references/save-to-dodojo.md)
  describes: the `.html` sent as text, with the finding, the key figures and
  the links in the Note's Markdown body. dodojo checks the page as it saves
  it; fix what the reply lists. Without the dodojo connector, write the file
  and tell the person where it is.
- To revise, keep its `dodojo-page-id` and `data-dodojo-key` names and
  replace the page in the same Note (`read_webpage_source`, then
  `update_memory` with `page_html`).
