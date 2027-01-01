# Focus Timer: how to use it

1. Open Focus Timer and press Start.
2. Work until the break; short and long breaks follow automatically. The time left shows on the bar.

Timer lengths: Ledge › Settings › the tool's name in the Tools list.

## Strict focus (1.1.0)
1. In the Focus Timer panel, turn on **Strict focus** (Timer tab). Pick a profile (Deep work, Study…) and how strict:
   - **Gentle**: a reminder when you switch to something else. Nothing is covered.
   - **Strict** (default): a focus screen covers apps that aren't allowed. You can go back, allow the app for 2 minutes
     (3 times a round), or end focus with a short reason.
   - **Locked**: no 2-minute breaks; ending early needs your device password (Windows Hello PIN, face or fingerprint).
2. Press Start. Every focus round is strict while the switch is on; breaks are free. The bar shows 🔒 before the time.
3. Change what a profile allows on the **Strict focus** tab:
   - **Allowed apps**: type a program (code.exe, excel) and press Enter, or pick one from **Open windows**.
   - **Allowed websites**: github.com allows the site and its subdomains; `*.atlassian.net` works too. When a profile has
     websites, Chrome and Edge are allowed and their tabs are checked by the Ledge companion (1.3.0 or later, connected
     through Ledge's Downloads extension › Browser setup).
   - **More settings**: length and number of the short breaks, ask for a reason, tab blocking on/off, always-allowed apps.
4. After each strict round Ledge shows what it blocked and how much of the round you spent in allowed apps.

Good to know
- Windows doesn't let an app stop other programs from starting (that needs admin rights), so Ledge covers them, sends
  them to the taskbar and brings back the app you were working in.
- Never covered: Ledge, the taskbar and desktop, Start, search, the lock screen, Task Manager, Windows sign-in prompts.
- With the Counter extension counting, the focus screen shows your count and pace.

## Block only some websites (1.2.0)

Strict focus › Websites › **All except these**: every site stays open except the ones in the list. "Add the usual distractions" fills in YouTube, Instagram, Reddit and others; remove what you need.

## Circle menu

- Hold the icon: start, pause, skip the round or stop. A strict or locked round is still only ended in the panel.
- Hold the mouse button and let go on a choice, or let go first and then click. Esc or the middle closes it.
- Turn it off, or hide and reorder the choices, in Settings › Circle menu.
