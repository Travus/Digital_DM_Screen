# Working on this project

Rules for an AI assistant picking this up cold. Most of these are bugs that have
already been paid for once.

**A PR that invalidates a paragraph in this file updates that paragraph.**
Documentation is not a separate task queued behind the work.

Rationale lives next to the code it governs. Where a rule here has a fuller
explanation in a comment, this file states the rule and the comment carries the
argument — so if you are about to change something, read the code's own notes
first. Humans setting up should read CONTRIBUTING.md instead of this file.

## What it is

A tiling digital DM screen for tabletop RPGs. Electron + React + TypeScript.
The window splits into arbitrary panes; each pane holds a *module*; the whole
arrangement — including every module's settings and live contents — saves to a
`.dmscreen` JSON file. Audience is one DM and a few friends, not a product.

## Hard rules

**The toolchain runs in Docker, and that is the supported setup.** It needs
nothing installed beyond Docker. Node 24, the version the image pins, also runs
the same scripts directly — see CONTRIBUTING.md. Work with whichever the person
you are helping has set up, and do not install Node on a machine that lacks it.

```sh
docker compose run --rm build npm install       # after dependency changes
docker compose run --rm build npm run check     # format + lint + typecheck + test
docker compose run --rm build npm run build     # typecheck + bundle
docker compose run --rm smoke                   # headless render check
```

CI installs Node and builds natively, one runner per platform — see CI below.

**Verify UI changes by looking at them.** `docker compose run --rm smoke`
screenshots the built app into `release/smoke/*.png`. Read those images. This has
caught bugs typechecking could not: a panel not filling its container, a font
hijacking digits, a list that silently ignored clicks. Assertions cover what is
on screen; whether it *looks right* is still eyes only.

## Architecture

- `src/shared/` — types and the layout tree, used by both main and renderer.
- `src/main/` — window, native menu, file dialogs, recents, session autosave.
- `src/preload/` — the `window.dmscreen` bridge. Sandboxed; only uses
  `contextBridge` and `ipcRenderer`.
- `src/renderer/src/modules/` — one file per module, registered in
  `registry.ts`. Adding a module needs nothing else: persistence, the picker,
  fullscreen and the settings drawer all come from the host.
- `src/renderer/src/components/ReferenceList.tsx` — the shared searchable card
  list behind Conditions, Player Abilities and Diseases.
- `src/renderer/src/components/MarkupText.tsx`, `MarkupTextarea.tsx` and
  `markupKeys.ts` — the shared bold/italic surfaces behind Table and Notes.
- `src/renderer/src/lib/dieSolid.ts` — the dice as geometry rather than as
  pictures: every solid's faces, where each one sits, and how lit it is.
- `src/renderer/src/lib/bigDice.ts` — what Big Dice throws and how many solids
  that puts on screen. Percentile as a physical pair, advantage as two d20s
  with one discarded. Kept out of `lib/dice.ts`, which is the expression
  language and shares nothing with it.
- `src/main/imageStore.ts` — the files the Image module is allowed to display,
  and the ids the `dmscreen-image://` handler serves them under.
- `src/main/document.ts` — the layout document, and the one copy of it that
  outlives a window.
- `src/main/windowBounds.ts` — where a window opens, as arithmetic about
  rectangles.
- `src/main/smoke.ts` — the smoke harness's half of the app, inert unless
  `DMSCREEN_SMOKE_SHOT` is set.
- `src/renderer/src/layout/WindowsMenu.tsx` — the window switcher beside the
  layout name.

A layout is a list of **windows**, each with its own n-ary tree over one shared
pool of panels. In a tree a `split` holds any number of children in a row or
column, with `sizes` as flex weights, and a `panel` leaf points at an entry in
`doc.panels`. All tree operations are pure functions in `src/shared/layout.ts`
and take a `root`, so none of them knows windows exist.

## State

**The document lives in main, and a renderer holds a view of it.**
`src/main/document.ts` is that copy. Save, Save As, New and Open all run there,
along with the unsaved-changes prompt the last two ask first, so a renderer's
file commands are four thin invokes. It used to live in the store, with main
mirroring the two fields the close prompt needs — which works while there is
exactly one renderer and stops working the moment there are several, because a
document spanning several windows has no renderer entitled to call itself the
copy that gets written.

**A renderer is still authoritative for what the document contains**, and
publishes every mutation as it makes it. Not on a timer: the debounce in front of
this guarded the *disk*, and that one is still there in `scheduleSession`.
Debouncing the message too would only buy a window in which main's copy is behind
the screen — and main's copy is the one a save reads, so Ctrl+S landing inside it
would write the document as it stood a moment ago, with nothing on screen to say
so.

**`dirty` is set locally and cleared by main.** The dot beside the layout name is
the app acknowledging a keystroke, and an acknowledgement an IPC round trip late
is one the eye catches — so `mutate` sets it without waiting. The two cannot
fight, because only a save clears it. Adopting a document from main goes through
`set`, never `mutate`: catching up is not an edit, and publishing it back would
echo.

**A running timer is stopped on the way back in.** A timer stores the wall-clock
instant it started and derives the rest, so the arithmetic cannot tell time the
app was running from time it was shut — quit with one going and a session timer
reads nineteen hours the next morning, while a five-minute countdown has long
expired. `session.json` therefore carries `savedAt`, the last moment the app is
known to have been alive, and `pauseRunningTimers` in `src/main/timers.ts` banks
every running clock up to it and stops it. Opening a `.dmscreen` takes the same
correction from the `updatedAt` the file already carries. With no usable stamp
the clocks are left alone: every guess available discards time the timer really
did count.

It runs in **main**, which makes it the one piece of module-specific knowledge
outside `modules/`. A renderer fixing its own copy would leave main's
uncorrected, and main's copy is what a save reads — so Ctrl+S after launch would
write back the state just corrected. Here it also happens once, before the first
window exists, rather than once per window showing the panel.

**Every path that ends in the app going away flushes the session.** On "Save and
quit" the process exits within milliseconds, so a pending debounce never fires
and `session.json` keeps the pre-save snapshot — including `dirty: true`. The
layout file was always written correctly there; the next launch simply restored a
stale flag and asked to save a document nothing had touched.

**The document crosses to the renderer synchronously**, like the data snapshot
and the keymap, because `restore()` runs before the window exists. An async
restore means a first frame with an empty layout in it and the real one arriving
over the top. It is also parsed rather than trusted: the renderer no longer gets
a chance to reject `session.json`, and a malformed tree arriving at preload is a
renderer that cannot draw at all.

**The layout format is version 2, and version 1 still opens.** A version 1 file
has one `root` at the top; `parseLayoutDoc` wraps it in a single primary window
called "Main window", under the fixed id `win_main` so that opening the same old
file twice names the same window and its remembered geometry still finds it. The
migration is one way — a version 2 file has no `root`, and an older build rejects
it rather than half-loading it. `examples/starter.dmscreen` stays version 1 on
purpose, so nearly every smoke shot exercises that path; `examples/two-screens.dmscreen`
is the version 2 fixture.

**Panel state is sparse.** `doc.panels[id].state` holds only what the user has
changed; module defaults are merged over it at render time. Anything reading
*another* panel's state must merge over that module's declared defaults — see
`defaultPartyFields()` and `lib/partyLink.ts`. Reading `state.fields` directly is
how the initiative/party sync silently did nothing for every party panel whose
columns had never been opened.

**`defaultState()` must be stable.** It builds the merge base, so minting fresh
ids each call instantly staleness anything that persisted one. `PanelFrame`
caches defaults per mounted module in a **ref**, not `useMemo`, which React may
discard. Module defaults use literal ids (`'tbl_complications'`, not `uid()`).

**The lock covers the names, and is enforced in the store.** `renameLayout` and
`setPanelTitle` refuse while `doc.locked`, beside the guards the tree operations
already carry — a check written into a component is one every later route in has
to remember, and there are four ways to a rename.

**A locked rename field must refuse to *open*, not just to commit.** Guarding
`setPanelTitle` alone leaves a field that focuses, accepts a new name and drops
it on blur, which reads as the app losing the edit rather than declining it —
so `setRenamingNode` refuses too. Only in the opening direction: closing has to
keep working, or locking while a field is already up strands it on screen.

## Windows

A layout is several screens: the laptop being run from, and the television the
players can see. One `.dmscreen` holds all of them, which is what lets a second
window have no Save button — there is nothing separate to save.

**`windows[0]` is the primary, and it is not just the first one.** It carries the
file buttons, and closing it closes the app rather than closing a window — so it
can never be closed or removed, and `setWindowOpen`/`removeWindow` refuse it in
`layout.ts` rather than leaving that to the UI. `window:close` is greyed on it
with the reason, because closing it is Quit and Quit is a different command with
a different key.

**Closing a secondary window keeps it.** `open: false`, panels and all, listed
under a Closed heading in the switcher and reopened from there. A stray close of
the players' screen should not cost the arrangement on it. `pruneOrphanPanels`
therefore walks **every** window including the closed ones — pruning to the open
ones would empty a closed window the moment anything else in the document
changed. The only way to be rid of one for good is the bin on its row, or the
list would only ever grow.

**A quit is not a close.** `shuttingDown` is set before the primary takes the
others down, and a `close` fired under it does not mark anything closed —
otherwise quitting would save a layout whose every screen had marked itself
closed on the way out.

**A window owns its own tiling and the contents of its panels, and nothing
else.** Every renderer holds the whole document and publishes the whole of it
after an edit, and `mergeWindowSlice` reads each message for the part its sender
is entitled to speak for. Adopting an incoming copy wholesale is how the last
message to arrive undoes an edit made next door a moment earlier. The window
list's *shape* — `name`, `open`, adding, removing — is main's, along with the
layout's name and its lock, and all of it changes through commands that come back
to everyone. That split is what makes this conflict-free by construction rather
than merely unlikely to conflict: two windows editing at once write to disjoint
halves.

