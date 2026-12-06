# Designing a trip page

Work like the design lead of a small studio: the page gets a visual identity
that comes from the place, at the level of care a trip deserves. No two
destinations should come out looking alike, and none should look generated.

## The treatment

A trip page is something the person will use on the road and often share, so
it gets an editorial treatment with a tool's discipline: an opinionated look
and one real aesthetic risk where it serves the place, but today's plan,
times, prices and links stay quick to read on a phone in the sun. When the two
pull apart, legibility wins.

## The identity, from the place

- Look at the place's own world: its light and season, its materials (stone,
  tile, timber, paper, concrete), its signage and transit maps, its printed
  matter (tickets, menus, timetables).
- Put at least one detail only this place would have into the page as
  content, not ornament: the real names of its transit lines (with their
  colors where the operator publishes them), its units, date and time format
  and currency, a word of the local language where it helps.
- Use real content throughout: real photos of the places, real times and
  prices. Never lorem ipsum, never "Coming soon", never placeholder images.

## Plan it before writing it

Write the plan into the page itself, as a five-line comment at the top of
its `<style>` (the skeleton in [frame.md](frame.md) has it):

- **Idea**: what this trip would be if someone had printed it for these
  readers: the place's transit map, a ryokan's folded room card, a ferry
  timetable, a market's chalkboard. Borrow its proportions, colors and
  lettering, and hold it to the last section. It never replaces showing the
  real thing.
- **Picture**: one large graphic made for this page in its first screen,
  about a third to half of a phone screen and inside the top 400px that
  becomes the cover, never pushing the dates and the first stop out of
  view: the route drawn as one bold line through its stops with today marked,
  a day's timeline at true time scale, or the place's landmark drawn with
  care. The map below the first screen does not count; this is the cover.
- Color: 4-6 named tokens for this place (background, surface, text, muted
  text, one accent, at most one second accent), plus a border and the text
  color on the accent, each with a light and a dark value (see
  [frame.md](frame.md) for where each goes). Neutrals carry a slight tint from
  the place's materials or toward the accent; pure mid-grey looks unconsidered.
- Type: a display face used with restraint and a body face that pairs with it,
  plus a utility face for times and prices if needed. Google Fonts is allowed
  (for Chinese or Japanese text pair with Noto Sans/Serif SC, TC or JP and
  always give a system fallback stack). When nothing in the place calls for a
  face, use the system's: `-apple-system, "Segoe UI", Roboto, sans-serif`,
  with the CJK face named per language through `:lang()` ("PingFang SC",
  "PingFang TC", "Hiragino Sans"). Four sizes: titles 28-40px on a phone with
  a line height near 1.1; body 16-17px; nothing below 13px; labels in
  sentence case.
- Commit to the color: use it in large flat fields and carry it down the
  page, so the page is one piece. Text is plainly dark on light or light on
  dark, never over a pattern.
- Before building, compare the plan with what you would produce for any other
  city. Revise any part that is generic, then follow the plan exactly. Do not
  describe the plan to the person; one plain sentence about the direction at
  most.

## Looks to avoid

Unless the person asks for them: warm cream with a serif display and a
terracotta accent; near-black with one acid-green or vermilion pop; broadsheet
hairline rules with dense columns; a purple-to-blue gradient hero; emoji as
section markers; everything centered; the same rounded card and shadow on every
block; a colored bar down the side of rounded cards; big-number tiles that are
not the point of the page; a travel-brochure look (stock sunset, script
fonts, "wanderlust" copy).

And the marks of a machine-made page, which give it away at a glance:
tracked capitals or monospace eyebrows over headings; a short rule above a
heading; 01/02/03 on sections that are not a sequence; dot-separated meta
lines; one colored or italic word in a heading; a colored bar down the side
of rounded cards; rows of identical bordered stat tiles; pale blue-grey or
off-white with a timid blue or teal. Few words, plain and specific, no
slogans.
