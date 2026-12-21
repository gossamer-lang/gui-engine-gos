# Changelog

## 0.8.3 - Terminal selections in the scrollback

- A terminal selection stays on its text while the view scrolls and output arrives, instead of on its place on the screen.
- Dragging a selection past the top or bottom edge scrolls and goes on selecting, faster the farther out the pointer is; the wheel extends a selection being dragged; Shift and a click move its end.
- Select All takes the whole scrollback, not just the rows on the screen.
- `select` takes rows off the view, and a snapshot's `selection` can have them.
- Scrolling a terminal starts from the rows it shows, also when output arrived since it last scrolled.
- A zone the shell marked ends after its last character, so selecting a command's output takes all of it.

## 0.8.2 - Focus reports in terminal views

- Programs that track focus (DECSET 1004), such as vim, learn the current focus as soon as they turn tracking on, and hear the first time the view takes focus.
- Requires Gossamer 0.93.3 and windowing-gos 0.4.8.

## 0.8.1 - Shells leave the launch id behind

- Programs started in a terminal no longer inherit the application's startup id or activation token, so their windows open in front.
- Builds on windowing-gos 0.4.6. Requires Gossamer 0.87.0.

## 0.8.0 - Unicode data from ICU4X

- Bidi classes, mirroring, line break classes, scripts, and emoji presentation come from ICU4X instead of the engine's own Unicode 15.1 tables, so characters added since then order, break, and shape correctly.
- Builds on windowing-gos 0.4.6. Requires Gossamer 0.87.0.

## 0.7.0 - Gossamer 0.87.0

- A menu taller than its window scrolls by wheel, arrow keys, or resting the pointer on its edge band.
- Menu entries report their bounds to assistive technology.
- Terminals report selection changes (`Selected`) and focus loss (`Unfocused`).
- A popup hears `PointerLeave` when the pointer moves off it.
- Builds on windowing-gos 0.4.6. Requires Gossamer 0.87.0.

## 0.6.3 - Gossamer 0.84.3

- Builds on windowing-gos 0.4.3. Requires Gossamer 0.84.3.

## 0.6.2 - Gossamer 0.82.2

- Builds on windowing-gos 0.4.2, whose event words, handles, and float bits keep their exact bits under Gossamer 0.82.2's checked `as`; with 0.4.0 a negative coordinate or a high handle stopped the program. Requires Gossamer 0.82.2.

## 0.6.1 - Docked and fullscreen windows

- A window docked before it first shows is laid out at its docked size from the start, so a terminal in it starts its program at that size (macOS).
- Arranging windows from a fullscreen window takes it out of fullscreen first, so it is laid out together with the windows on the desktop it returns to (macOS Spaces).

## 0.6.0 - Arranged windows

- `Effect::Arrange` lays windows out side by side over a display: in a grid, columns, rows, or with a main window along an edge or in the middle.
- Arranged windows leave out minimized windows, docked windows and windows on another virtual desktop, and a maximized or fullscreen one gets its frame back first.
- Arranged windows come to the front together while the user is in one of them, and that one keeps the focus.
- A dialog stays centred over the window it belongs to, and on the display, when that window is arranged.
- A window docked before it first shows opens docked, with no jump from where it opened.
- A docked window moves and resizes in one step on X11.
- `UiMsg::WindowFullscreenChanged` tells the application when a window enters or leaves fullscreen, whether it asked or the desktop did.
- Requires Gossamer 0.82.0 and windowing-gos 0.4.0.

## 0.5.0 - Gossamer 0.81.1

- Requires Gossamer 0.81.1 and windowing-gos 0.3.0.

## 0.4.0 - Gossamer 0.81, table headings line up

- Requires Gossamer 0.81.0 and windowing-gos 0.2.0.
- A table's column headings follow their column's alignment, so headings over right-aligned numbers sit over the numbers.
- A heading too long for its column is cut short instead of running into the next one.
- An end-aligned column shows its sort arrow at its start, clear of the heading.

## 0.3.1 - Closing a terminal on Windows never hangs

- Closing a terminal on Windows no longer hangs when its program keeps running after the console closes.
- A program that ignores its console closing is ended after five seconds, as Windows does for console windows, so it no longer runs on in the background.

## 0.3.0 - Version numbers that mean what they say

