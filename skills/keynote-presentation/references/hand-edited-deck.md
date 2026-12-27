# Working in a deck the user edits by hand

Recipes from a 30-slide research talk built over several sessions (Dec 2026) while the user edited the same deck
in Keynote. Everything here was tried; the failures are listed with what worked instead.

## Ground rules

- Never rebuild over a hand-edited deck. Rebuild only into a new file.
- Save the deck (`tell application "Keynote" to save document "<name>.key"`) before any risky call.
- Slide numbers shift when the user inserts slides: find a slide by its title, not by an old number.
- Element indices shift when the user adds or deletes objects: re-read `get_slide_content` right before
  each delete or move. Check what you delete (file name, text) inside the same AppleScript, and `error` out
  if it is not what you expect.
- Calls that bring Keynote to the front (builds, UI scripting, copy/paste) let the user's keystrokes land in
  the deck: a title became "su", a bullet "vi". Ask before such calls. After them, re-read every text item of
  the slide and restore what changed (`set object text`, then `position`; font and size survive).
- `text item` indices from AppleScript include phantom title placeholders (an item with the title text, one
  with empty text at 0,0). Ignore them.

## Images and movies

- `make new image with properties {file:POSIX file "/abs/path.png"}` inserts an image; with an `.mp4` it
  inserts a movie. A movie gets a "Start Movie" build on click automatically. `set repetition method of
  movie i to loop` makes it loop.
- Never `set file name` on a movie: it hangs Keynote (force quit needed). Delete the movie and insert the new
  file. The new object lands on top of everything (z-order is not scriptable): delete and re-add anything
  that must lie above it.
- `set file name` on an image works but keeps the frame's aspect and can reset position and size. Set
  `position` and `width` again afterwards and compare with where the user had put it.
- Under script an image's aspect ratio is locked (setting `height` rescales `width`).
- Tag rendered movies bt709 (ffmpeg `-colorspace bt709 -color_primaries bt709 -color_trc bt709`) so a white
  background matches the slide.

## Lines and arrows

- AppleScript has no stroke API and cannot copy lines (`duplicate` → "Lines can not be copied").
  `styled_line` renders a PNG, which the user cannot restyle.
- To reuse a styled line from another slide (colour, width, sketch stroke, arrowhead), copy and paste it:
  ```applescript
  tell application "Keynote"
      activate
      tell document "Deck.key"
          set current slide to slide 6
          set selection to {group 2 of slide 6}   -- or {line 1 of slide 6}
      end tell
  end tell
  tell application "System Events" to keystroke "c" using command down
  tell application "Keynote" to tell document "Deck.key" to set current slide to slide 17
  tell application "System Events" to keystroke "v" using command down   -- once per copy needed
  -- if it was a group: select the pasted groups, then
  tell application "System Events" to tell process "Keynote" to ¬
      click menu item "Ungroup" of menu 1 of menu bar item "Arrange" of menu bar 1
  ```
  Delete the extra pasted items, then place each line with
  `set start point of line i to {x1, y1}` and `set end point of line i to {x2, y2}`. The arrowhead stays at
  the end point. The result is a native line the user can edit.

## Text

- `set characters a thru b of object text of t to "↔"` replaces each character (gives "↔↔↔"): replace one
  character, then `delete characters (a+1) thru b`.
- A glyph the font lacks (CMU Serif has no ↔): set that character's font alone,
  `set font of character k of object text of t to "STIXTwoMath-Regular"`.
- Text boxes and shapes cannot get a fill or border by script (a new shape is blue). Put a PNG behind them
  (a white rounded chip, a box with a baked-in border).
- AppleScript words that cannot be variable names: `it`, `kind`, `before`, `after`.

## Builds, actions, transitions

- Build tools fail with "Could not find the Animate inspector" when another window is `window 1` (Colors
  panel, Build Order) or when the inspector is hidden (clicking the toolbar Animate button toggles it).
  Address the document window by name: `window "Deck.key"` of process "Keynote".
- Animate inspector layout: `splitter group 1 of w` holds a radio group (Build In / Action / Build Out) and
  buttons "Add an Effect", "Change", "Build Order"; the effect list is
  `scroll area 1 of pop over 1 of button "Add an Effect"` with one button per effect ("Appear", "Rotate", …).
- Rotate action: text fields with description "Angle" and "Duration"; set with `focused`, cmd-A, keystroke
  the value, Return. Check the value afterwards.
- Reordering builds: the Build Order table takes a mouse drag only. Post the drag with Quartz events
  (`uv run --with pyobjc-framework-Quartz`): read the rows' `position`/`size` by accessibility, then mouse down
  on the row to move, about 25 dragged steps to the top edge of the target row, mouse up, and put the pointer
  back. A re-added movie's build lands last, so this restores its place.
- The "Build Order" window can take a few seconds to appear after its button is pressed, and View > "Show/Hide
  Build Order" can read stale: press once, then poll for the window instead of pressing again.
- To hold a movie on its first frame until a click: a movie with an Appear build plays as soon as it appears,
  and Format > Movie "Start movie on click" is disabled once it has a build. Put a white rectangle over the
  movie and give the rectangle a Build Out (Disappear) on the click that should start it; the movie shows its
  first frame underneath. (The user's method; a first-frame still under the movie needs z-order changes that
  scripting could not make: the Arrange menu stayed disabled.)
- The distance of a Move action is not settable by script. For an exact motion (one bond length) render a
  movie instead.
- Your own build loop (works for lines and movies, which the build tools do not take): `set selection to
  {obj}`, click radio button "Build In" (by `description`) of `radio group 1` of the splitter group, click
  "Add an Effect", click "Appear" in its popover. Builds are numbered in the order they are added. To remove
  one, select the object, click "Change", choose "None". If the inspector shows Format, click the toolbar's
  `first radio button of group 1 of toolbar 1 of w whose description is "Animate"`. Close a floating
  "Text Color" panel first.
- "With Build" timing: click "Build Order" in the inspector; the floating window "Build Order" has
  `table 1 of scroll area 1` (one row per build) and `pop up button 1` (Start: On Click / With Build N /
  After Build N). `select row i of table`, click the pop-up, click the menu item that starts with
  "With Build". The window closes itself when the inspector changes.
- `set_slide_transition(effect="magic_move")` works. Magic Move pairs objects that use the same image file on
  consecutive slides, so a figure glides into its place on the next slide. The target must be the next slide.
- Builds are invisible in a screenshot. Verify them with a PDF export
  `with properties {all stages:true, skipped slides:false}`: one page per build stage.

## Deck size

Every embedded movie and screen recording is stored in the `.key`. In git: GitHub warns above 50 MB and
refuses files above 100 MB, and every commit stores a full copy. Compress screen recordings to H.264 before
inserting them.
