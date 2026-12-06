# The frame a webpage note lives in

dodojo shows the page in a locked sandbox inside a Note. The same file must
also open on its own in any browser. Build around these limits instead of
detecting them.

## Skeleton

```html
<!doctype html>
<html lang="en">           <!-- the page's language -->
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<meta name="dodojo-page-id" content="PAGE-ID">
<meta name="dodojo-page-kind" content="game">
<title>WHAT THIS PAGE IS</title>
<style>
/* IDEA     the real thing from this subject's world the page behaves like
   PICTURE  the one large graphic made for this page (for a game: the play area)
   COLOR    ground, ink, two or three working colors, in light and dark
   TYPE     display face + text face (+ figures face)
   LAYOUT   the first phone screen, and the 920px column */
/* The values below are placeholders showing where each token goes.
   Choose every color for the subject; never keep these. */
:root {
  --paper: var(--dodojo-bg, #f5f5f4);
  --panel: var(--dodojo-surface, #ffffff);
  --ink: var(--dodojo-fg, #1c1c1c);
  --soft: var(--dodojo-muted-fg, #5f6061);
  --line: var(--dodojo-border, rgba(28, 28, 28, .12));
  --accent: #345;             /* the subject's own color */
  --accent-ink: #fff;         /* text on the accent */
}
:root[data-dodojo-theme="dark"] {
  --paper: var(--dodojo-bg, #131313);
  --panel: var(--dodojo-surface, #1c1c1c);
  --ink: var(--dodojo-fg, #ececea);
  --soft: var(--dodojo-muted-fg, #a2a3a4);
  --line: var(--dodojo-border, rgba(236, 236, 234, .12));
  --accent: #9ab;
  --accent-ink: #111;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-dodojo-theme]) {
    --paper: #131313; --panel: #1c1c1c; --ink: #ececea; --soft: #a2a3a4;
    --line: rgba(236, 236, 234, .12); --accent: #9ab; --accent-ink: #111;
  }
}
[hidden] { display: none !important; }
img { max-width: 100%; height: auto; }
body { margin: 0; padding: 16px; background: var(--paper); color: var(--ink);
  font-family: var(--dodojo-font-sans, system-ui, -apple-system, "PingFang SC", "Noto Sans SC", sans-serif); }
/* On dodojo's full-screen game view the root says data-dodojo-screen="full"
   ("page" in a Note): fill the screen there. See "Fill the full screen". */
.full-only { display: none !important; }
:root[data-dodojo-screen="full"] .full-only { display: grid !important; }
:root[data-dodojo-screen="full"], :root[data-dodojo-screen="full"] body { height: 100%; overflow: hidden; }
:root[data-dodojo-screen="full"] body { padding: 0; } /* and the scene's own background, to the edges */
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }
</style>
</head>
<body>
  <!-- real content here: the play area, then a controls row that ends with
       <button class="icon full-only" id="btnRules" type="button" aria-expanded="false" aria-controls="rules">
         <span aria-hidden="true">?</span><span class="sr">How to play and settings</span></button>
       then what is read, in <div class="read" id="rules" tabindex="-1"> starting with a
       <button class="full-only rules-close" id="btnRulesClose" type="button">
         <span aria-hidden="true">✕</span><span class="sr">Close</span></button>
       (each .sr in every language the page speaks) -->
  <script>
  // Outside dodojo, show the attached photos from the folder beside the page.
  if (!window.dodojo) document.querySelectorAll('[src^="attachment:"]').forEach(el => { el.src = el.getAttribute('src').slice(11); });
  </script>
</body>
</html>
```

- `color-scheme` with `dark` tells dodojo the page follows the app's light
  and dark. dodojo then sets `data-dodojo-theme="light"` or `"dark"` on
  `<html>` and supplies its palette as `--dodojo-bg`, `--dodojo-fg`,
  `--dodojo-surface`, `--dodojo-muted`, `--dodojo-muted-fg`,
  `--dodojo-border`, `--dodojo-accent`, `--dodojo-accent-fg`,
  `--dodojo-radius`, `--dodojo-font-sans` and `--dodojo-font-mono`.
- Build neutrals on those variables, always with your own fallback, so the
  page sits naturally in the app and still looks finished on its own. Put the
  subject's accent on top.