**A write aimed at another window's panel is forwarded, not applied.** The
initiative tracker pushes AC and HP back into a party panel that is often on the
other screen. `updatePanelState` checks `windowOfPanel` and routes through main to
the owning window, which applies it as its own. Applying it locally would produce
a change the merge silently discards — the reads work either way, which is
exactly what would make that hard to notice.

**Replacing the document brings the screens with it.** New and Open both end in
`announceDocument`, which syncs the windows after it tells them. Secondary ids
are minted per layout, so without that the last layout's players' screen stayed
up drawing a document it was not in, and the new one's never opened until the
stale window was closed by hand.

**Replacement and a peer's edit are different messages.** `document:changed` is
New or Open, and resets what the window was looking at. `document:peer` is the
same document moved by another window, and keeps `maximizedNodeId` and
`activeNodeId` — it arrives on every keystroke next door, so resetting would drop
this window out of fullscreen while someone typed on the other screen.

**Geometry is remembered per machine, in `session.json`, never in the layout.**
Which monitor the players' screen is on is a fact about this desk, and a
`.dmscreen` copied elsewhere would arrive describing displays that machine does
not have. `clampToDisplays` brings a window back when its display is gone —
Electron takes an off-screen position literally, so a window restored onto an
unplugged television never appears, which reads as the app failing to start. A
window merely hanging over an edge is left alone: that is somewhere people
deliberately put windows.

**Maximized is remembered; minimized is not.** The rectangle stored is always
`getNormalBounds()`, so a restored maximized window has somewhere to go when it
is un-maximized, and `maximize()` is called before the first paint so it does not
open at its normal size and jump. Minimizing is left out on purpose: maximizing
is an arrangement someone chose and expects to find again, while minimizing is
"get out of the way for a moment", and a layout that came back with its main
window minimized would read as an app that failed to start.

**A panel can be dragged from one screen to the other, and that swap is main's.**
Neither window owns both trees, so neither may do it: a renderer publishing a
document with the other window's tree changed would have exactly that half
discarded by `mergeWindowSlice`. `swapPanelsInDoc` is the document-level version
of `swapPanelNodes` and runs in main, which broadcasts to everyone including the
sender — both windows changed shape and main is what worked out how.

**The drag payload is `windowId:nodeId`, and main records the drag as well.**
The window half is what tells a drop from the other screen apart from one of this
window's own. The record in main is the fallback, because a drag that crosses
windows goes through the OS rather than through Chromium and a custom MIME type
does not survive that everywhere — the record always does, since only one drag is
ever in flight.

**The menu dispatches to the focused window.** The menu is the application's, so
"Split Right" run from the players' screen has to split a panel there. Dialogs
hang off `dialogParent()` for the same reason.

**New Window and Close Window are on the Layout menu, not a Window menu.** On
macOS "Window" is the system's menu — `role: 'windowMenu'` — and a second one
with the same name is a menu bar with two Windows in it. They are commands about
the layout, which is the menu they are in. They keep their own `Window` category
in the catalogue, which is what the shortcuts editor groups on.

**The theme is relayed through main.** It lives in `localStorage`, which the
windows share, so one opened later already has it. What it cannot do is notice a
change made next door — and a secondary window has no theme control of its own,
so without the relay the players' screen stays dark until it is reopened.

**The switcher is always a dropdown, even with one window.** It was a plain
"+ Add Window" button until a second screen existed and a list after that, which
made it a control that changes what kind of control it is — the row it sits on
stops being somewhere you can aim.

**The secondary bar's name is a rename field, not a label.** It sits where the
layout's name sits on the primary and behaves the same way, because it is the
name identifying the window a DM is looking at. It keeps its own `.window-label`
class rather than borrowing `.layout-name`: they are two different names, and one
selector matching both makes "is this the layout's name" unanswerable from the
DOM — which the smoke shots ask.

**A row renames and deletes, and never closes.** Renaming has a control of its
own because the name's own click closes the menu, so a double-click on it never
landed and the field could not be opened at all. There is no close in the menu:
that is what a window's own frame is for, and a row offering both would be two
similar buttons whose difference is invisible until one of them has lost you a
screen. The bin deletes outright and does not ask; the primary has none, since a
layout keeps one window and closing that one is quitting.

**Every window's title reads window, layout, app.** The primary used to leave its
own name out on the grounds that it *is* the document, which made two windows of
one layout look like two different kinds of thing sitting side by side in the
task bar.

**The page's `<title>` has to be refused, or it wins.** Chromium applies it to
the window the moment the document loads, which is after anything `createWindow`
set — so a window came up called "Digital DM Screen" whatever the layout was
called, and a reopened one came back the same way. `page-title-updated` is
prevented per window; do not delete the `<title>` from `index.html` instead,
since that is what a browser tab and the packaged app's own metadata read.

**A window's name answers to the lock**, like the layout's and a panel's. Guarded
in main's `window:rename`, which is where the command lands, rather than in the
two controls that reach it.

**A secondary window's bar is the mark, the window's name and the switcher.**
Nothing else. A second window is usually the one an audience can see, and app
chrome on it is chrome pointed at the wrong people. The commands it drops are not
lost: the native menu, its accelerators and the action palette all still carry
them, and every one acts on the focused window.

## Moving panels

A panel changes places with the one beside it — dragged onto it, or swapped with an arrow chord — and is resized from the keyboard as well as from the splitter.

**A swap trades `panelId`s, never nodes.** A node id names a *place*: it is what `activeNodeId` and `maximizedNodeId` hold, what the pane's flex weight belongs to, and what React keys the subtree on. Moving the contents instead keeps a swap from re-tiling anything, so two panes of different sizes exchange modules and neither changes shape.

**The selection follows the module.** `swapWithNode` hands `activeNodeId` to the panel the module landed in, so the same key pressed twice carries one panel across the screen rather than bouncing it between one pair of panes.

**"The panel to the right" is a question about the screen, and is answered geometrically.** `panelBoxes` lays the tree out in fractions of the window and `neighbourPanels` takes the nearest box across the edge that also overlaps on the other axis. Walking up the tree answers a different question: in `column[row[a, b], row[c, d]]` the nearest ancestor running downwards is the outer column, whose next child is the whole second row — and choosing between *its* panels is the geometry again. Ties go to the largest shared edge, then to the topmost or leftmost, so a panel facing a stack always picks the same member of it.

**Rearranging is refused while a panel is fullscreen**, in the store and not only in the catalogue. One pane fills the window, so a swap and a resize alike land entirely off screen and the only sign either happened is the layout going unsaved. A drag cannot reach a second panel there either, so this is the keyboard agreeing with the mouse.

**The keyboard resize has no pixels, so its floor is a share.** The splitter stops at 90 px; `resizePanelShare` stops at a twentieth of the split it sits in. The boundary it moves is the innermost one on that axis — the handle the DM would have grabbed — and the one *before* the panel when the panel is last, or "wider" would mean "wider, unless you are on the right". It returns the same root when nothing moved and the store compares identity before mutating, so a key held at the limit does not go on dirtying the layout and restarting the autosave.

**A drag that crosses windows is the same gesture, resolved differently.** The
drop asks whether the source window is this one: if it is, the swap is a tree
operation here, and if it is not it goes to main. See the Windows section above.

**A panel drag is an HTML5 drag with a MIME type of its own.** Pointer events are already spoken for inside the modules — panning an image, drawing a block selection across table cells — so a gesture that crosses into one of those has to be a different kind of event rather than the same kind arbitrated by hand. `application/x-dmscreen-panel` is what tells a panel drop from a file drop, and `dataTransfer.types` is the only thing readable during `dragover`, which is what lets the highlight and the drop ask one question. Nothing goes on `text/plain`: a textarea would insert it.

**The header is the grip, and stops being one while its rename field is open.** A draggable ancestor takes the pointer that would have selected text in the input. Locked, it stops being one too — the same rule the splitter grips follow.

**The ⋯ panel menu carries the four swaps, and Flip and Even Out came off it to make room.** That menu hangs off the panel a DM is looking at, so it is worth spending on what gets reached for mid-session. Both of the commands it lost keep their rows on the native Panel menu and in the palette, which is also where the four resize commands stay — the divider is already right there to drag.

## Rendering

**Never put an emoji font in the body font stack.** Noto Color Emoji also covers
digits and the space character, so it hijacks ordinary text. Emoji fonts are
scoped to `.emoji`, `.panel-icon` and `.picker-icon` only. Putting them after the
generic fallback is not enough; it must be scoped.

**A panel clips anything laid out inside it.** `.panel` is `overflow: hidden`, so
an absolutely positioned popover is cut off at the panel edge. Anything
overhanging a panel is `position: fixed` and placed from JS — `placeMenu()` for
the panel menu, `ConditionPopover` inline for cross-reference cards. That works
only because no ancestor of a panel sets `transform`, `filter` or `contain`, any
of which would become the containing block and reinstate the clipping.

Escaping the clip means nothing keeps a popover inside the *window* either, so
placement flips and clamps for itself. A smoke shot only proves this if the panel
is too small to hold the popover.

**Anything overlaying a panel has to leave the DOM, not just fade.** The
fullscreen hint is parked over the bottom of the panel it belongs to — the dice
history is under it — so it fades and then unmounts. Fading alone is half a fix:
an element at `opacity: 0` still takes every click aimed at what is behind it.
The timers in `App.tsx` and the transition in `styles.css` are two halves of one
duration and have to agree. Big Dice's wash and beams follow the same rule for
the same reason, and their stage *is* the button that throws the die.

## The big dice

Every die in Big Dice is a real solid, built from SVG faces on
`transform-style: preserve-3d` — d4, d6, d8, d10, d12, d20 and the percentile
pair. With `solid` turned off, each is the flat top-down face the module has
always drawn. Both renderers stay, and **both have to answer everything**: the
flat one draws a discarded advantage die too, in its own terms.

**The geometry lives in `lib/dieSolid.ts` and the module owns none of it.** The
face table, the resting orientation for each number, the throw and the shading
are pure functions with unit tests. WebGL would have bought real lighting and
cost a library, a physics engine, a GPU context per panel in every window, and
the whole of that testability — a canvas asserts nothing, so every smoke shot
here would collapse into a check that an element exists.