- 0.2.8 through 0.2.25 should have been minor releases, not patches: they raised the minimum Gossamer (0.78 in 0.2.8, 0.79 in 0.2.22), changed behavior, and 0.2.22 added fields to `TextStyle` and `terminal::ViewOptions` and replaced the text stack. From now on, any release that can break a build bumps the minor version.
- Background jobs no longer panic when reporting progress right after the machine starts.
- Rich list and quote edits return an error instead of panicking when a block has no parent.

## 0.2.25 - Old font caches cleaned up

- Font cache files in older formats are deleted after 30 days unused, so apps still using one keep it.

## 0.2.24 - No busy loop behind a hidden terminal

- A terminal no window shows, such as a tab in the back, no longer keeps the loop awake with an animation or layer deadline its last paint set.
- A terminal animation that is due waits for its window's next frame instead of waking the loop until then.

## 0.2.23 - Terminal output after a late frame

- Terminal output and pastes no longer stall when the loop runs late for a frame it held a terminal's wake for.

## 0.2.22 - Shaping with harfrust, fonts through skrifa

- Text is shaped by harfrust, the Rust port of HarfBuzz: every script HarfBuzz shapes, Myanmar, Khmer, Thai, Tibetan and Sinhala among them, Apple's `morx` and `kerx` tables, and positioning that follows a variable font's location.
- Fonts are read through skrifa: CFF2 outlines, every variation axis, and line metrics that change along them.
- Color glyphs in `COLR` (versions 0 and 1, gradients and blend modes included) and `sbix`, the formats of Windows' and macOS's emoji fonts, draw in color. A color font's plain glyphs draw in the text's color.
- Bitmap fonts (`EBDT`), such as Terminus and Cozette in OTB form, draw from their bitmaps.
- `TextStyle::features` turns OpenType features on or off, such as `ss01 zero -calt` or `cv01=2`.
- Italic text draws in its family's own italic face where it has one, instead of slanting the upright face.
- Bold text in a family drawn at axis settings (`instance_family`) draws in that family's bold instead of the fallback sans.
- Terminal views take `font_features`, `font_variations`, `bold_font`, `bold_weight`, `italic_font` and `bold_italic_font`.
- Text not yet in the layout cache shapes faster, and much faster in coding fonts with many ligatures.
- The installed fonts' catalog is read again once, to mark `COLR` and `sbix` fonts as color fonts. Its cache keeps each coverage list once, so it is several times smaller and loads much faster.
- Font files load and the installed fonts' catalog builds at background priority, behind drawing and terminal output.
- Requires Gossamer 0.79.0 and builds on windowing-gos 0.1.23.

## 0.2.21 - Program status and attention requests

- Terminals answer the Program Status Protocol's query (OSC 7501) and report what programs say they are doing as `Event::Status`: idle, working, blocked with what they wait for, done, error, or clear.
- Kitty's desktop notifications (OSC 99), in parts or base64, arrive as `Event::Notify`, and their query is answered.
- A program's request for attention (OSC 1337 RequestAttention) arrives as `Event::Attention`.
- A window command bound to Ctrl+Shift+C, Ctrl+Shift+V, Shift+PageUp or Shift+PageDown takes the chord from the terminal's own copy, paste and scrolling, so applications can rebind them.

## 0.2.20 - Folder watches

- `Effect::WatchFolder` delivers `UiMsg::FolderChanged` once as the watch begins and then each time a file in the folder is made, removed, renamed or written, from a thread that runs only while the watch does; `Effect::UnwatchFolder` ends it.

## 0.2.19 - Silent jobs in front

- A terminal reports a job that writes nothing, such as `sleep`, as its foreground job once the job starts, instead of only when it writes.

## 0.2.18 - One clipboard

- The binding reaches the engine's clipboard: `clipboard_text`, `clipboard_set_text`, `clipboard_has_text`, the primary selection, MIME data and `clipboard_is_memory`. A wrapper that forwards to them shares one board with the terminal's copies and a program's OSC 52 writes, the in-memory board included.

## 0.2.17 - System fonts from the first frame