- Dark values go twice: under `:root[data-dodojo-theme="dark"]` (inside
  dodojo, which may differ from the system setting) and under
  `prefers-color-scheme: dark` guarded by `:root:not([data-dodojo-theme])`
  (on its own).
- `dodojo-page-id` (letters, numbers, dots, underscores, hyphens) names the
  page's saved state. Keep it when you revise the page.
- `dodojo-page-kind` `game` says the page is a game. On a phone or tablet
  dodojo then shows it in the Note as a preview that one tap opens on a screen
  of its own with no bar, the page edge to edge (Back and Play together float
  over its top corners), and marks the page's root `data-dodojo-screen="full"`
  there ("page" in a Note) so it can fill that screen; the edges do not navigate, the screen stays on, and a held finger
  does not select text or raise a menu, nor do two quick taps zoom (text
  fields still select). On a computer it plays in the Note. Without the meta
  the game is shown as an ordinary page that scrolls with the Note.
- The closing script is the only line that cares where the page runs; keep it
  last.

## Fill the full screen

On the full-screen game view (a phone or tablet after one tap, or Play full
screen on a computer) the root carries `data-dodojo-screen="full"` and
`window.dodojo.screen` is `"full"`. In a Note it is `"page"`, and on its own
in a browser there is no attribute: both keep the stacked layout. Under
`:root[data-dodojo-screen="full"]`:

- No page padding or max-width; `html` and `body` 100% tall with
  `overflow: hidden`. Nothing scrolls the page: only the sheet, or a panel
  that must (a long scene, a setup list) inside itself.
- The play area as large as the screen allows and centred. Its height is the
  screen less everything stacked with it: 56px at the top, any status strip
  or line under the board, and about 84px for the floating controls row. A
  bare square board is `width: min(100vw, calc(100vh - 150px))`; with a
  status strip and a line under it, nearer 230px. A fixed shape that is not
  square multiplies by its ratio: `min(100vw, calc((100vh - 230px) * 1.6))`
  for a 1.6:1 board. A field that draws any shape may take the whole screen.
  Check the resize code first: a script that sizes a grid to its column with
  a cap of its own (44px a cell) keeps it small until the cap is lifted here,
  for instance with a wrapper that has `container-type: size` and a cell size
  worked out in CSS.
- The scene's own background runs on past the play area to the edges (the
  sky above, the sea below, the felt of the table), never a card on the
  page colour.
- The controls row floats over the bottom: `position: fixed; left: 14px;
  right: 14px; bottom: 28px`, see-through buttons that read on the scene.
- Keep about 56px at the top left and right free of anything to tap: dodojo's
  Back and Play together sit there. A status strip or standings bar goes
  under them (`top: 56px`). From 720px wide a centred column already clears
  the corners and may start 8px from the top.
- What is read rather than played (how to play, settings, records, rules)
  goes behind a `?` at the end of the controls row and opens as a sheet from
  the bottom, about 60% tall, scrolling inside, with a `✕` at its top. On a
  wide screen the sheet stays a centred column. A language switch moves into
  the sheet, at its top: hide the in-page one in full screen and put a second
  copy there (switch buttons wired with `querySelectorAll` work as they are;
  a `.full-only` row of them needs `grid-auto-flow: column`). Mark anything
  in the sheet that starts play (a level, a day, Play, a new game with these
  settings) with `data-close-sheet`, so the game does not open behind it.

```css
:root[data-dodojo-screen="full"] .read { display: none; }
:root[data-dodojo-screen="full"].rules-open .read {
  display: grid; position: fixed; bottom: 0; max-height: 62%; z-index: 20;
  left: max(0px, calc(50% - 340px)); right: max(0px, calc(50% - 340px));
  overflow: auto; overscroll-behavior: contain; padding: 18px 18px 40px;
  /* the page's own background and text colours, whatever it names them */
  background: var(--paper); color: var(--ink); border-radius: 18px 18px 0 0;
  box-shadow: 0 -14px 40px rgba(0, 0, 0, .35); touch-action: pan-y; user-select: text;
}
:root[data-dodojo-screen="full"] .rules-close {
  position: sticky; top: 0; justify-self: end; align-self: start; z-index: 1;
  width: 44px; height: 44px; margin: -6px -6px -50px 0; place-items: center;
}
```

