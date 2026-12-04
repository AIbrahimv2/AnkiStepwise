# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.7.0] - 2026-12-03

### Added

- AnKing's new **#AK_Library** tag, which sorts the cards of Step 1, 2 and 3
  into one set of subjects, is listed as **AnKing Library** at the top, above
  the steps. Existing settings pick it up automatically.

### Changed

- The signature at the end of About is underlined in violet instead of red,
  to match the add-ons' colours.

## [1.6.0] - 2026-11-23

### Changed

- Opening Stepwise for the first time after starting Anki is instant, with
  no "Syncing": if nothing has changed since you last closed Anki (a
  restart the same day), it uses what it counted then as it is. If
  something has changed (a new day, or cards studied on your phone), it
  recounts in the background a few seconds after Anki starts, on the deck
  screen, so it's ready before you open it.

- **Settings, What's new and About are one surface** from top to bottom: the
  header, the tabs and the Save and Close bar no longer sit on bands of their
  own. Only what's between them scrolls, and it fades out at its edges.

## [1.5.0] - 2026-11-19

### Added

- Make everything in the window bigger or smaller: Cmd+= and Cmd+− (Ctrl on
  Windows and Linux) zoom it in steps, Cmd+0 puts it back to 100%, and
  Stepwise opens at the size you leave it. It's in Settings too, as Size.
- Resources show their logos (B&B, Bootcamp, First Aid, Sketchy, UWorld,
  AMBOSS, Pixorize and the rest) in the tag tree and the resource picker,
  so you can tell them apart at a glance.
  AnKing's own folders (^Systems, Subjects, ...) show AnKing's, and
  textbooks a book.
- Hide done also hides topics that would add no cards, because every card
  they have is already in your queue through another resource's topic (say,
  Physeo's Female Ligaments once First Aid's Repro anatomy is queued). They
  come back if you uncheck what covered them. With Hide done off they show
  greyed out, and hovering one says why.

### Changed

- About lists Skim with an Install button, now that it's on AnkiWeb.
- Checking a topic in the tree is instant. Its box, and its subtopics' and
  parents', change the moment you click instead of after a pause that grew
  with your Done list, and the queue's totals catch up faster too.
- Taking a topic off Queue, Later or Done (x, dd or its remove button) is
  instant too: the row goes as you press, so you can clear several in a row.

### Fixed

- With AnkiGlass, the headers that stay at the top of the tree and the queue
  as you scroll stay glass instead of turning dark, and nothing shows through
  them: rows go out of sight as they reach a header, and each step or
  resource pushes the last one's header away instead of sliding over it.

## [1.4.0] - 2026-11-17

### Added

- **⌘S saves Settings** (Ctrl+S on Windows and Linux).

### Fixed

- With AnkiGlass, Save and Close sit in a bar across the bottom of the
  Settings window, like the tabs across its top, instead of a narrower panel
  partway down it.

## [1.3.0] - 2026-11-17

### Added

- **Liquid Glass with AnkiGlass.** On a Mac with AnkiGlass installed, the
  Stepwise window and its Settings, What's new and About window get the
  same glass as Anki's main window. The tree's and the queue's headers turn
  solid while the list scrolls under them, so it doesn't show through.
  **Glass on add-on windows** in AnkiGlass's Settings turns it off.

### Changed

- **`t` and `T` change tab in the queue** (Queue, Later, Done), next and
  previous, as they go through Skim's views. `gt` and `gT` still work.
- **The keys you press show on screen**, in a frosted pill over the corner of
  the list they went to, and fade once you stop, so a screen recording shows
  what was pressed. Quick presses build a short trail (`1 0 j`), a key pressed
  again shows with a count (`j ×5`), and a number typed before a move stays
  until it's used. As in Skim.
- **Settings, What's new and About share one window**, a tab each, instead
  of a dialog over the queue: wider and easier to read, with each version's
  changes beside its number and the other add-ons laid out as cards. Save
  keeps the window open and says Saved; the queue picks up the change at
  once.
- **The signature at the end of About signs itself**, stroke by stroke, as
  if written by hand when you scroll to it.
- Add-on emoji stand on their own now, without a box around them.
- About ends with links to AIbrahimv2's LinkedIn and Instagram, under the
  signature, and the signature opens AIbrahimv2's website.