- `fonts::preload_family` registers an installed family at once, from the files fontconfig, Core Text or the Windows font registry name, so text in it draws from the first frame instead of switching to it once the installed fonts' catalog is read. The binding's `preload_font_family` reaches it.
- A family named by its style-specific name, as fontconfig and desktop settings name it ("Lilex Light" of the family "Lilex"), draws in that face instead of the fallback. Catalog records and faces carry that name as `legacy_family`, and the catalog is read again once to learn it.

## 0.2.16 - Timers on time

- A timer no longer wakes the event loop before it is due when the system clock is being corrected. Builds on windowing-gos 0.1.19.

## 0.2.15 - Fonts from a file

- `fonts::register_file` registers a font file, every face of a collection, at once, so text in an installed family can draw in it before the installed fonts' catalog is read. A file no process of the user can change is mapped rather than read into memory, and a later load of the same file reuses its faces.
- The binding's `register_font` and `register_font_file` answer the families they add.
- A registered variable font with no bold face beside it also draws its family's bold.
- Builds on windowing-gos 0.1.18.

## 0.2.14 - Shells start at their window's size

- A terminal's program starts once its view sizes the screen, so a shell draws its prompt once instead of erasing and redrawing it at startup. A terminal no view shows, such as a tab in the back of a window, starts after a short wait at the size a view last gave the session's terminals.
- Closing a terminal hangs it up, as closing any terminal does, instead of killing its program: a shell saves its history and hangs up its jobs before it ends, and closing never waits on a program that ignores the hang-up.
- `Event::NotStarted` reports a program that could not start once the screen was sized.
- `Widget::quick_pick` lists an application's own items the way the palette lists commands, narrowed to those holding what is typed, and reports the one chosen.
- `Event::Foreground` names the job running in front of a terminal's program and its directory, each time either changes.
- The command palette finds the commands holding what is typed anywhere in their name, which it shows after its category ("View: Zoom In"), and Tab completes the search to the highlighted command. It shows as one panel, only as tall as the commands it lists.

## 0.2.13 - Cursor blinks without repaint

- macOS: a blinking cursor gets its own layer, so a blink no longer repaints the window.
- `PaintCx::fill_overlay` draws a fill that can be shown this way.
- Builds on windowing-gos 0.1.17.

## 0.2.12 - Less CPU for streaming output

- A terminal's reader thread now only reads while output streams. It copies each read into a buffer of up to 64 KiB and goes straight back to reading. When a read finds nothing, it spins briefly, then hands the whole buffer to the parser thread before it waits. The parser and the window are woken once per burst of output instead of once per read. On macOS, where each read gets only a kilobyte, the program writing output no longer stalls while the reader parses.
- A single read after a pause, such as the echo of a keystroke, is parsed on the reader thread when the parser is idle, so it reaches the screen without waking the parser.
- The reader returns freed memory to the allocator only after it parsed output itself, not before every wait. Compacting the history wakes only the parser thread, which allocates nearly all of the rows.
- While output streams, the event loop wakes once per frame instead of once per write as well as once per frame. A paste still sends each part as soon as the terminal takes the last.
- macOS: a scrolling terminal is shown in layers of its own below the window's surface. Scrolling no longer copies the screen; each frame copies only the rows that changed. A line of output every 16 ms takes less than half the CPU it did. `GUI_RINGS=0` turns this off.
- A stream dense with escape sequences is checked for strings the parser must not see in one pass over it, instead of a new search after each escape.
- Builds on windowing-gos 0.1.16 and wezterm-lite 0.1.10, which parses unicode and colored output faster.

## 0.2.11 - Lighter frames, a parser that keeps up

- Terminal output that keeps coming goes to the parser thread once output is waiting after a read's parse, and stays there until output pauses for longer than the parser takes to wake, where it used to come back to the reader after each batch and wake the parser again. On macOS the reader makes one read per wake instead of a second that finds nothing.
- A terminal keeps its scrolled rows in the byte order window surfaces take, so a frame that scrolls copies them unchanged instead of swapping red and blue in every pixel.
- Text blends into a frame faster, with the same pixels: pixels a glyph does not cover are skipped, and the rest blend without a division.
- While output streams faster than frames paint, the next output frame waits at least as long as the last one took to paint, so painting leaves the thread time for other work.
- A frame rasterizes on one thread per physical core, less one left to the program's other work, such as parsing the output it shows.
- Laying out a terminal row's text makes one string per run instead of four.
- Raster layers a window stopped using go sooner.
- The installed fonts the toolkit reads for its own fallback stay in the engine: the whole catalog no longer reaches the application as a message it never asked for, and a face the toolkit loads no longer rebuilds the application's windows.
- The font cache streams to disk as it is written instead of being built in memory first.
- Builds on windowing-gos 0.1.15 and wezterm-lite 0.1.9.