```js
// The sheet: ? and ✕ open and close it, Escape closes it, and a tap outside
// puts it away without also making a move.
(function () {
  const root = document.documentElement, open = document.getElementById("btnRules"),
    shut = document.getElementById("btnRulesClose"), read = document.getElementById("rules");
  if (!open || !read) return;
  const showing = () => root.classList.contains("rules-open");
  const set = on => {
    root.classList.toggle("rules-open", on); open.setAttribute("aria-expanded", String(on));
    if (on) { read.scrollTop = 0; (shut || read).focus({ preventScroll: true }); }
    else if (read.contains(document.activeElement)) open.focus({ preventScroll: true });
  };
  open.addEventListener("click", e => { e.stopPropagation(); set(!showing()); });
  if (shut) shut.addEventListener("click", e => { e.stopPropagation(); set(false); });
  read.addEventListener("click", e => { if (e.target.closest("[data-close-sheet]")) set(false); });
  // Cancelling pointerdown does not cancel the click that follows it, so the
  // tap that closes the sheet swallows that click too (or a button under the
  // sheet would still start a run). A tap that turns into a drag has no click:
  // every pointerdown starts afresh, so the next real tap is never eaten.
  let swallow = false;
  document.addEventListener("pointerdown", e => {
    swallow = false;
    if (showing() && !read.contains(e.target) && !open.contains(e.target)) { e.preventDefault(); e.stopPropagation(); swallow = true; set(false); }
  }, true);
  document.addEventListener("click", e => { if (swallow) { swallow = false; e.preventDefault(); e.stopPropagation(); } }, true);
  document.addEventListener("keydown", e => { if (e.key === "Escape" && showing()) { e.preventDefault(); e.stopPropagation(); set(false); } }, true);
})();
```

Only `pointerdown` and `click` are stopped: a game that moves on `pointerup`
or `touchend` alone also ignores a touch that began while the sheet was
open. Give `?` and `✕` spoken names in each of the page's languages, with
the mark itself `aria-hidden` (see the skeleton). Check the page both ways
before saving: open it, then set `data-dodojo-screen` to `"full"` (390×790,
360×700 and 1024×740) and to `"page"`, and look at both.

## Rules

- **One self-contained file.** CSS and JavaScript inline. Libraries only from
  cdnjs.cloudflare.com, cdn.jsdelivr.net, unpkg.com, esm.sh,
  cdn.tailwindcss.com or code.jquery.com, pinned to an exact version at least
  two weeks old, loaded before the script that uses them. Stylesheets only from
  those and Google Fonts (fonts.googleapis.com, with its font files from
  fonts.gstatic.com). Any other host is blocked. Use a library only when it
  does substantial work (a chart, a date library).
- **Pictures are attachments.** Images, video and audio from other websites do
  not load. Download what the page shows, keep it in the folder beside the
  page, and refer to it as `src="attachment:<file name>"`. Never base64-inline
  photos, never hotlink. Give every image alt text and fixed dimensions or an
  `aspect-ratio`, and credit photos you did not take in small text.
- **Nothing live.** No requests except to the CDNs above: no weather, traffic,
  exchange-rate or other APIs. Put the facts in the page with the date you
  checked them, and link to the live source.
- **Nothing that leaves the page.** No iframes, embeds, map widgets, forms that
  submit anywhere, downloads, print, `alert`/`confirm`/`prompt`, `localStorage`
  or `sessionStorage` (they throw inside dodojo), and never set `location`.
