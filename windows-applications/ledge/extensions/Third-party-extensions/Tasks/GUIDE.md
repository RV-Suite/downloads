# Tasks — simple guide

## Add a task in one line
Type in the **Add a task** box and press Enter. Little symbols fill in details for you:

| Type | Means | Example |
|---|---|---|
| `/` | which project / section, or link to a task | `/Website/Design` |
| `#` | category | `#Work` |
| `@` | date or time | `@today 5pm`, `@fri`, `@tomorrow 10-11am` |
| `!` | priority | `!high`, `!1` |
| `~` | alarm | `~15m` (15 min before), `~start`, `~9:30` |
| `+` | status | `+doing` |
| `>` | make it a subtask of | `>WEB-12` |

Example: `Send invoice /Clients @fri 4pm #Work !high ~30m`

The grey line under the box shows what will be saved before you press Enter.

## Open, edit, finish
- Click a task to open its page: status, category, priority, dates, alarm, subtasks, description, files.
- Click the circle to mark it done. Right-click a task for quick changes.
- **Calendar** opens in a bigger window. Drag tasks between days.

## Board
Cards side by side. It works in the bar panel and in the big window (expand button).
- **Columns by**: Status, Category, Priority, Section or Date. Drag a card to another column and
  that value changes (for example drag to "Bug" to set the category Bug; drag to "Tomorrow" to move
  the date and keep the time). Drag up or down to change the order.
- Dragging a finished card out of **Done** opens it again.
- **All projects**: pick "All projects (board)" in the project list or the sidebar to see every
  project on one board. Each card shows its project.
- Column menu (⋯): fold a column, set a limit (the count turns orange when it is over), rename or
  recolour, edit sections. **+** on a column adds a card straight into it.
- **Undo** button or **Ctrl+Z** puts the last move back.
- Filter box (big window): shows only cards whose title, ID or category match.
- Click a card to open it. Right-click for the quick menu.

## IDs and links
- Every task has an ID like `WEB-12` (project code + number). Click the ID chip to copy:
  the ID, the link `ledge://tasks/WEB-12`, or the path `/Website/Design/Logo`.
- Paste an ID or link into the search box and press Enter to jump to it.
- In a description, type `/` to link another project, section or task. The task you link to shows
  "Linked from" so you can go back.
- Note: a `ledge://` link opens the task only inside Ledge (search box or description). Tapping it in
  WhatsApp or a browser needs a Ledge app update.

## Share
Share › **Text** gives a WhatsApp-friendly message, for example:

    🔲 *Logo design* (WEB-12)
    📁 Website › Design
    🏷 Status: In progress · Work · High priority
    🕘 Fri 12 Dec, 16:00–17:00
    ⏰ Fri 12 Dec, 15:45

    ☑ Sketch ideas
    ☐ Pick colours
    Progress: 1 of 2
    Open in Ledge: ledge://tasks/WEB-12

(WhatsApp shows the `*title*` in bold.) Share › **Picture** or **PDF** makes a clean card. **Tasks file** lets someone with Tasks import it.

## Alarms
When an alarm rings, a small card appears at the bottom right: **Start now** (moves it to
In progress and starts the focus timer), **Snooze**, **Mark done**, **Open**.
Default alarm (15 min before) is in Settings › Defaults.

## Settings (gear icon)
- **Statuses / Categories** — add, rename, recolour, reorder, delete.
- **Include Tasks in Ledge backup** — on: goes with Ledge backup (and Google Drive backup).
  Off: stays only on this PC.
- **Private sync between my PCs** — pick a folder that syncs (Google Drive, OneDrive, USB) and a
  password. Data is encrypted. Use the same folder and password on each PC.
- **Lock with Wallet password** — asks your Wallet password after some minutes.
- **Calendars** — Google or Microsoft: follow the short steps on the card (create a free app key,
  paste it, Sign in), then pick which projects to send. Timed tasks become calendar events and
  changes in the calendar come back. You can also import a `.ics` file, export one, or add a
  calendar link (`https://…` or `webcal://…`) that refreshes by itself.
- **Import** — Excel/CSV/Todoist/TickTick/Trello/Google Tasks/.ics files, or Chrome/Edge
  bookmarks (each bookmark becomes a task with its link; pick a folder).
- **Export** — Excel, CSV, PDF report, .ics, Tasks file.
- **Board** — open Tasks on (last used, List, Board, Calendar), default columns, show the Done
  column, card details (full or compact), subtasks as their own cards, column limits on/off,
  unfold all columns.
- **Defaults** — alarm, hide finished tasks after N days, week start, alarm sound, file size limit.

## Reminders and other tools
On a task page, **Send to Reminders** creates a Ledge reminder for it. Other tools can create tasks
too (action `tasks.add`). Needs Ledge 3.0 preview.

## Files
Files under 20 MB are copied into Tasks (safe if you move the original). Bigger files are linked.

## Repeating tasks (1.2.0)
Type it ("Gym every Mon, Wed and Fri 6pm") or open a task and choose **Repeat**. **Custom…** takes words such as
"every 3 months" or "every 2 weeks on Friday". Finishing the task makes the next one; a task finished late
never comes back in the past. To stop it, open the task and choose Repeat › Never.

## Week report (1.2.0)
Open Tasks and choose **Week report** (in the small panel: from the picker on top). It shows how many tasks you finished and added, your focus time, a bar for each day, what is late and what comes next. The arrows go to earlier weeks. **Copy as text** is ready for a mail or chat, **Save as PDF** makes a file.
Want a short message when a week's report is ready? Turn it on in settings, Defaults.
Focus time per day is counted from version 1.2.0 on.

## Circle menu

- Hold the icon: tick off one of today's tasks. When your list is locked, no task names appear.
- Hold the mouse button and let go on a choice, or let go first and then click. Esc or the middle closes it.
- Turn it off, or hide and reorder the choices, in Settings › Circle menu.
