# Designing a page

You are the page's designer as much as its author. Aim for one idea taken
from the subject, one picture made for this page that carries it, committed
color and type, and then the polish of a careful product designer: insider
detail, finished copy, a compact balanced layout and nothing that breaks at
any width. A bold page with slips loses to a plain, tidy one. No two subjects
should come out looking alike.

## Plan it before writing it

Write the plan into the page itself, as a comment at the top of its
`<style>`:

```css
/* VOICE    work, everyday or occasion
   IDEA     the real thing from this subject's world the page behaves like
   PICTURE  the one large graphic made for this page and what it shows
   COLOR    ground, ink, two or three working colors, in light and dark
   TYPE     display face + text face (+ figures face)
   LAYOUT   the first phone screen, and the 920px column */
```

- **Idea**: what would this be if someone had printed, painted or
  manufactured it for these readers: a café's chalkboard and receipt, a lab
  notebook, a transit map, a seed packet, a match programme? Borrow its
  proportions, colors and lettering. It must come from this subject and help
  these readers; a metaphor never replaces showing the real thing. One idea
  holds the page to its last section.
- **Picture**: one large graphic made for this page, in its first screen:
  about a third to half of a phone screen, inside the top 400px that becomes
  the cover, never pushing the essentials (the answer, the dates, the inputs)
  out of view. In a tool it is the live result drawn large, changing as the
  controls move; with data it is the chart, in the form that tells this
  story best; for a process it is the mechanism, working. When the person
  asked for a working thing (a tracker, a timer, a calculator), that thing is
  the picture, complete at the top under a modest title. Forms that make
  strong pictures:
  - growth over time: a solid mass climbing to the edge, the latest figure at
    its top, other series as thin lines on the same axis
  - shares of people or things: every unit drawn and grouped
  - before and after: sorted dumbbells or slopes, the change in large figures
  - options to choose between: each in its own column, the verdict marked on
    it, the criteria as rows that run across
  - a plan or a process: one bold route through its stages, today marked on it
  - history: a band at true time scale that swells, splits or changes color
  - routine and progress: a grid whose filled cells join into ribbons or rings
- **Color**: if the subject has colors of its own (food, plants, sea, a city,
  a craft, a brand), they lead, pushed to a clear and particular shade; if
  not, use a palette below. One color dominates, one supports, one sharp
  accent marks what matters; neutrals lean toward the dominant hue. Use it in
  large flat fields and carry it down the page, so the page is one piece.
  Pale blue-grey or off-white with a timid blue or teal is the machine
  default: commit instead, to pure white, a deep tone or a real color. Text
  is plainly dark on light or light on dark, small labels included, never
  over a pattern. Name each color as a token with a light and a dark value
  (see [frame.md](frame.md)); the dark theme is the same idea at night.
- **Type**: from the subject's own lettering where it has one (any Google
  Fonts family), otherwise a palette below. Four sizes: titles 28-40px on a
  phone (up to 52px in the column) with a line height near 1.1 and slightly
  tight tracking for Latin; only one hero number goes larger; body 16-17px;
  nothing below 13px. Labels in sentence case. Contrast weights as well as
  sizes; tabular figures where numbers line up. When nothing in the subject
  calls for a face, use the system's: `-apple-system, "Segoe UI", Roboto,
  sans-serif`, with the CJK face named per language through `:lang()`
  ("PingFang SC", "PingFang TC", "Hiragino Sans"), so Japanese kanji are not
  drawn in Chinese forms.
- **Layout**: the first phone screen is one finished composition with no
  holes: title, then the finding or the working thing and the picture. In
  the 920px column use the width: text beside its graphic, two or three
  columns where they fit, each section with its own shape, never a narrow
  column beside emptiness, and columns side by side ending at about the same
  depth. Group by space and alignment first; panels (a tinted surface, a fine
  edge) are for controls, forms and chart blocks, not every block.
- Before building, compare the plan with what you would produce for any
  similar page. Revise any part that is generic, then follow it exactly. Do
  not describe the plan to the person; one plain sentence about the
  direction at most.

## When the subject has no look of its own

Business, money, software, data and office work (the companies being
compared do not count) all come out white with one accent. Take one of these
palettes instead, whatever its name: its faces, its ground and color fields
as written, and the spirit of its layout. Anything with a world of its own, a
named mood or the person's brand ignores them.

- **Ledger.** Type: IBM Plex Sans 600 + IBM Plex Sans, figures in IBM Plex
  Mono. Color: paper `#fbfaf6`, ink `#15140f`, ledger green `#0e6b4c`
  leading, a red `#c53a1f` only for what fell; night `#11140f`. Layout: the
  ruled table or the chart is the picture, the verdict in the margin beside
  it.
- **Signal.** Type: Manrope 800 + Manrope. Color: white, ink `#0c1222`,
  cobalt `#2546ff` leading in a full-width band, coral `#ff6a45` for the one
  thing to act on; night `#0a0e19`. Layout: one wide chart band across the
  top, the figures that explain it in a row under it.
- **Field notes.** Type: Archivo 800 + Archivo. Color: sand `#ece6da`, ink
  `#1b1a17`, olive `#5d6b2f`, signal orange `#f05a1a`; night `#161511`.
  Layout: a timeline or route that runs down the page, each section hanging
  from it.

For Chinese or Japanese text keep the palette's colors and Latin face for
figures, and set the text in Noto Sans SC, TC or JP (Noto Serif for a calm,
formal page) with the system fallback above.

## Drawing

Few confident shapes, large enough to crop; one light direction, each form
with a shadow side and a lit edge; three to five depth layers, far ones
paler; two-stop gradients between neighbouring hues for sky, water, glass
and metal; curves, not only rectangles. Richness comes from repetition
(define once, stamp with `<use>` or a loop, vary size, angle and tone with a
seeded random). A shape that carries no information and is not part of the
picture is left out, and none sits under text.

## Looks to avoid

Unless the person asks for them, the marks of a machine-made page: tracked
capitals or monospace eyebrows over headlines; a short rule above the
headline; 01/02/03 on sections that are not a sequence; dot-separated meta
lines; one colored or italic word in a headline; a colored bar down the side
of rounded cards; the same rounded card and big soft shadow on every block;
rows of identical bordered stat tiles that are not the point of the page;
warm cream with a serif and a rust or forest accent; navy or black with
amber or neon; purple-to-blue gradients; emoji as icons or section markers;
everything centered. Few words, plain and specific, no slogans.