- **A colour picker for the tag colours** in Settings: pick any shade from
  a colour square and a hue slider, with Colorful Tags' colours a click
  away. You can still type a hex code.
- **⌘, opens Stepwise's settings** on a Mac while its window is in front,
  instead of Anki's Preferences. Anywhere else it still opens Anki's.

### Fixed

- **Skim shows your plan as it is now.** Topics you queue, finish or save
  for later while Skim is closed show that way the next time you open it,
  along with its "Again in" colours and its verdicts. Until now, Skim could
  show your plan as it was when you last had Skim open.

## [1.2.0] - 2026-11-17

### Added

- **What's new and About, beside Settings.** Settings now share a window with
  What's new (this list of changes, with the ones since you last looked marked
  New) and About (links to the code and to report a problem, whether AnkiWeb
  has an update, and AIbrahimv2's other Anki add-ons, with an Install button).
  Open them from ⋯ → What's new or About. A dot on ⋯ says there's an update
  you haven't read about.
- **One notice after updates.** When any of AIbrahimv2's add-ons is updated, a
  card at the bottom of Anki's main window says so once, with a link to
  what's new.
- **See a topic's cards in Skim.** If [Skim](https://github.com/AIbrahimv2/AnkiSkim)
  is installed (a fast card browser with vim keys), `b` (or `p`) on a topic,
  or **Browse cards in Skim** in its right-click menu, shows the topic's cards
  there.
  While Skim is open, moving through topics shows each one's cards, and the
  keys stay in Stepwise. The cards come from Stepwise's own index, so there's
  no wait for Anki's tag search. The queue panel takes `b` and `p` too, and
  Skim follows its cursor; on a resource's row it shows all the resource's
  topics.
- **`b` browses a topic's cards from the keyboard**, from the tree or the
  queue panel (on a resource's row, all its topics): in Skim when it's
  installed, otherwise in Anki's browser. `Shift+B` always opens Anki's
  browser.
- **`?` shows every key**, grouped by where it works; so does **⋯ → Keys**.
- **Skim knows your plan.** Skim reads each card's tags against the topic you
  opened it on, and Stepwise tells it which resources you've pinned and what
  you've queued, done or saved for later. Skim can then put your resources
  first, show which other systems a card comes up in (and whether you've done
  them), and say whether to unsuspend a card now or wait for the system it
  mostly belongs to.

### Changed

- **Opening Stepwise is instant, even right after Anki starts.** Card counts
  are saved when you close Anki and read back when it opens (about 40 ms),
  instead of being counted from scratch every launch (0.7 to 1.6 s on a full
  AnKing deck, competing with Anki's own startup). Nothing is counted while
  Anki starts. The window is also made ahead of time, a few seconds later, so
  even the first open is as quick as the rest.
- **"Syncing" while counts catch up.** The saved counts are from last
  session, so when you open Stepwise it brings them up to date in the
  background and says "Syncing" beside the recount button until it's done.
  Until then, checking a topic off asks Anki which cards are under it, so it
  never acts on out-of-date tags.

### Fixed

- Esc in Settings or the list of keys closes just that dialog, not the
  whole Stepwise window.
- The deck-screen meter kept showing the numbers from the last count until
  you opened Stepwise (after a study session, say). It now recounts by itself
  shortly after the deck screen shows, never while Anki is starting.
- `gg` selected the first topic without scrolling back up to it, so the list
  stayed put until you moved down and up again. Jumping up to a step or
  resource row (`10gg`, `Ctrl-u`) could do the same.

## [1.1.1] - 2026-11-09

### Changed

- **Laxer search.** Each word still has to appear somewhere in a topic's path,
  but now as part of a word, with another ending (`developmental` finds
  Development), with a typo (`devlopment`, `pyschiatry`), or as a common
  abbreviation (`msk`, `peds`, `heme`, `gi`, and back). "And", "of" and other
  little words are skipped. Words matched loosely are highlighted too.
  "childhood development" now finds 9 topics instead of 4.
- **The resource you're in stays in view.** While you scroll through a
  resource's topics, its row stays pinned under the step header, so it's clear
  which resource the selection is in; the next resource slides up over it.
  "Other tags" pins like a step header too.

### Fixed

- The highlight after showing a topic in the tree eases into the row's normal
  highlight, instead of jumping to a darker blue when it finished.
- With **Hide done** on, search counted done topics it then hid, so "Match 1
  of 4" showed one row and `n` couldn't reach the rest. Done topics are now
  left out of the results, and turning Hide done on or off redoes the search.

## [1.1.0] - 2026-11-09

### Added

- **Vim keys in the queue panel.** `Shift+L` moves to the queue and `Shift+H`
  back to the topics (in a narrow window they switch which one shows). There,
  `j`/`k`, `gg`/`G`, `Ctrl-d`/`Ctrl-u` and numbers move a cursor; `Space` checks
  a topic off (or queues it, in Later and Done), `s` moves it to Later, `x` or
  `dd` removes it, `Enter` shows it in the tree, `h`/`l` close and open a
  resource, and `gt`/`gT` change tab.
- **Numbers before tree keys, like vim.** `10j` and `8k` move that many rows (the
  arrow keys work too), `10G` or `10gg` go to row 10, and `3n` goes three search
  matches on. A number before `Ctrl-d` or `Ctrl-u` sets how far they move until
  you reopen the window. The number shows in the tree's corner until it's used,
  and Esc cancels it.

### Fixed

- `Ctrl-d`, `Ctrl-u` and `Ctrl-r` now work on a Mac. Anki's web view reports the
  Control key differently there, so they did nothing.

### Changed

- The default shortcut for the Stepwise window is now Cmd/Ctrl+Shift+S (it was
  Cmd/Ctrl+Alt+Q). If you already have a saved shortcut, it stays until you
  change it in Settings.
- **A tidier queue.** In Queue and Later, a topic's folder is always a heading
  above it, once per folder, instead of sometimes a heading and sometimes a line
  underneath. Every row is one line, with marks, names and headings on the same
  left edges, and numbers share one style.
- **Click the ring to check a topic off**, and the check to take that back. They
  replace the ✓ and undo buttons. Later and Remove appear beside the number when
  you hover a row, so names get the full width.
- The "unsuspended" and "tomorrow" captions beside a row's number are gone. The
  number's tooltip has the same details.

## [1.0.0] - 2026-11-09

### Added

- **Renamed to Stepwise** (from Tag Queue). The window's title bar, the
  deck-screen meter, the Tools menu, the Browser menu and the package
  (`stepwise.ankiaddon`) carry the new name. There's no logo: the name
  alone, as before. The add-on's folder and the key your queue is saved
  under are unchanged, so updating keeps your queue and settings.
- **No header in the window.** The page is all queue: Recount and the ⋯
  menu (Colorful Tags import, Settings) sit at the end of the search
  toolbar, and the title, subtitle and icon are gone (the title bar names
  the window).

- **Jump between search matches**: like vim's `/pattern<Enter>`, Enter
  (Shift+Enter) in the search box goes to the next (previous) match and
  hands the keys to the tree, where `n` / `N` move between matches
  (wrapping around); the bar shows "Match 3 of 47". Esc leaves the search box
  with the results kept; Esc again clears the search.
- The tree remembers which folders are open and which step sections you
  closed, across restarts (kept in the Anki profile).
- **Undo and redo** for changes made in the Stepwise window: `u` or
  Cmd/Ctrl+Z undoes, `Ctrl-r` or Cmd/Ctrl+Shift+Z redoes, up to 50 steps.
  Undoing a check-off also re-suspends the cards it unsuspended (if still
  unstudied), and only what that action changed is put back.

- **Settings** inside the Stepwise window (⋯ → Settings…), replacing the
  JSON config editor: daily limit, count mode, unsuspend on check-off,
  resource-folder patterns with a live preview of what they match, pinned
  resources, the deck-screen meter, a recorded keyboard shortcut, and the
  status colours (swatches or hex). Anki's Config button for the add-on opens
  it too. Saving applies right away: a recount when the count mode or folders
  change, a new shortcut on the Tools menu, and recoloured sidebar tags.

### Changed

- **The tree shows one number and one bar per topic.** The Suspended,
  Waiting, Total and Status columns are now **Left** (cards still
  suspended) and **Progress**: a bar of the topic's cards, studied in green,
  then waiting (unsuspended, not studied yet) in a lighter green, then the
  still-suspended rest, with the unsuspended percentage beside it. Waiting
  cards count toward the percentage, since there's nothing to unsuspend for
  them. The bar used to count subtopics done, so it disagreed with the card
  numbers next to it; that count is now in the bar's tooltip, with studied,
  waiting, buried, still-suspended and total cards. Topics with nothing
  unsuspended yet show no bar, and Later and Done keep their marks. In
  narrow windows the bars shorten instead of columns disappearing.
- Pinned resources sort alphabetically, in the tree, the resource picker and
  Settings. They used to keep the order they were pinned in (or imported from
  Colorful Tags), with no way to rearrange them.
- **The new-card count follows sibling burying.** With **Bury new siblings**
  on in a deck's options (as in AnKing's preset), Anki shows one new card per
  note a day, so the meter, each topic's count, "Adds +N" and Fill queue now
  count a note once, leave out buried cards, and leave out notes with a
  sibling due for review today: they count on the day Anki can show them.
  Decks with the option off count every card. A queue row's tooltip says how
  many more come after today, and a topic with nothing until tomorrow says
  so. On one real queue this took the meter from 162 to 140.
- **Narrower windows.** The window can now be as narrow as 440px (it was
  860px). As it narrows, the tree's columns tighten, its bars shorten and
  levels indent less, so topic names stay readable; the
  queue panel puts the limit on its own line and slims its footer buttons.
  Below 760px a Topics / Queue switch at the top shows one at a time
  (choosing a topic in the queue, or pressing `/`, goes back to the topics).
  Settings and the import dialog fit the window too.
- The tree's keys work as soon as the window opens (no click first), and
  from anywhere on the page that isn't a text field, button, menu or
  dialog.
- The tree's Progress column is down to one thing per row: the card bar
  (numbers in its tooltip), or a bookmark for Later and a check for Done
  (dates in the tooltip), all ending at one edge. The Queued badge, the queued/Later counts inside folders and
  the 320/507 fractions are gone: the ticked box and the queue panel already
  show those.
- Done now covers topics you never queued or coloured: any tag whose every
  card is studied is marked completed (and turns green with Colorful Tags),
  dated the day its last card was first studied. It applies in resources
  you use (any queued, Later or completed topic), no deeper than the deepest
  one you have there, and only the highest finished tag in each branch. On
  the author's collection that's about 1,950 topics; sweeping every tag
  would have been 17,400, mostly UWorld/AMBOSS question IDs.
- The Done tab loads 100 topics at a time ("Show more"), so replies stay
  small: with 2,000 topics done, each click sent 700 KB before.
- The tag tree uses vim keys: `j`/`k` move, `h`/`l` close or go up / open
  or go in, `gg`/`G` top and bottom, `Ctrl-d`/`Ctrl-u` half a page, `o` opens
  or closes. Save for later moved from `L` to `s`. Arrow keys still work.
- "Watched" is now "checked off" (the meter reads "3/9 checked off", the
  button **Clear checked**), since not every resource is a video.
- Queue and Later show their card counts at the right edge, with each row's
  buttons just left of them.
- The details bar under the tree drops the counts the row already shows
  (suspended, waiting, total) and keeps the clean name, its step and path,
  what queuing it would add, and its status badge.
- The ⋯ menu's option toggles moved into Settings; "Edit config…" is gone
  (it opened the Add-ons window with the main window instead of the add-on
  manager and failed with `'AnkiQt' object has no attribute 'mw'`).

- The queue is a daily plan. ✓ checks a topic off (unsuspending its cards)
  but keeps it in the queue, and the meter counts new cards (never studied,
  suspended or not) across queued and checked-off topics, so checking off doesn't
  shrink it; studying does. Topics leave by themselves once every card is
  studied, and unfinished ones carry over. "Complete all" is replaced by
  **Clear checked**, and checked-off rows can be unchecked.
- `count_mode` defaults to `"new"` (setups that were switched to
  `"suspended"` automatically are moved back once).
- Queue and Later show one number per topic and per resource group, in one
  column labelled **New cards** at the top (the breakdown is in each row's
  tooltip), lined up with the topic's name rather than midway down the row.
- Separate facts are laid out apart instead of strung together with "·": the
  meter, details bar, search bar, Later fill bar, status badges, resource
  picker and toasts (a headline with details underneath).
- Dark mode meets WCAG AA contrast against Anki's real dark theme: faint
  text was 1.6:1 there; text and icons now pass everywhere, including
  hovered and selected rows and toasts.
- Course-order numbers are dropped from tag names everywhere except the main
  tree (`03_Pharmacology` shows as "Pharmacology" in the side panel,
  breadcrumbs, folder labels and toasts). Names that are only a number, like
  UWorld question IDs, are kept.
- Queue and Later are grouped by resource, with topics that share a parent
  folder clustered under it, a unique card count per group, and group buttons
  (complete all / move to Later / move to queue). "Order added" shows the flat
  list.
- Topics whose every card is studied count as done: they show "Done" in the
  tree and progress, and leave Queue/Later automatically (with a note why).
  Topics whose cards are only unsuspended stay in the plan.
- Done rolls up: when everything under a folder is done (completed, or every
  card studied), the folder is marked complete in place of its children's
  entries. It never climbs past a resource. On the author's collection this
  turned 179 Done entries into 117.
- Cards already unsuspended but not studied yet, including ones buried by
  sibling settings, count as waiting (the lighter part of the card bar)
  rather than left to unsuspend, so a topic whose cards are only buried no
  longer looks like it has cards left to unsuspend.
- Clicking a row in Queue, Later or Done reveals that tag in the tree (opens
  its folders, loads enough of a big folder, clears search or a narrower
  resource filter, shows done topics if hidden) instead of needing a
  double-click that searched for it.

### Performance

- Card counts (the meter, "queuing it adds…", search summaries, Fill queue,
  the deck-screen meter) now come from an in-memory index of which cards sit
  under which tag, instead of Anki searches. Anki's `tag:` search runs a regex
  over every note per tag, so a 20-tag queue took ~3 s per click; it now takes
  ~10 ms, and search went from up to ~20 s to ~20 ms.
- Completing/unsuspending finds suspended cards from the index plus one SQL
  check instead of a search.
- The window opens instantly on the last index while a fresh one is built in
  the background (also pre-built a few seconds after Anki starts), and the
  index build itself is faster.
- Folders load 300 children at a time with a "Show more" row (UWorld folders
  hold 4,000+ tags), and off-screen rows skip layout.
- The deck-screen meter updates in place instead of re-rendering the whole deck
  list, and the Browser sidebar redraws its colours only when you switch to it.

### Added

- Initial version.
- **Stepwise window** (Tools → Stepwise, Cmd/Ctrl+Alt+Q), a React web UI
  that follows Anki's light and dark themes. It has a tag tree grouped by
  resource with checkboxes to queue topics, new and total card counts,
  per-resource progress bars, search with highlighted matches, a right-click
  menu, toasts, and keyboard navigation (vim keys, Space to queue, / to
  search).
- **Later** status for topics that don't fit this session: save from the tree
  (bookmark button or **s**), the right-click menu, the Browser sidebar, the
  over-limit warning (**Move to Later**) or a search (**Later** saves every
  match). Later topics don't count toward the limit; **Fill queue** queues the
  oldest ones that fit. They get their own sidebar colour (`later_color`).
- **Step sections**: the tree and search results group resources under
  colour-coded Step 1 / Step 2 / Step 3 headers that stick while scrolling, and
  queue rows show a step chip.
- **Resource filter** next to the search box: show and search all resources,
  your pinned resources, a whole step, or a single resource, grouped by step.
  The choice is remembered.
- **Queue all matches**: one click queues every search match that isn't already
  queued or completed. It previews the new cards that adds, asks for
  confirmation if the total would go over the limit, and is disabled when the
  search hits the 200-match cap.
- **Unique-card meter** against a configurable session limit (150 by default).
  It counts cards shared by several queued topics only once, and shows what a
  selected topic would add before you queue it.
- **Complete** a topic (or all of them) to mark it done and unsuspend its cards.
  Completed topics are listed with their date and can be re-queued.
- **Deck-screen meter** under the deck list (and under Exam Timeline, if
  installed).
- **Browser sidebar** context menu to queue or complete the selected tags.
- **Colorful Tags** integration: queued and completed tags are coloured in the
  sidebar automatically, plus a one-time import of existing colours.
- Queue state is stored in the collection, so it's per profile and syncs.
- `tools/devserver.py` runs the UI in a browser against a copy of a real
  collection, for frontend work with live reload.