## 0.2.10 - Lighter repaints, fewer terminal wakes

- Terminal output that parses faster than its parser thread wakes is parsed on the thread that read it: the parser thread measures how long a wake takes, and a reader hands it output only when parsing takes longer than reading and that wake. On macOS, whose pseudo-terminal hands over about a kilobyte at a time, output no longer wakes the parser for each read.
- macOS: a terminal's reading and parsing threads run at the user-interactive quality of service.
- A frame no longer asks the system how many processors it has, which on Linux reads the cgroup's CPU quota from files: the raster pool asks once.
- A frame and an event share the window's command table instead of copying it.
- Builds on windowing-gos 0.1.14.

## 0.2.9 - Quieter when idle, faster when scrolling

- A caret stops blinking and stays lit 10 seconds after the last input or terminal output, and blinks again on the next, so an untouched window asks almost nothing of the system.
- Terminal output that scrolls past a full scrollback parses about 20% faster, with wezterm-lite 0.1.8.
- macOS: builds on windowing-gos 0.1.13, whose quiet windows free their spare display buffers and which loads fewer system frameworks.

## 0.2.8 - Optional parts and paste fixes

- Markdown and HTML import, SVG, JPEG and GIF are features (`markup`, `svg`, `jpeg`, `gif`), all on by default; an application that turns one off leaves its code and crates out of its build, and the call answers why it cannot.
- A large paste no longer stalls: the program taking pasted input could wake the session at the moment it handled the terminal's output, and that wake was lost, leaving the rest of the paste unsent until something else woke the window.
- Closing a running program on Windows returns once the program has ended; it could return while Windows was still ending it.
- Requires Gossamer 0.78.0, which builds a library's Rust binding with the features its package features choose, and builds on windowing-gos 0.1.12, whose SDL no longer loses a wake from another thread.

## 0.2.7 - Less CPU for terminal output

- A terminal keeps its text as pixels between paints: output that scrolls turns a ring of rows instead of drawing them again, and only the rows that came in are drawn. A translucent terminal, or one showing images, draws as before.
- Raster work for a frame runs on workers that stay parked between frames, instead of threads started for every frame.
- A glyph is drawn from the glyph cache's own coverage, without copying it for each frame; recorded paint is hashed with foldhash and compared by its revision first.
- A frame sorts its paint into tiles once, and repaints only the paint that changed when the rest of the frame keeps its order.
- An opaque surface on top of a tile is copied straight into the window, and pixels swap their red and blue bytes as whole words.
- Builds on wezterm-lite 0.1.7, pulldown-cmark 0.13, roxmltree 0.21, miniz_oxide 0.9 and libloading 0.9.

## 0.2.6 - Wayland windows that open reliably

- Builds on windowing-gos 0.1.11, whose windows under libdecor no longer hang while they wait for their first configure.
- A run box grows for its suggestions on a driver that cannot change a window's resizability, such as SDL's offscreen driver, instead of failing.

## 0.2.5 - FreeBSD desktops, leaner memory

- Builds on windowing-gos 0.1.10, whose Wayland windows present through shared memory instead of loading the GPU driver.

- gui-engine builds and runs on FreeBSD, taking the paths it takes on Linux: AT-SPI accessibility over D-Bus, GStreamer media, desktop-entry application lists, XDG settings and cache directories, and system fonts under `/usr/local/share/fonts`. It did not compile there.
- A terminal on FreeBSD knows the program running in it and its working directory, read through `sysctl` where Linux reads `/proc`.
- A terminal repaint that copies rows unchanged since the frame before keeps their text laid out, so the next scroll or change lays out only new text; such a repaint emptied the terminal's layout cache.
- An installed font file that no program of the user's can change is mapped instead of read into memory, so a fallback font such as a color emoji or CJK collection adds file pages the system shares and reclaims, not heap: a terminal showing Claude Code's symbols uses about 30 MB less. The 32 MB limit now applies only to fonts read into memory, so larger collections such as Apple Color Emoji load.
- A hidden window lets its surface, raster tiles and recorded scene go, as a minimized one does, and paints whole when shown again; a hidden quick terminal held its frame.
- Raster tiles and cached subtrees a window has not reused for five to ten seconds are let go, so a window that went quiet keeps none.
- The installed-font catalog keeps one copy of each distinct coverage list, which a family's styles share: about 1.3 MB less with a typical set of fonts.
- The background worker that loads fonts and images hands its freed memory back before it waits, and a bounded file read allocates once at the file's size.
- A window shown in answer to a later launch of the program takes focus as that launch's own, as a window opened for one does.