**Every solid is derived, never a table of floats.** `buildSolid` takes a list
of faces and does the rest: outward normals, the projection into each face's own
viewBox, the numbering, the resting orientations. The derivation is the thing a
test can hold to account, and hundreds of hand-copied numbers are not.

**A face is defined by its corners and one `up` point**, which is what stands a
triangle on its base and hangs a d10's kite from its apex. Corners arrive from
set operations in no particular order, so they are walked by angle before being
drawn — a square taken in extraction order comes out a bowtie.

**The cube's `up` is the *die's* up axis, not a corner of each face.** Any edge
of a square is as good as the other three, so a face left to choose lands on an
arbitrary quarter turn — and on a cube, where three faces meet at right angles
in plain view, that reads as numbers lying on their sides for no reason. The
four faces beside the up axis take it and read upright together; the two it runs
through take the depth axis, which is why looking down at a real die's top face
reads it with the front of the die at the bottom. Nowhere else does it show: a
d20's neighbours really are turned every which way, on the real die too.

**A die is fitted to how wide it looks standing still, and pays for it in the
air.** `span` used to be the bounding sphere, which sizes a die by something you
cannot see — a cube's corners reach half again past its faces, so a d6 came out
at 60% of the box while a d20 filled 92%, and side by side they read as
different sizes. `span` is now the widest the die ever looks *at rest*; `swing`
is how much wider it gets mid-throw, and the stylesheet gives exactly that back
as a scale at the top of the arc. It reads as a die thrown away from you and
caught again, which is what is happening.

**The perspective is proportional to the die, never a constant.** At a fixed
900px the lens changed with the panel: a die in a small pane sat 40px towards
the camera and gained 5%, one in a big pane sat 115px forward and gained 15%, so
the same solid was drawn wide-angle in one and nearly flat in another. It showed
worst on the cube, where straight edges make the distortion unmistakable.

**Dualise rather than gather.** The dodecahedron's pentagons were first built by
taking "the five textbook vertices leaning furthest towards each face normal".
That is wrong and looks nearly right: the standard dodecahedron and the standard
icosahedron differ by a rotation, so one's vertex directions are not the other's
face normals, and the five corners it picks are not coplanar. Building it as the
icosahedron's dual is exact by construction. `dieSolid.test.ts` asserts every
face of every solid is flat, which is what caught it.

**Two solids rest off axis, and have to.** A cube's neighbours meet it at exactly
90°, so a face square to the camera leaves every other face on the horizon and
the shading correctly drops them — the solid d6 would be a flat square. The
tetrahedron is worse: all three visible faces sit at 70.5°, so it reads as a
triangle with a Y drawn on it. Both carry a small `TILT` composed onto their
resting orientations, with the angle argued at the constant. Nothing else needs
one; every other solid here has an obtuse dihedral angle and shows three to five
faces unaided.

**The d6's tilt is the smallest one that works, not a three-quarter view.** A
proper 30° turn was tried and is worse for the one thing the die is for: with
three faces all readable, which one is the *result* stops being obvious. Ten
degrees leaves the thrown face square enough to read as the front and its two
neighbours as thin bands, which say "cube" without competing.

**The d4 is read at its apex, and that is a decision, not a detail.** A
tetrahedron has no face pointing anywhere useful, so a real d4 is read either at
the apex or along the bottom edge. This module presents a die to a camera rather
than resting it on a table, and "the corner towards you" survives that
translation where "the edge against the table" does not — there is no table. So
each face carries three numbers, one per corner, and a face's own `value` is the
number it *lacks*: an identity, not a result. Nothing else here prints more than
one number per face, which is why `SolidFace.labels` is a list.

**`SolidFace.corners` is there for the tests, and says so.** Nothing draws from
it — `points` is its projection — but it is the only way to ask whether a face is
flat, which is a real question for the d10's kite: its zigzag equator is planar
at exactly one radius and nowhere else.

**The throw writes to the DOM, never through `setState`.** It runs a frame at a
time, and every write to panel state marks the layout unsaved, sends the whole
document to main and restarts the autosave debounce. Only the settled result is
stored — the same bargain the flat die's tumble already made, one rung stricter.

**The die comes to rest on the face it rolled, exactly.** The spin is composed
*onto* the resting orientation as a whole number of turns decaying to zero, so
`t = 1` is that orientation and not merely near it. Interpolating towards the
rest instead leaves the die a degree or two off the number the readout claims.

**Shading is one dot product per face, and it is also the depth sort.** A face
turned away is not drawn at all, which is what lets a convex solid skip sorting
entirely — and is why none of this leans on `backface-visibility` reaching an
SVG element. Faces are drawn slightly oversized so neighbours overlap: cut to
their exact edges, the hairline seams let you see through the solid.

**A number stops being drawn before its face does.** The same dot product fades
it out between 60° and 77°. Past that the face is a sliver a few pixels wide and
its number has compressed into a bright smear sitting on the die's own outline —
which is what read as a ghost of the number on the face beside it. The face
stays; it is what says the die is a solid. Faded rather than switched, or a
tumbling die flickers its numbers as faces cross the line. `opacity`, not
`visibility`, so the numbers stay in `innerText` for the smoke harness.

**The cube's faces are drawn *under* size, and it is the only one.** A right
angle is the case the overlap does not survive: everywhere else the oversized
rim tilts away and tucks under its neighbour, but on a cube it projects straight
out past the neighbour's plane, and so does the outer half of the polygon's own
stroke. That is five or six pixels of one face painted over the front of the
next — the gold speckling that used to break the cube's edges. Pulled in by half
a stroke instead, so the stroke's outer edge lands on the true edge of the face.

**A critical is lit, not replayed.** The beams and the wash are derived from the
settled value, so a panel restored with a 20 in it comes back already lit; only
a throw made in this session wears the sweep that brings them in. That is also
what makes the flourish photographable — a burst that had already finished would
leave a smoke shot nothing to assert.

**`container-type` and `perspective` both make a containing block for anything
fixed inside them**, exactly like the `transform`, `filter` and `contain` trap
above. Both stay inside the module, where nothing fixed lives. Neither may be
lifted onto `.panel-body` or higher, because `.panel.maximized` is
`position: fixed`. The container is what lets the die scale to its panel with no
measuring in JS: `translateZ` takes a length, and container units are the only
way to give it one that follows the panel.

**The separate `rotate` property is applied *after* `transform`.** A centring
`translate(-50%, -50%)` inside `transform` therefore gets swung around the
origin once per turn, and the element orbits instead of turning in place. The
beams are centred with margins, and `transform` is left carrying nothing but
scale.

**The die's own numbers are no longer worth asserting on.** Every face sits in
the DOM at once, so a smoke `text: ['20']` passes whatever face is up. Assert on
`.bigdice-total` and on the classes the flourish puts on the stage — and note
that a critical replaces the total with its call-out rather than sitting beside
it, so `.bigdice-total` is absent on a 20 and a 1. A percentile total is the
exception worth keeping: no face carries `62`, so it can only have come from the
readout adding the pair up.

### Pairs

Percentile and advantage both put two dice on one stage, so there is one list
saying what is on it rather than three branches over the same markup: `slots()`
returns a die, a value and whether it was discarded, and both renderers draw
whatever they are handed.

**Advantage is a control on the die, not a setting in the drawer.** It is a
per-roll decision made several times a fight, and the settings drawer is two
clicks and a different mental mode away. The chips also say which mode the panel
is in without being opened. They are hidden off the d20, which is the only die
with the rule.

**The critical call-out follows the kept die.** A natural 20 that disadvantage
threw away is not a critical, so the flourish reads the kept value exactly as it
always did. The discarded die stays on screen, dimmed and struck through, which
is where the table sees what the rule cost them — that is the whole point of
showing both.

**Two dice that agree discard nothing.** Which of two 13s was "kept" is a
question with no answer, and striking one out claims a distinction the throw did
not make — the pair that matters most, two natural 20s, is exactly where getting
that wrong would be worst.

**A pair is one history entry.** It prints the kept number with the dropped one
struck through beside it, and carries its mode in the tooltip: an 18 taken from
`18, 4` is otherwise indistinguishable from an 18 thrown normally. A tie prints
one number, because nothing was dropped.

**`throwsAPair` asks which modes pair, never which one is not `normal`.** A mode
string this version does not know — a panel saved while the plain throw was
still called `flat` — then throws one die rather than quietly gaining a second
and keeping the higher. That is the whole of the migration, and there is no
other.

**A mode with no pair yet is still one die.** Switching to advantage must not
conjure a second die out of a result thrown flat, so the pair — not the mode —
is what says there are two. Switching modes clears it.

**The dice in flight are state, not a ref.** Without that, the first advantage
throw tumbles one die and grows a second at the landing, which reads as the
second die appearing out of nothing. One clock and one frame loop drive however
many dice are on the stage, so a pair lands together; each gets its own spin,
because two solids turning in step read as one rigid object.

**A discarded die is told apart two ways — smaller, and drained of the accent.**
Dimming alone reads as badly lit. A third signal, a red line across it, was
tried and struck the wrong note: a discarded die is not an error, it is a die
the rule did not use, and crossing it out made every advantage roll look like a
warning.

**The dimming is restyled faces, not a `filter`.** A filter would have to sit on
the scene, whose only children are the ones carrying the 3D — and a filter there
forces `transform-style: flat`, collapsing the solid into a pile of triangles.

**The flat die is capped on height, and both terms of the cap have to be cut.**
It is `height: 100%; width: auto`, so a `max-width` rarely binds. Taking 70% of
the stage while dropping the pixel cap made the discarded die *larger* than the
kept one in any panel tall enough for the cap to have been doing the work. The
cap is `--flat-cap`, so a fraction of it is written once.

### What lands, and what happens while it is in the air

**Nothing is decided until the dice stop, so nothing is marked while they turn.**
No strike, no discard, and no flourish — including the *previous* throw's, which
would otherwise sit there through the tumble and read as a verdict on a roll
still happening. The readout shows three dots rather than the last number, which
is the one thing on this panel that could be mistaken for the result.

