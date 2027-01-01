# Changelog — Tasks (ledge.tasks)

## 1.2.3 (2027-01-01)
- Clearer description, a fuller one on its About tab, and search words so it is easier to find.
- Its page now also says that it calls Windows directly.

## 1.2.2 (2027-01-01)
- The project picker button says Choose instead of OK.

## 1.2.1

- Says where its updates come from (Ledge's public download page), so Ledge 3.3.0 can check for newer versions and update it (Settings › Updates).
- Works with Ledge 3.2.0 and newer (unchanged otherwise).

## 1.2.0 — 2026-12-29

- **Circle menu** (needs Ledge 3.2.0): Hold the icon: tick off one of today's tasks. When your list is locked, no task names appear. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- Repeating tasks: every day, on weekdays, every week, month or year, or your own such as "every 2 weeks on Friday". When you finish one, the next is made with the same notes, files and open subtasks. Marked done by mistake? Untick it and the next one goes away again.
- Quick add understands ordinary words: "Call Ravi tomorrow 4pm", "Pay rent every month on the 5th". The line under the box shows what it understood. The symbols work as before. Off switch: settings, Defaults.
- New: Week report (in the list on the left, or the picker in the small panel). What you finished, added and focused on, day by day, what is late and what comes next. Go back week by week, copy it as text or save it as a PDF. Settings, Defaults can tell you when a week's report is ready (off at first). Focus time per day counts from this version on.
- Lists and cards show ↻ on repeating tasks.
- New: a small card (widget) for the desktop or floating on top of other windows.
- Needs Ledge 3.2.0.

## 1.1.2 — 2026-12-27

- Dark mode: coloured labels (Today, statuses, categories, calendar entries, overdue times, typed signatures)
  are lightened on dark backgrounds so they can be read. Light mode is unchanged.

## 1.1.1 — 2026-12-22

- Icons follow Ledge's icon style: Colourful (mint #00B294), 3D and Flat pictures (Fluent Emoji
  "Check mark button", MIT). Before, the icon stayed the same in every style.
- New board: cards side by side, in the bar panel and the big window. Columns by Status, Category,
  Priority, Section or Date; one board for all projects; drag to change the value and the order;
  tilted card while dragging and a "drop here" gap; fold columns, column limits, add card per column,
  Undo / Ctrl+Z, card filter.
- Settings › Board: open Tasks on, default columns, Done column, compact cards, subtasks as cards,
  column limits, unfold all.
- Fix: typing a new category in quick add (for example "#Research") could crash Tasks and Ledge
  then turned Tasks off.
- Ledge app version not changed. Needs Ledge 3.0.0_preview9 or newer (SDK 1.2).

## 1.1.0 — 2026-12-14

- "Add to Tasks" in every Send to menu in Ledge (text, links, pictures, files, Ledge links), and drops on the Tasks bar icon.
  The first line becomes the task (quick-add words like "tomorrow 5pm" work); the rest, links, pictures and files go in its notes.
- Task right-click menu: Send to (Copy Deck, Notes, Reminders…), sending the task as a Ledge link.
- Follows the extension rules 1.0 (EXTENSION_RULES.md). Needs Ledge 3.0.0_preview9 (SDK 1.2). Shipped as its own file.

## 1.0.0 — 2026-12-10
First version. Separate extension (not in the Ledge installers). Ledge app version not changed.
- Projects, sections, tasks, nested subtasks; custom statuses and categories; priority; start/end; alarms
- List / Board / Calendar views with drag and drop; Today, Upcoming, With alarm
- One-line quick add with symbols / # @ ! ~ + >
- Rich description: text, headings, lists, links, pictures, files, drawn or typed signature
- Unique IDs (WEB-12), ledge://tasks links and /paths; "/" link picker; backlinks
- Share as WhatsApp text, picture, PDF or Tasks file
- Backup on/off, encrypted private sync, Wallet lock
- Import (Excel, CSV, Todoist, TickTick, Trello, Google Tasks, .ics, Chrome/Edge bookmarks); export (Excel, CSV, PDF, .ics, Tasks file)
- Google Calendar + Microsoft calendar two-way sync, .ics calendar links
- Send to Reminders; actions tasks.add / tasks.open for other tools
