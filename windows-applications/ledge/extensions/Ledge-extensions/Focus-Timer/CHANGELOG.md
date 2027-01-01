# Focus timer changelog

## 1.3.0 (2027-01-01)
- New name: Focus Timer. Search also finds it by its old name and everyday words. Fuller description on its About tab.

## 1.2.2 (2027-01-01)
- Clearer message when a reason is needed to end a round early.
- Corners follow Ledge's corner style. Needs Ledge 3.9.0.

## 1.2.1

- Says where its updates come from (Ledge's public download page), so Ledge 3.3.0 can check for newer versions and update it (Settings › Updates).
- Works with Ledge 3.2.0 and newer (unchanged otherwise).

## 1.2.0

- **Circle menu** (needs Ledge 3.2.0): Hold the icon: start, pause, skip the round or stop. A strict or locked round is still only ended in the panel. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- Websites can work both ways: "Only these" as before, or the new "All except these" with a ready list of usual distractions. Needs the Ledge companion 1.5.0 or newer.
- New: a small card (widget) for the desktop or floating on top of other windows.
- Strict focus (1.1.0) is part of the installer's Focus timer now; it was only a separate file before.
- Needs Ledge 3.2.0.

## 1.1.0 (2026-12-14)
- **Strict focus** (new "Strict focus" tab, and a switch on the Timer tab): during a focus round only the apps and websites of
  the chosen profile are allowed. Profiles: "Deep work" and "Study" to start with; add, rename and delete your own.
- Three levels: **Gentle** (a reminder toast), **Strict** (default: a focus screen covers the app and sends it to the taskbar;
  ending early asks for a reason), **Locked** (no short breaks; ending early needs your device password, Windows Hello).
- Focus screen: "Back to <your last allowed app>", "Allow for 2 min" (up to 3 times a round, Strict only), "End focus…"; Esc goes back.
  Shows the time left and, when the Counter extension is counting, your count and pace.
- Tabs in Chrome and Edge are blocked through the Ledge companion 1.3.0 (needs the Downloads extension's browser connection).
- Ledge, the taskbar, Start, search, the lock screen, Task Manager and Windows sign-in prompts are never covered; Teams and
  Phone Link are always allowed (editable).
- During a Strict or Locked round, Pause/Skip/Reset are replaced by "End focus…".
- Round summary after each strict round: blocked apps and sites, time in allowed apps, reason if ended early.
- New actions for other tools and the browser companion: `focus.state`, `focus.allow-tab`.
- Settings live in the tool itself (Strict focus tab › More settings); nothing changed in Ledge's own settings.

## 1.0.0
- First release as a separate extension (moved out of Ledge.exe in Ledge 2.9.0; same features as Ledge 2.8.1).