## 0.2.4 - Terminal cursor focus and blinking

- Builds on windowing-gos 0.1.9, whose macOS windows keep only the buffer they show in memory.
- A window that is hidden or covered keeps its keyboard focus when it comes back: on macOS a hidden and shown window lost it in the engine's view until it was clicked, so a focused terminal drew no cursor.
- A terminal whose window lacks keyboard focus draws its cursor hollow; it drew none.
- A terminal's cursor blinks when its options ask for that, as soon as they do; it stayed solid.

## 0.2.3 - Faster terminal output

- Terminal output that keeps arriving while it takes longer to parse than to read, such as colored or non-Latin text, is parsed on a thread of its own while the next output is read, so it streams faster; plain text and a program's reply to typing are still parsed as they are read.
- Text in non-Latin scripts, and text that mixes scripts, parses faster, and a combining mark at the start of output joins the character before it only when the two form one grapheme: builds on wezterm-lite 0.1.6.

## 0.2.2 - Faster terminal repaints

- A terminal repaint copies each row that looks as it did in the frame before instead of drawing it again, so a keystroke, or a program redrawing a few lines of a full screen, costs about a tenth of a whole repaint.
- Terminal output paints once per refresh of the display a window is on, 8 ms apart at 120 Hz, instead of at most 60 times a second; a display that reports no refresh rate keeps 60.
- Screens of colored text paint faster: the legibility check reads the sRGB curve from a table.
- `Retained::recording` takes `&mut self`, and a recording can copy commands the recording before it made: `Canvas::recorded_mark`, `recorded_span` and `replay_span`.

## 0.2.1 - Typing after full screen TUI apps

- The first character typed after a full screen TUI app that used kitty's keyboard protocol exits on Ctrl+C or Ctrl+D reaches the shell; it used to be dropped.

## 0.2.0 - Event and command names

- `UiMsg` events are named for what happened: `Clicked`, `Toggled`, `Checked`, `Chosen`, `Submitted`, `Selected`, `SelectedMany`, `Expanded`, `Activated`, `Reordered`, `SortRequested`, `OpenRequested`, `OpenUriRequested`, `TextChanged`, `CaretMoved`, `ValueChanged`, `RangeChanged`, `ColorChanged`, `DateChanged`, `TabSelected`, `SplitMoved`, `CellEdited`, `ColumnResized`, `TabMoved`, `TabDropped`, `TabDetached`, `TabMovedToWindow`, `TabDocked`, `WorkFinished`, `PrintProgress` and `WindowFocusChanged` replace `Click`, `Toggle`, `Check`, `Choose`, `Submit`, `Select`, `SelectMany`, `Expand`, `Activate`, `Reorder`, `Sort`, `Open`, `OpenUri`, `Text`, `Caret`, `Value`, `Range`, `Color`, `Date`, `Tab`, `Split`, `CellEdit`, `ColumnResize`, `TabMove`, `TabDrop`, `TabDetach`, `TabToWindow`, `Dock`, `Worked`, `Print` and `WindowFocus`.
- `Effect` commands say what they do: `StartTimer`, `StartWork`, `ShowToast`, `SetCommands`, `AnswerCompletion`, `AnswerDialogCheck` and `FocusInWindow` replace `Timer`, `Work`, `Toast`, `Commands`, `Complete`, `DialogChecked` and `FocusIn`.
- State reads as nouns: `ChoiceState.highlighted` and `highlighted_index()`, `EditState.undo_stack` and `redo_stack`, `CompletionItem.insert_text`, `TextInput.validator` and the input dialog's `validator`, `Scroll.fits_content`, `Collection.drag_offer`, `Modifiers.drag_source`, `ScrollState.drag_offset`, and `CollectionState.dragged_column`, `editing_row`, `editing_column`, `dragged_row`, `dragged_row_index` and `dragged_row_y`.
- Methods say what they do: `StateStore::edit_state`, `choice_state` and `drag_state`, `ChoiceState::type_ahead`, `FindBar::set_matches`, `ModelLog::record_removal` and `record_move`, `App::initial_focus`, `CommandTable::is_chord_pending`, and `Terminal::set_highlights`.
- A check control draws as a box or a switch by `kind: CheckKind` instead of `switch: bool`.