**The landing is a CSS transition; the throw is not.** The tumble is painted
frame by frame from JS onto `.bigdice-solid` and `.bigdice-hop`, neither of
which may carry a transition or the lift goes laggy. Everything after — the
loser drawing back, the winner taking the middle — is `transform` and `opacity`
on `.bigdice-scene`, which changes once.

**A critical takes the middle.** With one die out of the roll, the loser goes
entirely and the winner slides to the centre of the stage, on the slower of the
two curves so the discard reads as its cause. That is why the paired gap is a
margin in `--die-size` and not a `gap`: the distance a die has to travel is then
a number the stylesheet knows. `data-side` says which way, because the wash and
the beams are siblings of the dice and `:first-child` would count them.

**`--die-size` drops on the *stage* when a pair is showing, not on the scenes.**
The wash, the beams and the shockwave are the stage's own children and are all
measured in it; set one rung lower they go on being drawn around a die twice the
size of the ones actually there.

**Two dice showing the same face are scattered, not lined up.** They are the
same shape at the same size in the same orientation, so side by side they are
one sprite stamped twice — and leaning them together, which was tried, overlaps
two identical silhouettes into one mangled outline with a seam down it. An
offset along the diagonal and opposite quarter-turns is what stops them
matching, and it is how two dice actually come to rest. The pair still balances
about the middle, so the beams and the shockwave stay centred on it. Any tie
gets it, not only the twin: nothing is discarded on a tie either.

The in-plane rotation goes on the scene, which holds the perspective, so it
turns the finished picture and leaves the thrown face square to the camera.

**Two natural 20s, or two natural 1s, get their own flourish.** About one throw
in four hundred, so it is the one thing in the app allowed to be loud. It is two
effects, and the split is the point:

**The burst is what landing looked like** — four rings out of the middle in two
waves, under a wash that flares twice. Rings rather than a flash, because a
flash is one frame the eye can miss and a television smears; and a second wave
rather than a longer first one, because arriving twice is what makes it read as
an event rather than as a transition. Gated on a throw made in *this* session,
like the beams' `.sweep`.

**The shine is what a twin *is*** — eight points on each die catching the light,
over and over for as long as the result is up. A burst of sparks thrown outward
was tried first and is the wrong idea: it happens *near* the dice and is then
over, where this happens *to* them and keeps happening. It lives inside the
scene rather than over the stage, so each glint rides its own die — a matched
pair is scattered and turned, and its glints go with it. Not gated on `thrown`,
because a restored panel is still showing a double.

The positions are art direction, so the stylesheet holds them and the markup
says only how many. The durations are deliberately unequal: with one duration
the eight blink together like fairy lights. A quarter of each cycle is lit,
which leaves two or three alight at once — an eighth read as broken, and more
would be a steady glow, which is just a brighter die.

**The shine is assertable and the burst is not.** A pair of 20s cannot be rolled
to order, so nothing reaches the rings; the twin shots assert the glints
instead. The rings were checked by driving a forced-twin build under the harness
and photographing the waves, which is the way to look at them again.

**The wash and the beams are measured against `--die-size`, never the panel.**
Sized as a percentage of the stage they come apart the moment a panel is not
roughly square: the mask's inner hole grows with the panel, so a wide short one
puts the rays half a screen from a die that never moved. The same size is what
the die itself is drawn at, so there is one number and the flourish cannot drift
away from what it is lighting.

## Rich text

Bold and italic in Table cells and Notes. `lib/markup.ts` is the one parser and
`lib/grid.ts` the one clipboard format; both are pure and unit-tested.

**Markdown markers are the stored form, never HTML.** A cell holds `**bold**`.
That keeps a `.dmscreen` readable, lets a cell survive being copied into any
other program as text, and is what lets the Notes editor stay a real `<textarea>`
— native undo, spellcheck, IME and caret all come free, and none of them survives
a contentEditable rewrite.

**Markers are matched as runs, not characters.** One star is italic, two bold,
three both, and a run closes only on a run of its own width. Scanning character
by character, a single `*` closes against the first half of a `**` and
`***both***` orphans its third star. An unpaired run stays literal, so `2 * 3` is
arithmetic.

**`parseMarkup` returns spans covering every character**, each flagged as marker
or content, because the surfaces need different halves at different times.

**Markers are shown only while the field they are in has focus.** That is one
rule, and both modules follow it. The constraint that forces markers to stay —
the mirror lying under a live caret, where anything that stops occupying width
slides the rest of the line out from under it — binds exactly while there is a
caret aimed at a character, and not otherwise. Unfocused, the markers go and the
text reads as finished. A table cell reaches this with CSS (`:focus +
.cell-render`), Notes with a `focused` state, because a mirror's *content*
changes rather than its visibility.

**The Notes editor is a mirror, and its metrics are load-bearing.** A styled
`<div>` sits under a textarea whose own text is transparent. Every property
deciding where a glyph lands has to match: font, size, line height, padding,
border width, letter spacing, tab size, wrapping.

**Those metrics are declared on `.markup-box`, which both halves carry — not on
the caller's class.** A caller names what it thinks to name, and the half it is
on is a textarea, which inherits no font: Chromium styles one with the `font`
shorthand, so anything left unsaid reaches the mirror from the page and the
textarea from the UA sheet. That is how `line-height` came to be 1.45 on one and
`normal` on the other, which stacked their lines at different pitches and walked
the caret a whole line off its glyph by the bottom of a long note. A table cell
never showed it because `.cell-input` says `font: inherit`.

**Neither half may have a scrollbar the other lacks.** The bar takes width from
the content box, so the two then wrap in different places from the first
overflowing line on. The mirror has none and is dragged along by hand, so
`scrollbar-gutter: stable` reserves the space on both rather than giving it to
either.

**Those overrides are scoped under `.markup-editor` on purpose.** The caller's
class is a plain one too, so a bare `.markup-input` ties with `.notes-area` on
specificity and loses to whichever `styles.css` declares later — which is exactly
how the textarea kept opaque text and hid the mirror entirely. Do not flatten
those selectors.

Only cells that actually carry a marker get the overlay — `hasMarkup` is a hint,
and a false positive costs a no-op layer.

**Row shading and the selection tint are different CSS properties on purpose.**
Shading sets `background-color`; the block-selection tint is a flat
`background-image` gradient layered over it. They composed as one property
before, and the shading rule both outranked the selection rule on specificity and
reset its image via the `background` shorthand — so every shaded row swallowed
the highlight and looked unselected. Keep them on separate properties rather than
racing their selectors.

**Tab and Enter move between cells, and both grow the table.** Enter steps down a
column, Tab across a row and on to the next; running off the bottom appends a row
rather than doing nothing, because the last cell is where a table is always being
extended from. The row's remove button is `tabIndex={-1}` — it sits between the
last cell of one row and the first of the next in DOM order, so leaving it in the
ring would put it in the middle of every row transition. Shift+arrows extend a
block, which is what keeps copying a column reachable without a mouse.

**The cell to focus goes through a ref, not a direct call.** Both keys may land
on a row that does not exist yet, and the input cannot be focused until the
render that creates it. The layout effect leaves the request standing when the
cell is not there — adding a row and moving the selection are two updates, and
nothing guarantees they land in one render, so clearing it on the first would
drop the focus on the floor.

**Selection is restored by hand after a toggle.** `toggleMark` inserts characters
before the caret, so React re-rendering with the new value would leave the
selection wherever the old offsets land — usually the end. `useMarkupKeys` parks
the new range in a ref and applies it in a layout effect, the first moment the
DOM holds the text those offsets are measured against.

**Clipboard blocks are TSV**, because that is what a spreadsheet reads and
writes. Pasting grows the table rather than clipping: the shape of a copied block
is what the DM meant, and dropping the overhang loses data with nothing on screen
to say so. A cell can never hold a newline, so `parseGrid` folds one carried in by
a quoted field into a space rather than letting one row silently become two.

## Images

The Image module shows one file per panel — a map, a handout, a portrait.

**The layout stores a path, never the bytes.** Base64 in panel state would ride
the session autosave, which serialises the *whole* document 700 ms after any
change and pretty-prints it, so a 3 MB map would be re-encoded and rewritten on
every keystroke in an unrelated Notes panel. The cost of a path is that it does
not travel, which the panel says out loud rather than showing a broken image —
the same bargain `DataPackRef` already makes.

**The renderer never reads a file; main serves one.** `img-src` does not list
`file:`, and the page origin differs between dev and a packaged build, so `'self'`
covers nothing. Main registers `dmscreen-image://` and streams the bytes back.
The scheme name and the URL shape live in `shared/types.ts` — one place, for the
reason accelerators have one.

**`registerSchemesAsPrivileged` runs before `app.whenReady()`**, as a bare
statement at module scope. Chromium reads that registry once during startup, and
a scheme registered after it is still handled but is no longer *secure* — the
page then refuses the image as insecure content, with nothing in the handler to
show for it.

**The handler serves a registered id and nothing else.** `imageStore.ts` is the
guest list, and `registerImage` refuses anything that is not an image by
extension. Panel state is hand-editable JSON that can name any file on the disk,
so without the list any string reaching an `<img src>` would name a readable one
— which is the file access `sandbox: true` exists to withhold. The
`Content-Type` is set from the extension rather than passed through, because a
`file:` fetch guesses and a guess of `text/plain` is a blank panel.

**A file that is there and will not decode is its own state.** `exists` is a
path check and cannot see a truncated download or a `.png` that is something
else. `onError` catches those, and the panel says "could not be read" rather
than "go and find it", which would be the wrong instruction.

**Gesture state is committed when the gesture settles, not while it runs.**
Every write to panel state goes through the store's `mutate`, which marks the
layout unsaved, sends the whole document to main and restarts the autosave
debounce — at pointer rate that is the document serialised across the process
boundary several times a second for a drag that has not finished, and written to
disk once it has.
The live view is mirrored in component state and lands in the panel 250 ms after
the last event, and on unmount, so a panel closed mid-drag keeps its frame.