- **Remembered state.** Put `data-dodojo-key="<name>"` on an input, textarea,
  select or checkbox and dodojo keeps its value for the Note's owner and puts
  it back when the page opens. A checkbox keeps `true`/`false`; give every
  radio in a group the same key and dodojo keeps the checked one's `value`.
  For anything else (a custom segmented control, a timer's last setting):
  - `window.dodojo?.getState()` returns the saved values at once (an object);
  - `window.dodojo?.setState({ name: value })` saves and returns a Promise
    (keys of letters, digits, `.`, `_`, `:` or `-`; values are strings up to
    4000 characters, numbers, booleans or null; about 32 KB in all);
  - `window` receives a `dodojo-state-change` event, `detail` holding all the
    values, when they change while the page is open (from another device,
    say). Read `getState()` at start and listen for the event as well.
  Outside dodojo `window.dodojo` is undefined and the values last for the
  visit only, so guard every call with `?.`.
  The page's own `setState` does not send `dodojo-state-change` back to
  it: the event comes only for a change from outside (another device, a
  team member, a conditional write that lost). So render from your own
  variables after you save, and let the listener only redraw, never save.
  `data-dodojo-key` fields are filled once the page has loaded, just before
  `window` receives `dodojo-ready`; script that depends on them reads
  `getState()` at start and draws again on that event.
- **Whose state.** Each person keeps their own values: the Note's owner, and
  anyone else signed in to dodojo who opens it (by its link, saved, or
  shared with them), whose values are theirs alone and never the owner's;
  someone not signed in keeps their changes for the visit. So a best score
  or a level reached is the player's own: keep it in the page's state as for
  the owner. In a dodojo **team space**
  the values are the team's: everyone who can edit the Note changes the same
  values and sees each change live. `window.dodojo.viewer` is `{ id, name }`
  for whoever is looking, or null (the id is the same for one person on every
  device and differs on every Note); `dodojo.writable` is false for someone
  who may only watch. `setState(patch, { expect: { name: value } })` writes
  only while each named value is still that (null = absent) and resolves
  false otherwise, the page already holding the current values.
- **This person's own settings.** A setting that belongs to the person on
  this device rather than to the page (a language, sound on or off, a tip
  they closed) goes in `window.dodojo.device`, which dodojo keeps on their
  device for this page only, never syncs and never shows anyone else:
  `device.get(key)` returns it at once (any JSON value, or null),
  `device.set(key, value)` keeps it and returns a Promise that resolves true
  once kept (false where nothing can be kept, such as a cover; the value
  still lasts for the visit), `set(key, null)` forgets it, and
  `device.keys()` lists the keys; at most 8 KB per page. Where
  `window.dodojo?.device` is missing (an older app), keep it in memory.
- **Several players on their own devices.** A game for several people uses
  `window.dodojo.game`; never keep seats, turns, rounds or restarts in the
  page's own keys.
  ```js
  const game = window.dodojo?.game?.({ seats: ["A", "B"], fresh: round => ({ board: "" }) });
  ```
  `game.state` holds `seats`; `players` (`{ id, name }` or null per seat);
  `mine`; `status` (`"seating"`, `"playing"` or `"over"`); `round`; `first`
  (the seat that starts this round, which moves on every round); `turn`;
  `myTurn`; `winner` (a seat or `"draw"`); `restartBy`; `spectator`; and
  `alone` (true when one device plays every seat). Besides `seats` and
  `fresh`, `dodojo.game` takes `first: round => seat` (who starts each
  round), `min`, `patience` and `waiting` (below). The calls are `sit(seat)`,
  `leave(seat)` (between rounds only), `move(patch, { next, winner })`
  (`next` is a seat; without it the turn goes to the next seat taken, in
  seat order),
  `update(patch, { turn })` (a change outside a turn: an undo the rules allow,
  or the end of a race), `resign(patch)`,
  `restart()` (at once when the round is over or nobody else plays; mid-round
  it asks the others) and `answerRestart(yes)`. Each resolves true, or false
  when someone acted first (the page then already holds the current state: say
  so and redraw); `onChange(listener)` follows every change. Write the game's
  own values only through these calls, draw from `game.state`, and say on the
  page whose turn it is, who is waiting for a seat and who asked to restart.
  In a team space, or a game room friends join in the dodojo app by its
  code, its link or its QR code, each player plays from their own device,
  taking the last seat starts the first round, and closing the app does not
  leave the game (a player whose turn it is and who is away hears that it is
  their turn);
  elsewhere one device plays every seat, nobody sits and `fresh` never runs:
  `dodojo.game` is for play on several devices only, so a game passed
  around one phone keeps its own players, turn and round in the page's keys
  (the one place a page does). When `dodojo.game` is missing (an
  older app, or outside dodojo), the game is played on one device.
  A party game for however many come passes `min`:
  `dodojo.game({ seats: ["p1", …, "p8"], min: 2, … })` (at most 8 seats).
  Then `game.state.seated` lists the seats taken, `ready` says enough have
  sat, `canStart` says this person may start, and `start()` begins the round
  for those seated; turns go round the seats taken. Someone who arrives
  mid-round cannot sit (`sit` resolves false while a round is playing):
  remember that they asked and sit them from `onChange` once the round is
  over. Up to eight people play on their own phones; a bigger group passes
  phones. A seat shows the moment it is taken, so never let Join turn into
  Start under the same finger: put Start elsewhere, or ignore taps on it for
  about a second after this person's seat appears (simulated phones: a
  double tap on Join started the game for everyone, four times in four). An app whose `game.state.min` is
  undefined predates this: play on one device there. Keep each person's own
  choices (language, sound) out of keys everyone reads: keep them with
  `dodojo.device`, and where that is missing (an older app) in memory or
  under a key named with their viewer id (`"pref:" + dodojo.viewer.id`).
  In detail, as the runtime does it:
  ```js
  game.state === {
    seats: ["A", "B"],
    players: { A: { id: "k3f…", name: "Mia" }, B: null },  // keyed by seat
    me: { id: "k3f…", name: "Mia" },                        // dodojo.viewer, or null
    mine: ["A"],               // the seats this person holds
    shared: true,              // a team space
    status: "seating",         // "seating" | "playing" | "over"
    round: 0, first: null, turn: null, myTurn: false,      // turn: a seat
    winner: null,              // a seat, "draw" or null
    restartBy: null,           // the seat that asked for a restart
    spectator: false, alone: false,
    patience: 60,              // seconds the round waits on someone
    movedAt: null,             // when the game last moved on (ms), or null
    waiting: [],               // the seats the round waits on now
    idle: { A: 0 },            // whole seconds since each seat taken acted
    canTakeOver: false,        // this person may play the waiting turn
    canVacate: [],             // seats this person may free
  };
  ```
  - The game's own values (the board, the moves) are ordinary page keys:
    `fresh(round)` returns them, they are written when a round starts, and
    the page reads them with `getState()`. `move(patch, …)` and
    `update(patch, …)` write the page keys in `patch` together with the
    turn, so a result or a record can go in the same `move` as the winning
    move.
  - In a team space `status` is `"seating"` until every seat is taken
    (nobody can move); the last `sit` deals round 1 with `fresh(1)`, which
    runs with that seat already in `game.state` (deal from
    `game.state.seated`; with `min`, a full table still waits for
    `start()`), and the first seat (`seats[0]`, or what `first(round)` returns) moves first. The
    first seat moves on by one every round. Outside a team space round 1 is
    playing at once and `myTurn` is always true: the page moves for every
    seat.
  - A computer opponent is a seat the page moves for: outside a team space
    call `move` for it after the person's move; in a team space the person
    sits in both seats (then `alone` is true) and their device plays the
    computer's.
  - `update` works only while a round is playing: once `move` ends it with
    a winner, the round stays over, so offer review and play again rather
    than undo.
  - `onChange` listeners run after each of the page's own calls (and again
    if one is refused) and on every change from another device.
  - A phase where everyone acts at once (answers, votes): each player
    writes only their own key with `setState`, conditional on the round
    being on (`{ expect: { "g:round": round, "g:over": false } }`), never
    through `move` or `update` (their condition on the move counter would
    make players writing at the same moment refuse each other). Any seated
    device ends the round once all have answered or the clock ran out, with
    `game.update({ ...result, "g:over": true, "g:winner": seat })`; an
    answer that lands at the very moment it ends may be left out of the
    result, so count from the state that device holds.
  - Clocks: on several devices a clock runs from a time on the clock kept
    in the state (or `game.state.movedAt`) and never pauses, since it is
    everyone's; on one device passed around, it pauses with the page.