## 0.1.9 - Close requests over a dialog

- A window's close button, or any request from the desktop to close a window, leaves the modal dialog it shows open and focuses the window, as a dialog in a window of its own already did. A second close request no longer cancels a question such as a confirmation to close.
- Builds on wezterm-lite 0.1.5: a terminal narrowed while a full-screen program runs over a full scrollback returns its shell prompt to its own line, at column zero, when the program exits.
- New text in a field with completions highlights its best match, instead of keeping the row chosen for the earlier text.

## 0.1.8 - Docking, tab drops and forwarded command lines

- Builds on windowing-gos 0.1.8: on X11 every press of a global shortcut arrives, and a window it brings forward takes focus.
- `Effect::Dock(window, edge, length, depth)` docks a window along the top, bottom, left or right of its display's usable area, spanning `length` of that edge and reaching `depth` across; `DockResized` reports a docked window's new length and depth. A docked window's edge facing the rest of the display resizes it when dragged.
- `Effect::SetOnAllDesktops` shows a window on every virtual desktop where the desktop lets an application ask (X11, macOS).
- A tab dropped onto another window of the session away from any strip there arrives as `UiMsg::TabToWindow(strip, key, window)`, so a window that shows one page without a strip still takes tabs.
- `App::single_instance_command_line(arguments)` hands a later launch's command line and working directory to the running instance, which receives them as `UiMsg::CommandLine(directory, arguments)`; a window it opens in answer takes focus as the launch's own. `App::instance(name)` claims the instance under a name of its own, so one application can keep more than one kind.

## 0.1.7 - windowing-gos 0.1.5

- Builds on windowing-gos 0.1.5.

## 0.1.6 - Global shortcuts, fetching and window visibility

- Requires Gossamer 0.76.0 or later.
- Builds on windowing-gos 0.1.4 and wezterm-lite 0.1.4.
- A terminal's cursor at the start of its line keeps its place when the terminal changes width, so a shell's prompt returns where it was after a full-screen program exits.
- Delete reaches a program that turned on the kitty keyboard protocol as Delete, not as Backspace.
- `Effect::RegisterHotkey` delivers a shortcut as `UiMsg::Hotkey(id)` while any application has focus, and answers a refusal as `UiMsg::Task(id, Failed(why))`; `Effect::UnregisterHotkey` gives it back.
- `Effect::SetWindowVisible` hides a window without closing it and shows it again focused, `Effect::SetAlwaysOnTop` keeps it above other windows, and `Effect::DockTop` sizes it to fractions of its display's usable area along the top edge.
- A window docked with `DockTop` that the user resizes reports its new share of the display as `UiMsg::DockResized(window, width, height)`, and a docked window no longer saves its size and place over the one remembered for its key.
- A launch forwarded to a single-instance application shows its main window when it was hidden.
- A terminal's scrollbar set to "always" shows whether or not there is history, and `ViewOptions::scrollbar_side` puts it on the left or the right.
- A terminal reports `Event::Focused` when its view takes keyboard focus.
- `Operation::Fetch` GETs a URL over HTTP or HTTPS on the session's worker, with Rustls and the Mozilla root certificates, and answers `Outcome::Fetched` with the status and body.
- Every dialog button has a keyboard accelerator, its first free letter, drawn underlined: the letter alone presses it, or Alt and the letter while a field has focus. Left and Right move between a dialog's buttons, and Enter presses the focused one.
- A tab dropped beside its window, as onto a window next to it, leaves the strip (`TabMove` or `TabDetach`) instead of reordering.
- A context menu opened by a right press stays open when that press is released where it was made, even where the menu opens under the pointer; releasing after moving onto an item still chooses it.
- `ThemeOverride` takes `surface` and `field` colors for its subtree, which a joined tab strip and menu bar draw with.
- `TextInput::family` sets a field's text in an installed font family, and `TextInput::font_points` sets its size in points; a line field's height follows that size.