**Scale 1 means "fits the panel", not "actual pixels".** The image is drawn with
`object-fit: contain` and then transformed, so every stored zoom is relative to
that box. Resizing the panel therefore does not change what the DM is looking at,
and pan limits fall out of it: a contained image has nowhere to go, so a drag at
scale 1 does nothing without a rule saying so. `lib/imageView.ts` is the whole of
that arithmetic and is unit-tested.

**Wheel zoom is on the element's own listener.** React registers its root wheel
listener as passive, so `preventDefault` on a synthetic wheel event does nothing
and the panel would zoom and scroll at once.

**Dropping a file on the window used to throw the app away.** Chromium's default
is to navigate to the dropped file, which discards a layout that was never saved.
`will-navigate` is refused in `createWindow`; the module's own drop handler is
the half that catches the drops meant for it. A dropped file's path comes from
`webUtils.getPathForFile` — Electron 32 removed `File.path`.

## Keybindings

`src/shared/actions.ts` is the catalogue: one entry per command with its default
accelerator, and **the only place a binding is written**. `src/main/menu.ts`
reads accelerators from it, and so does the renderer for every caption. Any
second copy becomes a caption that lies.

**Overrides are sparse, and `??` is the wrong merge.** `keybindings.json` holds
only what the user changed, but `null` there means *deliberately unbound*, which
is not the same as absent. `resolveKeymap` tests presence with `hasOwnProperty`.

**A bad accelerator costs you the whole menu.** `Menu.buildFromTemplate` throws on
a malformed string, and the menu is the only route to the shortcuts editor that
would undo it. `sanitiseKeymap` is therefore total — it collects warnings and
drops bad entries rather than raising. `menu.ts` re-checks before building.

**Record from `event.code`, not `event.key`.** With Shift held, `key` reports the
*shifted* character, so `CmdOrCtrl+Shift+\` would record as `CmdOrCtrl+Shift+|`
and never match. `code` also keeps a chord put on a non-US layout.

**The macOS Edit roles are load-bearing.** `Cmd+C/V/X/A/Z` work in text fields
only because the OS routes them through the menu; shadowing one kills copy and
paste app-wide. Reserved in all three spellings of the primary modifier.

**Electron's other roles hold keys too, and the keymap cannot see them.**
`reload` is `CmdOrCtrl+R`, `minimize` is `CmdOrCtrl+M`, and the zoom, devtools
and fullscreen roles hold theirs; none is a catalogue action, so `findConflict`
passes a binding the role then eats. They give the stroke up instead — the same
bargain `rendererSingles` already makes one rung up. A role **cannot** be told to
drop its accelerator, so `shellItem` in `menuTemplate.ts` turns it into a plain
row calling `shellActions`, and `menu.ts` performs what the role would have.
`ROLE_ACCELERATORS` is copied from Electron's `menu-item-roles.ts`; compare
through `formatAccelerator`, because a role writes `Alt+Command+I` where a
recording writes `CmdOrCtrl+Alt+I`. Both strokes of a sequence count, since a
role fires with a prefix pending.

**Nothing changes for a keymap that wants none of those keys**, which is nearly
every keymap — the rows stay roles. On macOS, freeing `Cmd+M` means writing out
`role: 'windowMenu'`, which costs the OS's own window handling, so that one is
expanded only when the stroke is actually claimed.

**Escape belongs to the renderer.** A menu accelerator for Escape swallows the key
app-wide, including inside text fields. It is handled by a `keydown` listener in
`App.tsx` — a five-rung chain (cancel a pending chord, close the palette, the
shortcuts dialog, the about dialog, leave fullscreen), only the last of which is
a catalogue action. Do not move it onto the keymap: "dismiss whatever is topmost"
is contextual and a keymap entry cannot express it.

**Only *bare* Escape is reserved**, and both `App.tsx` listeners share one
`isBareEscape` test to stay agreed on that — the dismiss chain ignores a modified
Escape, and the chord dispatcher stops skipping it. Guard only one of them and
`CmdOrCtrl+K CmdOrCtrl+Escape` validates, shows in the editor, and never fires.

**`Ctrl+B` and `Ctrl+I` are text editing, and the menu must not take them.** The
Table and Notes modules read them as bold and italic, and a menu accelerator
beats the renderer — so binding either to a command makes that formatting
unreachable in every text field, not merely inconvenient. This is why
`data:importPack` moved off `CmdOrCtrl+I`. Neither stroke is *reserved*: the tmux
preset uses `Ctrl+B` as its chord leader, and a keymap the user picked
deliberately is allowed to spend it.

**`Ctrl+X` is reserved on macOS too**, where Cut is `Cmd+X` and it would in fact
be free. Deliberately blunt: freeing it only on Darwin makes one
`keybindings.json` behave differently per platform.

**Alt is the arrow modifier, because the other two are text editing.** Ctrl+arrow moves by word and Shift+arrow extends a selection, on every platform, and a menu accelerator beats the renderer — so either would take that out of the Notes editor and every table cell rather than merely inconveniencing it, the way `CmdOrCtrl+I` would have taken italic. The four swaps are `CmdOrCtrl+Alt+arrow`; the four resizes add Shift, which reads as the finer version of the same gesture. Neither family is *reserved*: a keymap the user picked is allowed to spend them.

### Two-stroke sequences

A binding is one stroke or two, space-separated: `"CmdOrCtrl+K CmdOrCtrl+S"`.

**Dispatch is split, and the split is forced.** An Electron accelerator is
single-stroke only. Single-stroke bindings stay menu accelerators; sequences run
through `advanceChord` in `lib/chords.ts`. Do not move everything to the renderer
to "simplify" it — the menu would then show no accelerators at all, and
`registerAccelerator: false` is **macOS-only**, so there is no way back.

**A menu accelerator beats the renderer, so the menu gives the stroke up.**
`rendererSingles`: any single-stroke binding whose stroke is also used by a
sequence loses its accelerator permanently and is dispatched by `advanceChord`.
Both sides compute that set from the same keymap, so they cannot disagree.

**The native accelerator column shows what the menu will fire, and nothing else**
— so a sequence, and a stroke handed to the renderer, leave it blank. Writing
them into the label was tried and reverted: two treatments in one menu reads as a
bug. The ⋯ panel menu and the shortcuts editor render sequences properly.

**Only the opening stroke is contested.** A second stroke may reuse a stroke bound
on its own, because a pending prefix says which was meant. A *first* stroke cannot
— pressing it would have to mean both "run that" and "wait, a sequence is
starting". `findConflict` returns `prefix-taken`/`prefix-blocks` for that and
nothing else. This is what makes the VS Code, Zed and Sublime keymaps expressible.

**Only the first stroke needs a modifier; the second may be bare.** That is the
feature — `C-w v` finishes on a plain key. It stays safe because a sequence can
only *begin* on a stroke typing cannot produce: a modified stroke, or one of the
`safeWithoutModifier` keys — F-keys and Escape — that type no character. The
Escape half is what lets Zed's `Shift+Escape` zoom bind; only *bare* Escape is
reserved.

**Emacs cannot have its own prefix.** `C-x` is Cut, handled by Chromium in any
editable field on Windows and Linux whatever the menu does.

### Presets

`src/shared/presets.ts` holds the borrowed keymaps. Each is a **sparse** override
map applied wholesale — replacing every override, never merging. Merging is how
you get a prefix that still fires something on its own, which nothing can resolve.

**Every binding is sourced from the tool, not remembered.** A preset wearing a
tool's name and guessing at its bindings is worse than not shipping it.

**A stroke is written the way the app records it, not the way the tool prints it.** tmux calls its split `%`; the keypress arrives as `Shift+5`, because a stroke is built from `event.code` and the shift comes back as a modifier. The gap is one-sided: `canonicalKey` accepts 31 punctuation characters and `keyFromCode` can only emit the eleven unshifted ones, so `%` parses, validates, prints in the editor and the ⋯ menu, and can never equal a keypress — `advanceChord` compares strokes as strings. tmux shipped two of those, and both of its splits were dead. `isRecordableBinding` is the rule and a preset test holds every arm to it.

**That check is for the presets only, and cannot be moved into `checkBinding`.** Refusing a hand-edited `%` would mean knowing where `%` is on that keyboard, and nothing can say: `getLayoutMap()` reports what a code produces *unmodified*, and no API exposes the shift level. So a user's file keeps taking `%` — what is ours to get right is what we ship. The cost is that a character's position is a US layout's, and the chord then stays on the same physical key rather than on the same character, which is the bargain `event.code` already makes everywhere else.

**A preset must not contradict itself.** Vim's window commands sit behind
`Ctrl+W`, which ships bound to Close Panel, so the preset must claim that too or
the menu owns the prefix and no sequence starts. A test resolves each preset and
runs every binding through `findConflict`.

**A preset whose tool moves a key per platform carries a `darwin` arm.** Cursor
is why: its chord leader left `Ctrl+K` for `Ctrl+M` on Windows and Linux and
`Cmd+R` on macOS, and one chord string cannot say that — `CmdOrCtrl` swaps the
modifier, never the key. The arm is a **complete replacement** applied instead of
`bindings`, never merged over them: a delta arm would leave the other platform's
leader live beside its own. `presetBindings` is the only reader, so every surface
agrees on which arm a platform gets. What lands in the keymap is still ordinary
chords — a `keybindings.json` copied across platforms keeps working, it just
keeps the leader of the machine that wrote it.

**Two presets must differ from each other, not just from the defaults.** The test
that claimed this only ever compared each preset against the shipped keymap,
which a duplicate passes. An editor forked from one already listed inherits every
binding it does not deliberately move, so that is the pair the gap was hiding.

### The action palette

`Cmd/Ctrl+Shift+P`. `lib/palette.ts` decides what it shows;
`components/ActionPalette.tsx` is the window around that.

**It is the catalogue, rendered.** Rows are `ACTIONS` with the live binding beside
each, so a command added to `actions.ts` appears with no further wiring and its
key cannot become a caption that lies.

**`ActionDef.unavailable` returns the reason, not a boolean.** A menu can carry a
row that quietly does nothing; the palette is the discovery surface, so "Close
panel" on a locked layout has to say it is off *and why*. `!locked && hasPanel`
cannot say which half failed, so the predicate returns the text — a lowercase
fragment, because every consumer prefixes it. **Do not add a `disabledReason`
beside it**: two things that must agree, with nothing enforcing it, is how the
accelerators came to lie before they collapsed into one catalogue.

**Unavailable rows grey and sink; they are never dropped.** A row that disappears
takes its own explanation with it, and half a list reads as a broken palette. They
sort to the bottom so the cursor's first Enter lands on something that runs, they
are landed on rather than skipped by the arrows, and activating one shows the
reason instead of firing. `sink()` in `palette.ts` leaves the top half alone, so
catalogue order — and the fuzzy pass's ranking — survives there, and **sorts the
tail by name**: that half is not scanned in order, it is looked one row up in.

**The ⋯ panel menu greys the same rows**, from the same predicates via
`actionUnavailable`, with the reason as a `title` tooltip: a menu row has nowhere
to put a message. Its rows keep their positions rather than sinking — a menu whose
length changes with the state is one you have to read every time — and a greyed
row does not close the menu, which would take the tooltip with it. `aria-disabled`
rather than `disabled`, because Chromium suppresses the tooltip on a disabled
control.

**Quit is in the catalogue, `fixed`.** `fixed` means "a key some other layer owns
app-wide" and carries the reason as its value. Quit's item is built from the
keymap like every other, so that the palette, the editor and the menu cannot
disagree about its key.

**A query made of digits and operators is the calculator, not a search.**
`lib/dice.ts` is the one parser behind it and behind the Dice Roller, for the
reason accelerators have one catalogue: two copies would mean the same
expression answering differently depending on which box it was typed into. It is
recursive descent, because precedence and brackets are what the flat list of
signed terms it replaced could not express — `2 * 3` was not arithmetic that
came out wrong, it was arithmetic that was refused.

**`looksLikeExpression` decides which of the two the palette is doing, and it is
deliberately looser than the parser.** `2d6+` has no answer yet and is plainly on
its way to one, so a palette that fell back to command names there would flicker
between two kinds of list on the way to every roll. `paletteEntries` returns
nothing for such a query: the exact pass finds nothing, and the typo-tolerant
pass then ranks the whole catalogue by how much of `4d6kh3` each label happens to
contain.

**Enter rerolls, and only when there are dice.** Arithmetic gives the same answer
every time, so it carries no button and Enter promises nothing on it — which is
what `RollResult.dice` is for, rather than leaving a caller to infer it from the
breakdown. The answer is the Dice Roller's own `.roll` row, reused rather than
restyled.

**Quit is also the one place that rule does not hold, and the tests say so.**
`CmdOrCtrl+Q` is on the reserved list, so `isValidBinding` rejects it and the
menu item ends up bare — `role: 'quit'` then supplies the same key unprompted, so
the three surfaces agree by coincidence. Nothing is broken and nothing to fix
blind: `menuTemplate.test.ts` pins it, and undoing it means teaching the
accelerator column that an action's *own* reserved chord is not a reason to drop
it.

## Search

`lib/search.ts` is the one matcher, shared by the reference lists and the module
picker. Exact-first: the typo-tolerant pass runs *only* when the exact substring
pass finds nothing, so a search that works today can never start returning extra
rows.

**Reference lists search names only.** Body text meant "incapacitated" returned
every condition that merely mentions it.

## Data packs

Shipped reference data is **SRD only** — that is what makes the repo licensable
(MIT for code, CC BY 4.0 for the text). Everything else loads at runtime from a
`.dmpack.json` living outside this repo.

- **`resolve()` in `data/resolve.ts` is the whole merge, and is total**: it
  collects problems into `warnings` and never throws. The only UI for removing a
  bad pack is the native menu, so a renderer that died on load would leave no way
  out.
- **Containers extend, entries don't.** An `AbilityGroup`, `RuleSection` or
  `NameStyle` whose id matches one already loaded merges its contents in — that
  is how a pack adds one manoeuvre without restating twenty-two. So **container
  ids are never namespaced**, and `defaultState()` names them by literal.
- **Entry ids are namespaced `source:id`.** Two sources defining `mm-careful`
  would otherwise share a favourites key and a React key. `migrateIds()` reads
  pre-namespace state as `bundled:`.
- **Conditions collide on *name*, not id.** The name is what the cross-reference
  popover scans prose for and what the initiative tracker persists.
- **The snapshot crosses to the renderer synchronously**, via the one `sendSync`
  channel in an otherwise all-`handle` bridge.
- **A bundled switch gates the bundled content and nothing else.** Turning the
  name pools off used to empty the Name Generator, because packs could not carry
  pools and `bundledFor` was the whole of the answer. Now it leaves a pack's
  pools standing, which is what makes replacing the shipped ones possible rather
  than only turning the module off.
- **Data lives in `dataStore`, not `useAppStore`** — everything in the latter
  funnels through `mutate()`, which sets `dirty`. Loading a pack must not mark a
  layout unsaved.

**An empty condition list used to hang the renderer.** The cross-reference scanner
built `/\b(a|b|c)\b/gi` from condition names; with none that becomes `/\b()\b/gi`,
which matches the empty string without advancing `lastIndex`. `buildPattern()`
returns null for an empty list, and the loop nudges `lastIndex` past any
zero-length match. The `conditions-empty` smoke shot guards it — it would time out
at 60 s, not fail quietly.

**Distinguish "hidden" from "not loaded".** Both leave a reference module empty,
but "re-enable it in this panel's settings" is wrong when the cause is a switch in
the Data menu. Every reference module checks the unfiltered set first.

**A name pool is a container whose contents have no ids.** Syllables are bare
strings, so there is nothing to namespace and no other way a second source could
add to a pool — which is what settles `NameStyle` as a container rather than an
entry. `label`, `kind` and `middleChance` belong to whichever source declared the
pool; a later one stating a different `kind` is warned about rather than ignored,
because getting quirks where you wrote hooks reads as the flesh-out button being
broken. Syllables and flesh-out lines are deduplicated across sources: a pool is
drawn from uniformly, so a pack restating what it extends would double the odds of
everything it copied, which shows up in the output as nothing at all.

**A pool with no prefix and no suffix is dropped, not shown.** Every draw from it
comes back empty, and the module cannot tell a blank chip from a pool that rolled
badly. An unlabelled pool falls back to its id instead — an untitled ability tab
is still a tab you can click, but an `<option>` with no text is a row you cannot
see. Both warn.

## Rules data

Everything under `src/renderer/src/data/` is game reference text, **2014-edition**
D&D. Verify against a source rather than writing from memory — several errors were
found that way (Mithral/Adamantine object AC, fragile vs resilient object HP, a
fabricated improvised-damage example, a missing clause in Dodge).

- `https://www.dnd5eapi.co/api/2014/...` is the easiest check — `conditions`,
  `rule-sections`, `spells`. SRD only.