- **Someone who walks away.** Closing the app is not leaving, so a round
  can wait forever on a player who has gone. `dodojo.game({ …, patience:
  60 })` lets the others act once the round has waited that many seconds on
  someone (60 by default; keep it at 30 or more, as phones' clocks differ by
  a second or two and now and then by more). `game.state.waiting` lists the
  seats the round waits on: the one whose turn it is, unless the page passes
  `waiting: state => seats` for a phase where everyone acts at once (those
  who have not voted yet, by the page's own keys from `getState()`); it
  returns a list of seats, and anything else means the default.
  `game.state.idle` gives each seat's seconds since it last did anything or
  was last asked to, and `canTakeOver` and `canVacate` (a list of seats) say
  what this person may do now; `onChange` runs when they change, from a
  timer on this device, with nothing written.
  - Show it on a fixed-height line under the play area, or in the status
    strip when it fits («Ana has been away 1:12», counted on a local timer
    from `idle`), with Play for Ana. In a turn: `game.takeOver(patch, {
    next, winner })` makes her move, which the page chooses (its computer
    opponent's move, or a pass), and the turn moves on as with `move`
    (`canTakeOver` is true only while the round waits on the turn alone).
    In a phase where everyone acts at once, playing for her is writing her
    a blank answer, offered while `canVacate` lists her:
    `setState({ ["vote:" + seat]: "skip" }, { expect: { ["vote:" + seat]:
    null, "g:round": round, "g:over": false } })`.
  - Add Free the seat: `game.vacate(seat, patch)` between rounds frees it,
    and mid-round counts as her resigning, so with `min` the round goes on
    while enough remain (the turn passes on if it was hers; `patch` tidies
    the page's own keys, such as her hand or her vote, or moves the phase on
    or calls the round off when she held its secret) and otherwise it ends
    with no winner: say that too few are left and offer the next round.
  - Between rounds `canVacate` only says that nothing has moved and the seat
    has written nothing for `patience`: someone who only watches or guesses
    looks the same as someone who left. Offer Free the seat between rounds
    only for a seat the round had to play around (mark it when you skip or
    play for them), never for everyone quiet.
  - Both resolve false when she acts first or someone else got there first.
    Any write a seated player makes, through the game or `setState`, counts
    as being there; nothing is written on a timer to stay seated. Where
    `game.takeOver` is missing (an older app), offer neither.
- **A race ranked live.** Every game scored by points or time (an arcade
  run, a puzzle against the clock, a quiz) is also raced by friends in a game
  room or a team space, each on their own phone, with live standings and
  names. Build it into the first version, never as an extra for later: a game
  without one, opened in a room, puts everyone's runs into one nameless best. It uses
  `dodojo.game` for seats and rounds only, never turns, and runs only where
  `game.state.shared` is true and `game.state.min` is a number; elsewhere,
  the owner's own Note included, the one-person game stays as it is. A
  one-person game opened in a team space or a room is shared by everyone
  there, so there it is a race, never one save everyone overwrites. Keys
  under `g:` belong to `dodojo.game`; `game.state.round` is a number.
  ```js
  const SEATS = ["p1", "p2", "p3", "p4", "p5", "p6", "p7", "p8"];
  const game = dodojo.game({ seats: SEATS, min: 1, waiting: () => [], fresh: () => {
    const patch = { seed: (Math.random() * 2 ** 32) >>> 0 || 1, opensAt: Date.now() + 3500, length: dodojo.getState().pick || 180 };
    for (const s of SEATS) patch["score:" + s] = null;   // nothing carries over from the last race
    return patch;
  } });
  const race = game.state.shared && typeof game.state.min === "number";
  // Each player writes only their own key, while this race is still on.
  const seat = game.state.mine[0], round = game.state.round, { id, name } = game.state.players[seat];
  dodojo.setState({ ["score:" + seat]: JSON.stringify({ round, id, name, score, done, run }) },
                  { expect: { "g:round": round, "g:over": false } });
  // When every seated player is done, or 8 s after the clock, any seated device ends it, once.
  game.update({ "g:over": true, "g:winner": topSeat /* or "draw" */, ["wins:" + topId]: wins + 1 });
  ```
  - Between races (`game.state.status` is not `"playing"`): Join (`sit`
    the first free seat; when it resolves false someone took it, so try the
    next; during a race `sit` always resolves false, so someone arriving
    then watches and joins the next one), the names of those seated, a
    length that suits the game in a shared key every device shows and
    `fresh` copies (`pick` above; two, three or five minutes for an arcade
    run), and Start for anyone seated (`start()`; after a race `restart()`,
    which starts the next at once because the race is over).
  - `fresh` makes the race the same for everyone: one seed for the pieces,
    words or puzzles in the same order, and when play opens as a time on
    the clock (a three-second count). Phones' clocks agree to about a
    second; a device that first sees the race more than four seconds before
    it opens counts from its own `Date.now() + 4000`.
  - Never write a player's score through `move` or `update`: their condition
    on the move counter would make players writing at the same moment refuse
    each other. `g:over` is false while a round is on, so a score that
    arrives after the race has ended is refused instead of changing the
    result. Write when the score changes, at most about once a second, and
    at once when the run ends: a page takes in other devices' changes once
    its own writes have landed, so a page that writes all the time falls
    behind. `run` holds enough of the play (the board, the
    pile) to carry on if the app reopens, within 4000 characters.
  - Read every seat's key for this round (skip one whose `round` does not
    match: it is from an earlier race) and take each player's id and name
    from the key itself, so someone who sits out after a race stays in its
    result. Show the standings in one row above the play area, sorted, the
    player's own entry always in view and finished players marked. A race
    never pauses: the clock is everyone's.
  - `update` is conditional on the move counter, so when two devices end
    the race at once only one ending counts. `topId` is the winner's player
    id (it fits in a key); a draw counts no win. Every device draws the
    result from the players' keys: places, names and scores, a tie-break the
    page states, wins across the evening by player id (they stay with the
    person, not the seat), Play again, the next length and Sit out
    (`leave()`).
  - Rankings belong to the room or the team. There is no ranking across
    rooms or across dodojo; never promise one.
- **Asking twice without `confirm()`.** A control that throws work away
  (restart, a new game mid-round) changes its label on the first tap ("Tap
  again to restart") and acts on a second tap within about three seconds,
  or acts at once and offers undo.
- **No device features.** Camera, microphone, location, clipboard, screen
  wake lock and vibration are not available inside dodojo. Do not build on
  them; guard any optional use with `try`.
- **Links.** Ordinary `<a href="https://…">` links with text that says where
  they go. dodojo opens websites in the browser and map links in the Maps app.
  `mailto:`, `tel:`, `javascript:` and relative links open nothing. Link a place
  as `https://www.google.com/maps/search/?api=1&query=<place, city>`.
- **The Note scrolls, not the page.** Size by content: no `100vh`, no
  full-screen layouts, no `position: fixed` or `sticky` (they stick to the top
  of the page, not the screen). Do not repeat the Note's title as a big header;
  dodojo shows it above the page. Start with what the page is for.
- **The first screen is the cover.** The library card shows the top square of
  the page (about 400 × 400 CSS px). Make it worth seeing: a strong image or a
  typographic opening with the key facts, never a blank band, a spinner or a
  "loading" state. Nothing waits at `opacity: 0` for an observer.
- **Text without script.** An app that cannot run scripts shows the page's
  plain text instead, and search reads that text. Keep the content in the HTML
  and use script for behavior. Script may switch what is shown and rewrite
  numbers that depend on input (a calculator's results, a schedule's grams),
  but every step, row and sentence is written in the HTML.
- **Size.** Keep the file well under a few megabytes; photos are separate
  files.

## Testing with a stand-in

Outside dodojo, test the page with a stand-in for `window.dodojo` installed
before the page's script runs (Playwright's `addInitScript`). Set the theme
attribute once `<html>` exists, not in the init script itself, where
`document.documentElement` may still be null.

```js
await page.addInitScript(({ saved, theme }) => {
  const state = { ...saved };
  window.__saved = [];
  window.dodojo = {
    getState: () => ({ ...state }),
    setState(patch, options) {
      if (options?.expect && Object.entries(options.expect).some(([k, v]) => (state[k] ?? null) !== v)) return Promise.resolve(false);
      Object.assign(state, patch); window.__saved.push(patch); return Promise.resolve(true);
    },
    viewer: null, writable: true,
  };
  if (theme) document.addEventListener("readystatechange", () => document.documentElement.setAttribute("data-dodojo-theme", theme), { once: true });
}, { saved: { /* a position to start from */ }, theme: "dark" });
```

Test a race with several pages sharing one state: a stand-in whose
`setState` checks `expect` against the shared values, and which sends every
change to every page as `dodojo-state-change`. Try three players joining at once, taps during the count, the
standings following, a player who reopens the page mid-race, one who leaves
for good, one who sits out after the race, and the same result with one win
on every page.

`scripts/shoot.mjs` installs the same stand-in: `--state '<json>'` opens the
page on a saved position, and `--dodojo-theme` sets `data-dodojo-theme` as
dodojo does instead of relying on `prefers-color-scheme`.