## 0.1.5 - Faster terminals, bounded history, keyboard modes and held spin box buttons

- Requires Gossamer 0.75.17 or later and builds on windowing-gos 0.1.3 and wezterm-lite 0.1.2.
- A terminal shows a typed character as soon as the program echoes it, instead of up to a frame later.
- A typed key reaches the program from the session's thread when no input waits before it, and a keystroke repaints only when it changes the view, so an echoed character shows sooner.
- A terminal parses a program's output on its reader thread while the session paints, and hands output with no OSC, DCS or APC string to the parser without copying it: plain text shows about twice as fast as in 0.1.4, colored text about 1.8 times and mixed Unicode about 2.4 times.
- While a window waits for its next frame, more terminal output does not wake the session again, so a flood of output wakes it about 230 times a second instead of 2,000, and its frames arrive more evenly.
- A terminal's history is bounded by memory as well as by rows, so a long history no longer refuses the terminal. Once the windows show all of a terminal's output, its history well above the screen is compressed on a thread of its own, so a flood's rows are not compressed only to be dropped.
- A paste of up to 16 MiB goes to the program as fast as it reads it, as one paste: input typed meanwhile follows it, and Escape or Ctrl+C stops it. A paste from the view that fails is reported as `Refused`.
- A program that asks for kitty's keyboard protocol gets keys encoded under it, key releases included when it asks; others keep classic xterm keys.
- Terminal copy mode (`terminal::copy_mode`) moves a cursor of its own over the screen and the history to select and copy; link hints (`terminal::hints`) label the links on the screen for a key to open or copy; `terminal::leave_mode` ends either.
- `terminal::save_text` writes the history or the selection to a file, each wrapped row joined into its line.
- `Session::set_remember_size(false)` opens windows at the size the application asks for instead of the size they last closed at; they still open where they were.
- Holding a spin box's - or + button keeps stepping, as in GTK: after half a second, then 20 steps a second until the button is released or the value reaches its bound.

## 0.1.4 - F11, accent overrides, activation tokens and SVG icons

- In a terminal, F11 reaches the program unless a window command binds it, so programs receive it on macOS.
- A subtree theme override can set the accent color, which also colors selected rows.
- Activating a window can pass the Wayland activation token that came with the user's request.
- An application icon can be drawn from an SVG document's text.

## 0.1.3 - Terminal options and settings windows

- Text and controls scale with the desktop's interface font.
- Terminal views take options for the font weight, ligatures, the cursor, bold as bright, readability, padding, the scrollbar, scrolling on output and typing, word characters, Option as Meta, copy on select, confirming risky pastes, a flashing bell and background opacity.
- In a terminal, a double click selects a word, dropped files paste as quoted paths, and a window's bound Ctrl and Alt chords reach it unless they hold a letter.
- Terminal snapshots name the foreground job.
- Preferences with several pages show them as tabs, every field can be reset alone, action fields report button clicks, color fields show a swatch, and a dialog sent again updates in place.
- A dialog opened over a dialog window gets a window of its own, cascaded from it.
- Windows can be see-through, switching while open, and be resized by the application.
- Text styles can turn ligatures off.
- A family draws regular and bold text with its faces nearest those weights, and a face whose style names it italic is italic.

## 0.1.2 - Dialog windows

- Preferences and wizards open in a window of their own, centered over the window that asked, which can be moved and resized; the window frame carries their title and close button.
- A popup list too long for its window shows the rows that fit and scrolls through the rest.
- Help beneath a preference wraps.

## 0.1.1 - Startup code release

- Once the first frame reaches a window, the pages of code a link order lays out between `gui_engine_startup_code_begin` and `gui_engine_startup_code_end` are released on Linux; without such an order nothing is released.
- `gui_engine_startup_complete` marks where startup ends, for profiles that split startup from the rest of a session.
- Terminals use wezterm-lite 0.1.1, which stores scrollback lines at their exact size.
- Accessibility tools read the engine's own version as the toolkit version.

## 0.1.0

- Initial version.