- `2014.5e.tools` returns 403 to direct fetches.
- Non-SRD content needs a web search, as does "was this reprinted anywhere".

`meta` leads with the book, then qualifiers, separated by ` · `, never
parenthesised — see the header comment in `data/abilities.ts`.

## Packaging and distribution

**The portable exe locks itself while running.** If `release/…-portable.exe` is
open, `dist:win` fails with a bare "Error - aborting creation process" from NSIS.
Worse, the Linux targets and the NSIS installer may build fine first, leaving a
half-fresh `release/` where the portable silently stays at its old build under an
unchanged filename. Gate the build on the check rather than printing it:

```powershell
if (Get-Process 'Digital DM Screen*' -EA SilentlyContinue) { "close the app first" }
else { docker compose run --rm build npm run dist:all }
```

**Don't key build-completion checks on a filename existing.** A stale artifact
looks identical to a fresh one. Key on the process exiting, or compare timestamps.

**The Linux icon must be a set, not one png.** electron-builder does not resize a
lone png — it installs that file into `hicolor/<its own size>/apps/`, and hicolor
defines no `1024x1024` directory, so the lookup finds nothing. `linux.icon` points
at `build/icons/`; `scripts/gen-icons.sh` renders it from `icon.svg`.
`build/icon.png` stays 1024 because Windows converts it to `.ico`.

**Don't set `Categories` or `Comment` under `linux.desktop.entry`.** The entry is
merged first, then both are overwritten unconditionally — `Categories` from
`linux.category`, `Comment` from `description`. The deb's own description goes to
fpm directly as a second `--description` in `deb.fpm`; fpm keeps the last. That
override is positional, so if electron-builder ever stops pushing `options.fpm`
last, the description silently reverts. `dpkg-deb -I` says which one won.

**A deb description is one paragraph, or it grows dots.** The control format marks
a blank line with ` .`, and nothing turns that back into a paragraph break — every
break arrives as a stray `.` on its own line. Hand-wrapping is free; breaks cost.
The metainfo keeps its paragraphs, because the tools that read it understand them.

**The Linux install screen reads the control file and nothing else.** Opening a
`.deb` in GNOME Software shows the package name, the control Description and
`Homepage`, and no icon, because nothing is unpacked yet. An icon there is not
something the package can supply. The AppStream metainfo in `build/` is for after
the install; its `<launchable>` must match the installed `.desktop` filename,
which electron-builder names after `linux.executableName`.

**The metainfo must parse on an old AppStream as well as a new one.** A tag newer
than the parser is not an error — it is an *info* saying `unknown-tag`, and the
value is silently dropped. That is how `<developer>` (1.0 syntax) left the author
name off older machines while validating perfectly on 24.04, so the file carries
both spellings. The Linux build job asserts the name survives on `ubuntu:24.04`
and `ubuntu:22.04`; presence in the deb is not the failure mode. Use `appstreamcli
dump <id>`, not `get`, which prints a fixed summary and would hide this.

