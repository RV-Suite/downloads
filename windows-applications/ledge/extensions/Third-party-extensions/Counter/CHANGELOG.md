# Counter changelog

## 1.2.1

- Says where its updates come from (Ledge's public download page), so Ledge 3.3.0 can check for newer versions and update it (Settings › Updates).
- Works with Ledge 3.2.0 and newer (unchanged otherwise).

## 1.2.0

- **Circle menu** (needs Ledge 3.2.0): Hold the icon: add 1, take 1 away, pause, start, end, change counter. The mouse wheel counts too. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- New: a small card (widget) for the desktop or floating on top of other windows.
- Needs Ledge 3.2.0.

## 1.1.1 (2026-12-27)
- Dark mode: the + button on the bar is readable on the lighter accent, and so are the buttons of the
  "time's up" alert (in light mode too).

## 1.1.0 (2026-12-22)
- **− and + on the bar**: count without opening the panel. Shown while a session runs (or Always / Off: Settings ›
  "− and + buttons"). On a side bar, + is on top.
- **Each click adds** 1 to 10 (buttons and shortcuts).
- **Time's up alert**: Full screen (default), Popup window or Small message only; on the screen with the bar, all
  screens or the main screen. Reminder sounds or your own music file, volume, repeat until answered. Animations None,
  Pulse, Bounce, Shake, Confetti, Fade or **your own Lottie (.json) file**, with a separate one for "goal reached".
  Choose its buttons (Keep, Add more time 5–60 min, New session, Copy summary, Discard); can close by itself after
  1/5/15 min. Preview and Test sound in Settings.
- Optional warning 1 minute before the end; "Goal reached" popup during a session (on by default).
- A **+ button** next to the counter list adds a new counter (no more "+ New counter…" inside the list).
- Settings keep their scroll place after picking a file. No Ledge app update needed (uses the bar's existing tool
  buttons).

## 1.0.0 (2026-12-14)
- First release, as a separate extension (not in Ledge's installers).
- Several counters, timed sessions (15/30/60 min, no limit, or with the Focus timer), goals.
- Pace: "N in the last 1/5/15 min or hour", average, pace chart, best window; low-pace warning (optional).
- Global shortcuts for +1 and −1; Undo last tap; pause/resume.
- Finished-session card: Keep, +10 min, Discard, Copy summary, Send to any tool that takes text.
- History with CSV export; kept 90 days by default.
- Action `counter.add` for other tools and the browser companion.