**`dump` is served from a cache, so the check refreshes it first.** That cache's
staleness check is mtime-based, and on a fast runner the `apt-get install`, the
`dpkg-deb -x` and the dump land close enough together to miss the invalidation —
a deb that demonstrably carried the metainfo reported `Unable to find component`
on roughly every other run, at the same base image digest as runs that passed,
with only one `appstream` version in the archive to install and the file present
in the listing the step before. Failing runs spent 14 s there where passing ones
spent 28 s, which is the tell, and it never reproduced on slower local Docker. So
the file is asserted on disk on its own, then the cache is forced, then the dump
runs: "did the deb carry it" and "has AppStream caught up" are two questions and
one error message cannot stand for both. The container script runs under `set -e`
for the same reason — an unchecked apt or extraction used to fall through to the
dump and be reported as missing packaging.

**macOS must be built on macOS.** Measured against electron-builder 26.15.3 in the
Wine container: `--mac dmg` fails on `sips process failed ENOENT`, and `--mac zip`
*appears to succeed* while dereferencing the framework's symlinks, giving a
structurally invalid bundle. `dist:mac:host` guards both.

The supported build runs on the native arm64 `macos-15` runner, ad-hoc signed with
`build/entitlements.mac.adhoc.plist`, and is launch-tested as a packaged `.app`
before its DMG is uploaded. A downloaded copy needs a one-time `xattr -dr
com.apple.quarantine`; managed Macs may refuse it. **Do not represent this as
normal public distribution** — that needs a paid Developer ID and notarization.
Keep the ad-hoc exception out of the normal `dist:mac` path.

macOS also needs an application menu and an Edit menu at runtime or `Cmd+C/V/X/A/Z`
are dead in text fields. Since `window-all-closed` is a no-op on Darwin, a
prevented close during Cmd+Q must resume `app.quit()` after confirmation; merely
closing the window strands the process windowless. Keep close-window and quit-app
paths distinct.

## The smoke harness

`scripts/smoke.mjs` drives the built app. Each shot may:

- `layout` — seed a session from a `.dmscreen` file, or `null` for empty
- `mutate(doc)` — adjust that layout for states clicking can't reach
- `writable` — copy that layout into the shot's own userData first, so the shot
  can save
- `data` / `keys` — seed `datapacks.json` / `keybindings.json` in userData
- `savedAt` — the session's "last alive" stamp, for a shot about a running timer
- `menu` — fire a `MenuAction` before anything is clicked
- `press` — one synthetic `keydown`, e.g. `{ code: 'KeyB', ctrlKey: true }`
- `click` — newline-separated CSS selectors, clicked *and* focused in sequence
- `type` — `{ selector, text }`, for UI whose interesting state is a *query*
- `select` — `{ selector, start, end }`, for behaviour that acts on selected text
- `wheel` — `{ selector, deltaY, offsetX, offsetY }`, one notch over an element
- `drag` — `{ from, to, hold, fromWindow }`, one element dropped onto another
- `steps` — those six as an ordered list, for a shot that needs two of a kind
- `window` — which window to drive and photograph, 1-based, default the first;
  also settable per step, to reach past the window being photographed
- `settle` — extra dwell before capture
- `expect` — **required**: a bare array of selectors that must be present, or the
  long form taking `found`, `missing`, `text`, `metrics` and `windows`

**The shorthand fields are sugar for `steps`, desugared in the driver.** There is
one executor in `src/main/index.ts` and one list for it to read, so the two
spellings cannot come to mean different things — `menu`, `click`, `press`, `type`,
`select`, `wheel`, `hover` are one step each in that fixed order, which is what
most shots want.
Declaring both is refused rather than merged: a shot writing `steps` has an order
in mind, and prepending a shorthand field to it would put a click somewhere
nobody wrote. Steps also take `wait` for a mid-sequence dwell.

**The fixed order is why `steps` exists.** `type` always ran after `press`, so
"narrow a list, then walk it" could not be written, and neither could any state
two inputs deep — the palette showing a greyed row's reason and then a fresh
query typed over it. Reach for `steps` when the behaviour *is* the transition.

**A drag that crosses windows cannot carry its `DataTransfer`.** One belongs to
the renderer that made it and there is no handing it to a second — which is the
same reason the app records the drag in main at `dragstart` rather than trusting
the payload to cross. So `fromWindow` fires the two halves in their own windows
and leaves the payload empty, which is exactly the state a real cross-window drop
has to cope with.

**A same-window `drag` carries one `DataTransfer` through the whole sequence**, so the
handlers do the work rather than being mimed: the source's `dragstart` writes the
panel id into it and the target's `drop` reads it back. A constructed
`DataTransfer` stays readable, unlike the protected one a live drag hands to
`dragover`. `hold` stops after the dragover, because the drop indicator exists
only between those two events — run the drop and there is nothing left to
photograph.

**`wheel` is off-centre on purpose.** A zoom aimed at the pointer and one taken
from the middle draw the same picture when the pointer *is* the middle, so a shot
that does not pass an offset proves only that the number changed. It also reaches
what a button cannot: the element's own non-passive listener, which is the half
that stops the panel scrolling while it zooms.

**Some UI needs a file on disk, and those fixtures live in `scripts/fixtures/`.**
`map.png` is the Image module's map. `broken.png` is named like an image and is
not one, which is the only way to reach the decode failure — `exists` is a path
check and passes it happily. `pack.dmpack.json` is the data pack the reference
shots load. They sit beside the harness rather than in `examples/`, which is
documentation a reader is pointed at: a deliberately corrupt PNG is an example
of nothing. The two layouts there are the exception, and stay — a starter layout
is a real example whether or not the harness also seeds it.

**A shot without `expect` is a shot that cannot fail**, so the harness refuses one
before the spawn. The check runs in the renderer and is reported over stdout as
`[smoke:expect]`; the driver decides. `found` requires a non-zero box, because a
`display: none` match is the same false green as photographing an absent feature —
and a `display: contents` wrapper has no box either (`.bigdice-pair`), so assert
through a child.

**`metrics` asks whether two elements are laid out alike**, which the other three
structurally cannot. Each entry is `{ a, b, props }`, and every property must
read the same on both — a computed style by its CSS name, or `clientWidth`,
`clientHeight`, `scrollWidth` or `scrollHeight` for the box itself. It is there
for the Notes mirror, whose whole correctness is that it agrees with the textarea
over it about where a glyph goes. A drifted mirror is present, visible and reads
correctly, so `found` and `text` both pass while the caret sits a line off the
character it is on.

**`windows` is a count, and main takes it.** Every renderer holds the whole
document, so a screen left over from the last layout is a perfectly good page,
and nothing a selector reaches in any window can say it should have gone.

The capture still happens when an expectation fails. **The screenshot is the
diagnostic, not the verdict.**

**An expectation is retried for three seconds before it counts as failed.** Each
step dwells a fixed 400–500 ms, which is generous for a React state update and
stops being generous when four shots share four cores. A UI that is merely late
arrives on a later poll; one that is actually broken still fails, having cost the
run three seconds it only ever spends on red. The whole spec must pass in *one*
evaluation — accumulating passes across polls would let `found` and `missing` hold
at different instants, which is a state the app may never have been in.

`menu` exists because a native menu is not reachable by CSS selector, and the
About and Keyboard Shortcuts dialogs open from nowhere else. `press` is there for
the same reason one rung down: the half-typed state of a sequence is reached by a
key, and there is no control to select.

**`press` dispatches at `document.activeElement`, not at `window`.** A real
keydown starts at the focused element and bubbles, so an app-wide `window`
listener — the chord dispatcher, the Escape chain — hears it either way, while a
React `onKeyDown` on the focused control only hears it this way: React listens at
the root, which is *below* `window` and never on the path of an event whose target
is `window`. Dispatching at `window` reached the app-wide listeners and nothing
else, which put the action palette's own arrow keys beyond the harness entirely.

`type` writes through the **native value setter**, not `el.value`. React keeps a
tracker on the node holding the last value it wrote; a plain assignment leaves the
tracker agreeing with the DOM, so React discards the change event as a no-op. The
prototype that setter comes off is **read from the element**: calling an input's
setter on a textarea throws `Illegal invocation`, which put every textarea out of
the harness's reach.

**`select` exists because a synthetic `Ctrl+A` selects nothing.** A dispatched
KeyboardEvent performs no default action, and `type` leaves the caret at the end,
so nothing acting on a selection — Ctrl+B and Ctrl+I over a word — could be
driven at all. It sets the range directly.

**Build before you smoke, or you are photographing the last build.** It launches
`out/`, not `src/`.

**The capture is retried, and an empty image is a failure.** `capturePage()`
rejects with `UnknownVizError` when Chromium's compositor has no frame sink ready
— a cold-start problem that has killed the *first* shot of a CI run while the
other 45 passed. Asking again beats lengthening a wait every shot pays. The empty
check is there because nothing downstream would catch a blank PNG: expectations
run in the renderer and pass whatever the capture returned.

**A frame of one colour is blank too, and each attempt waits for a paint
first.** `isEmpty()` only catches a zero-size image. A capture taken before the
compositor painted is the right size and solid background, and `conditions-empty`
passed every assertion that way. The DOM also runs ahead of the screen: an `<img>`
fires `load` before it is decoded, which is how `image-fitted` photographed a
`data-loaded` panel with no map in it. So `settlePaint` waits for every image to
decode and for two frames, and `isUniformFrame` refuses the solid frame. Both
waits are bounded and logged as `[smoke:retry]` when they run out. No shot can
legitimately be one colour, since every one has the app's chrome in it.

### Shots run in parallel

Four at a time by default — `min(4, cpus)`, sized for the CI runner. The suite is
nearly all dwell rather than work, so this is the difference between ~115 s and
~45 s. `SMOKE_CONCURRENCY=1` is the old sequential behaviour exactly, and is the
first thing to reach for against a failure you suspect is load rather than code.

**A fixed dwell is what breaks under parallelism, so there is no longer one.** The
harness used to wait a flat 1800 ms for the session restore. A constant cannot be
right on two machines, and it fails in the worst shape available: an expired dwell
does not time out, it drives an app still showing its pre-restore state and fails
an expectation, which reads as a broken feature rather than a slow one.
`waitForReady` polls for `data-ready` — set by an effect in `App.tsx` once the
restore has committed, so it cannot appear before the render it stands for — then
awaits `document.fonts.ready` and two frames, because the DOM being right is not
yet the window being painted. **Do not reintroduce a constant here.** Adding one
to "give it a moment" is how this becomes flaky again.

**A shot drives and photographs one window.** `window: 2` reaches a second
screen, which is otherwise the one part of the app nobody ever looks at. One
window and not all of them: the steps and the capture belong to a single
renderer, and installing the hook everywhere would have each of them fire the
step list and race to exit the app.

**The steps wait for every window to show, and then focus the driven one.**
`show()` takes the focus, and `waitForReady` watches only the driven window, so
a primary that finished loading after a click on the second screen took the
focus from it — and a rename field, which commits on blur, closed by itself.
Closing on blur is the app being right. The race was the harness's.

**The `text` check reads `innerText`, which is the text as *rendered*.** A
heading uppercased in CSS is matched as "CLOSED", not "Closed", and the value of
an input is not in it at all — every number on an initiative row is invisible to
it. Assert on a selector for anything inside a form control.

**A shot that saves needs somewhere of its own to save to.** `writable` is that:
without it a save shot would rewrite `examples/starter.dmscreen`, the fixture
every other shot reads. The copy goes in the shot's userData, which is already
the unit of isolation here. It is the only way to exercise Save at all — the path
a save takes when the document already has a file is the one with no dialog in
it, and a dialog is out of the harness's reach.

**`layout-dirty` and `layout-save` are a pair, and mean nothing apart.**
`missing: ['.dirty-dot']` after a save would pass just as happily against a
command that never marked anything unsaved, so the first shot exists to pin that
the same single step does put the dot on screen. Both were checked by breaking
`markSaved` and watching only the second go red.

**Each shot gets its own userData directory.** Every shot seeds `session.json`,
`datapacks.json` and `keybindings.json` before it starts, so on a shared directory
they would seed over each other and photograph a neighbour's layout.
`XDG_CONFIG_HOME` is set in each child's spawn env rather than inherited, which is
the whole of the isolation.

**Each worker slot gets its own X display range.** `xvfb-run -a` finds a free
display by scanning for `/tmp/.X<n>-lock` and then claiming it, with no lock
between the two, so two shots starting together choose the same number and one of
their servers dies. Passing `-a -n <base>` per slot makes the scans disjoint —
which removes the race rather than narrowing it — while keeping `-a` so a slot can
still step over a display some earlier crash left locked.

**Electron runs with `--disable-dev-shm-usage`.** Docker gives a container 64 MB of
`/dev/shm`. One Chromium fits; four do not, and the one that finds it full dies as
`render process gone: crashed`, naming neither shared memory nor the neighbour
that took it. Moving that allocation to `/tmp` costs nothing measurable and means
the suite does not depend on how its container was started.

**A timed-out shot is killed as a process group.** Killing `xvfb-run` on its own
orphans the Xvfb and the Electron beneath it, and a hung shot's leftovers would go
on competing for the cores every later shot needs — one timeout would then read as
a suite-wide collapse.

**A single-stroke accelerator cannot be smoke-tested by `press`.** Electron fires
it before the page sees the key, so a synthetic `keydown` is correctly ignored by
`advanceChord`. Use `menu:`. To check an accelerator really registers, build the
template and read `Menu.buildFromTemplate([...]).items[0].accelerator` back.

Picker cards carry `data-module-id` and palette rows `data-action-id`, because
labels are user-facing prose and the palette reorders as you type.

## Testing

New pure logic ships with unit tests in the same PR. `npm run test` is Vitest over
every `*.test.ts` in `src/`, beside the file it covers — `src/shared/`,
`src/renderer/src/lib/`, `src/renderer/src/data/` and `src/main/` all carry some.
There is no vitest config; the default glob is what finds them.

Prefer moving logic *out* of components — and out of anything holding an Electron
handle — so it can be unit-tested. `menuPlacement.ts`, `palette.ts` and
`menuTemplate.ts` are the pattern: the last builds the whole application menu as
data, taking `platform` and `appName` as arguments, so `menu.ts` is left with the
two lines that hand it to Electron and every macOS branch is checkable off a Mac.
A file left thin enough to have nothing worth asserting is the goal, not a gap.

New or changed UI ships with a smoke shot, and a smoke shot must assert.

Two tiers only, unit and smoke. No component or end-to-end runner.

## CI

Six workflows, and **CI runs natively — no Docker at all**. `ci.yml` (check, then
render, then installers), `release.yml`, `audit.yml`, `security-refresh.yml`, and
two called by the others: `render-check.yml` and `build-installers.yml`.

**Each installer is built on the system it targets** — Windows on
`windows-latest`, Linux on `ubuntu-latest`, macOS on `macos-15`.

**Packaging lives in `ci.yml` rather than its own workflow**, because a render
check can only gate it from inside the same run. It has no `paths` filter, which
is what makes it requirable: a skipped check never reports, so a filtered workflow
can never be a required status check.

**It has no base-branch filter either, and that is the same rule.** `branches:`
under `pull_request` matches the *base*, so `[main]` silently excludes every
stacked PR — nothing runs, the required checks never report, and the only way to
land it is to bypass the ruleset. `audit.yml` keeps its filters on purpose: it is
advisory and gates nothing.

**A `workflow_call` renames the check to `<caller job> / <called job>`**, and the
two-part name cannot be flattened. Moving a job into a reusable workflow means
updating the ruleset in the same breath, or every PR blocks on a check that will
never report. The required set is `check`, `smoke / smoke`, `build / linux`,
`build / windows`, `build / macos-arm64`.

Rulesets are read with GET and written with **PUT** — a PATCH returns 404, which
reads like a permissions problem and is not one.

**The hook rules in `eslint.config.mjs` are named one by one on purpose.**
`eslint-plugin-react-hooks` also ships the React Compiler rules, and which preset
carries them has moved between releases. `react-hooks/refs` forbids writing a ref
during render, which is exactly what `PanelFrame` does deliberately.

**Prettier does not touch `*.md`.** It trims inside inline code spans, which
rewrote this file's own `` ` · ` `` separator convention to `` `·` `` — in the
line documenting that separator.

**The audit report writes to a file rather than piping.** `npm audit` exits
non-zero on any finding, and a pipe reports only the last command's status. The
summary script is a formatter; the gate is a separate `--audit-level=high` step.

**A transitive advisory is `security-refresh.yml`'s job, because Dependabot
cannot reach one.** Its npm version updates read `package.json` and never touch
a package that exists only in the lockfile; its security updates need an alert,
and alerts for development-scoped packages are auto-triaged away — a *high*
`brace-expansion` alert was dismissed the instant it was created. Where
GitHub's advisory database and npm's disagree there is no alert to dismiss at
all: `http-cache-semantics` and `source-map-js` sat in the dependency graph at
the exact versions `npm audit` flags, with none between them. Nor does the
lockfile heal itself, since `npm ci` installs it verbatim and a caret range
never floats. So it is refreshed weekly onto a branch of its own, and the pull
request that opens is gated by the same five required checks as any other —
`build / linux` is what would catch the packaging toolchain moving and breaking
the metainfo or the deb description.

**That pull request cannot be opened with `GITHUB_TOKEN`.** One created by it
fires no workflows, so the five required checks never report and the branch is
unmergeable — the same trap as a `paths` filter on a required workflow. It uses
an app token instead.

**Nor can its commit come from `git commit`.** `main` requires signed commits and
a runner has no key, so a pushed commit passes all five required checks and then
sits blocked with nothing on the checks tab to say why. The workflow builds the
commit through the Git Data API with no author or committer, which GitHub signs
for an app. It also checks out `main` by name, so a dispatch from a branch tests
that branch's workflow and still opens a pull request holding only the lockfile.

**`npm audit fix` is never given `--force`, there or by hand.** npm's suggested
fix for the moderates inside electron-builder's own tree is
`electron-builder@26.5.0` — *older* than what is pinned, and flagged as a
major, so `--force` downgrades the packaging toolchain to clear advisories that
only ever affect builds. It also stops at a transitive it considers already
satisfied, which is why the workflow follows it with a plain `npm update` of
anything still high and still fixable: `brace-expansion` stayed a patch below
its fix and kept the gate red.

**Its exit code is dropped too, like `npm audit`'s.** `npm audit fix` reports
what is *left*, not what it did, so it exits 1 for as long as anything remains
that only `--force` would move — for ever, here, given those eight moderates.
The refresh failed its every dispatch on a lockfile it had just corrected until
that status was ignored. What the step achieved is the `git diff` after it, and
whether that was enough is the gate's answer. The same reading of `npm audit`
one step later has to come off a file rather than a pipe, or `pipefail` makes
the finding the pipeline's status and fails the step regardless of what read it.

**Never pipe a long output into `grep -q`.** An Actions step runs under
`pipefail`, and `grep -q` exits on its first match — the writer upstream then
dies on a write error and *that* becomes the pipeline's status. A match early in
a long stream therefore fails the step, and the `||` branch reports the thing as
missing. `dpkg-deb -c | grep -q` said the hicolor icons were absent from a deb
that contained them. Capture once, then search with `<<<`.

**The release tag goes on after the merge**, not via `npm version` — its own tag
points at the pre-merge commit, which a squash merge leaves off `main`.

**A tag-triggered run uses the workflow as it was at that tag.** A bug in
`release.yml` cannot be fixed by pushing to `main` and re-running. Recovering
means re-cutting the tag, which the tag ruleset blocks by design.

**`release.yml` calls the same workflows `ci.yml` does**, so a release takes a
build path every PR already exercised. What is unique to it — the tag check and
`gh release create` — gets no PR coverage and is unverified until it matters.

## Pinned dependencies

Deliberate, with reasons; see `//pinned` in `package.json`. Electron itself should
stay current: it ships Chromium to the user, so an out-of-support Electron means
shipping unpatched browser CVEs.

## Style

Match the surrounding code. Comments explain *why*, not what — most existing
comments mark a decision or a trap, and that is the bar. British spelling in
user-facing text.
