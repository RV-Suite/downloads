# What changed in Intent

## 0.8.1 — 1 Jan 2027, 9:50 AM IST
New: **Updates** (in Settings), and a quieter new app alert.
- **Intent tells you when a newer version is out.** It checks once a day; you can change that to each start, once a week, or only when you click. It never installs one by itself.
- **Download and install** in one click: Intent checks the file, closes, and opens the installer. Your rules and settings stay.
- **Scan a repository:** paste a public GitHub link to see whether it has a newer, the same or an older Intent.
- What goes online: requests to GitHub for the version list, the notes and the download. Nothing about you or your rules is sent.
- **New app alert, two switches** (both off at first): skip background programs such as updaters, and don't ask again after an app updates.
- **The new app window** is wider, always fully on screen, and shows the whole location.
- **Fix:** closing Intent now gives your VPN its normal routing back, as Pause does. Nothing is disconnected.

## 0.7.2 — 30 Dec 2026, 6:00 PM IST
Everything from 0.5.0 to 0.7.1, plus fixes.
- Works in small windows on every page, including Networks and Add apps.
- Networks: very quick clicks, or typing two times one after the other, no longer bring back an old value.
- The fixes of 0.4.1 are included.

## 0.7.0 — 29 Dec 2026, 2:20 AM IST
New: **Networks** page (left menu, after Websites).
- **Wi-Fi networks.** Every Wi-Fi network you join is listed (newest first, the connected one marked).
  - **Trusted** changes nothing. **Untrusted** connects the VPN and makes Everything else use it.
  - **Edit** a network: what Everything else uses there, Connect the VPN, and Spaces on / off / no change.
  - Its choices apply once, when you join. After that your own changes stick until you join a network again.
  - **New networks:** Trusted by default, so nothing changes after updating. Choose Untrusted to protect cafés and airports automatically.
- **Schedules.** Days, from–to (24-hour; an end before the start runs overnight, e.g. 23:00–06:00), what Everything else uses, Spaces on/off, and Pause / Resume Intent.
  - When a schedule ends, what it changed goes back — unless you changed that thing yourself meanwhile.
  - Lower in the list wins when two overlap (move with the arrows). Survives restarts (`schedule-state.json`): a schedule that ended while the PC was off is put back at the next start.
- **Backup connections.** For the VPN and each adapter: what its traffic uses when it goes down, in order (Windows' choice, the VPN, any adapter, or Block to stop the list).
  - No backup = the kill switch blocks, as before. Backups are kept ready even when no rule uses them.
  - When the route comes back, Intent waits 30 s (10 s–5 min) before moving back, so a flaky line doesn't flip back and forth.
  - A notice says when a route goes down and which backup took over, and when it is back. The row shows "Down — using Wi-Fi now".
- **New app alert.** The first time an app goes online, a small window (bottom right) asks where it should go: Everything else, VPN, each connected adapter, Block, Add to a Space, or Ask me later.
  - Asks once per app (`known-apps.json`); apps with a rule or in a Space are never asked about. Until you answer, the app uses Everything else.
  - Learns quietly for the first 2 minutes after updating, so it doesn't ask about every app at once.
  - Choose **Ask for every new app**, **Only apps from Downloads and Desktop**, or **Off**.
- **Fix:** two setting changes made at the same moment (e.g. two days unticked quickly, or Intent saving a Wi-Fi network while you change something) could undo each other. Settings now save one at a time, each on top of the latest.

## 0.6.0 — 29 Dec 2026, 2:00 AM IST
New: **Add apps** — pick from the apps installed on this PC.
- **Apps page:** the "Add an app" card now has **Add apps** and **Browse…**. Add apps opens a window that lists every app installed on this PC:
  - found in the Start menu (all users and you), Windows' installed apps (Uninstall and App Paths, 64- and 32-bit) and Microsoft Store apps;
  - **Running now** first, then **Other installed apps**, A–Z; uninstallers, setup and updater programs are left out;
  - search by name or location; tick several and add them all with one **Send through** route ("Add 3 apps"); apps that already have a rule show **Added**;
  - **Refresh** scans again and says how many new apps it found ("212 apps · 1 new"); your ticks stay;
  - **Not in the list? Browse for a program…** adds any .exe by its location (shown under "Picked by location").
- **Spaces:** "Add apps…" opens the same window; ticked apps join the Space and use its route.
- **Rules keep working when an app updates into a new folder:** a rule for `…\Discord\app-1.0.9200\Discord.exe` also matches `app-1.0.9201` (and Edge-style `Application\120.0.1\` folders). Only version folders may differ; the program name must be the same.

## 0.5.0 — 27 Dec 2026, 7:45 PM IST
New: **Everything else uses ___**, and every connection in the sidebar.
- The "Everything else" card on Overview is now one dropdown: **Windows' choice**, **the VPN**, or any Wi-Fi/Ethernet adapter on the PC (connected or not). Your rules are the "except" part, listed right under it ("Except (3): Steam → Ethernet · …").
  - Windows' choice = old "Only my choices use the VPN". VPN = old "Everything uses the VPN, except…". Wi-Fi / Ethernet / Ethernet 2 are new.
  - Choosing an adapter makes it Windows' first choice (interface metric), so every app, game, call and page without a rule uses it — TCP and UDP. While a VPN is connected, the VPN then carries only your VPN rules.
  - Undone on Pause, on choosing something else, and when Intent exits; remembered in `preferred-adapter.json` so even a crash is undone on the next start.
  - If the chosen adapter is unplugged, things without a rule use Windows' choice until it is back, and the card shows a warning. With the VPN chosen, the existing "When the VPN is off" setting still decides (reconnect, block or normal).
- **Sidebar: Connections** lists the VPN and every Wi-Fi/Ethernet adapter with a green (connected) or grey (not connected) dot and its address; **Default** marks what Everything else uses. Refreshes every 5 seconds and on every change.
- Browser page: a profile's "Follow Intent default" is now "Follow Everything else".

## 0.4.1 — 29 Dec 2026, 10:30 AM IST
Fixes.
- Apps with a route had no internet when Windows Firewall blocked Intent. Fixed.
- Changing a setting could resume a paused Intent. Fixed.
- Changing the theme now recolours the whole window.
- Forgetting a Chrome profile now also removes its pairing and rules.
- Opening Intent again brings the running window back.
- The window can be much smaller, and every page rearranges to fit.
- Pairing locks for 30 seconds after five wrong codes.
- Better for screen readers and keyboard use.

## 0.4.0 — 20 Dec 2026, 6:00 PM IST
New feature: **Speed**.
- **Speed page** (left menu):
  - **Test all routes** — download, upload, ping and jitter for Normal (Windows default), every connected Wi-Fi/Ethernet adapter, and the VPN, side by side. Each route is measured through its own connection, one after another, so nothing is turned on or off. The fastest is marked; Stop cancels.
  - **Test a website** — loads one page through each route: connect time, first byte, total time, speed.
  - **Live speed** — every second, the speed of each app, Chrome profile ("Chrome · v") and site going through Intent, grouped by apps & profiles, sites, or routes.
  - **History** — every test is saved (`speed-history.json`); Clear removes them.
- **Settings › Speed** (also at the bottom of the Speed page): test server (Cloudflare, or your own), test length, parallel connections, which routes to test, upload on/off, automatic test (every 15 min … once a day; skipped while paused), live speed on/off, Mbps or MB/s, how many tests to keep.
- **Overview**: Speed card with the last result per route, live total and Test now.
- Local API: `/speed/test`, `/speed/site`, `/speed/cancel`, `/speed/history`, `/speed/live` (for Ledger).

## 0.3.2 — 20 Dec 2026, 5:40 PM IST
Fix.
- **Pause left traffic on Wi-Fi instead of giving it back to the VPN.** Two causes:
  - Pausing while a routing check was running re-applied "Only my choices" a second later. Checks now run one at a time, read the settings when they start, and pausing triggers an immediate re-check.
  - After Intent restarted, it no longer knew the VPN client had sent all traffic through the VPN, so Pause didn't put that back. Intent now saves this per VPN connection (`vpn-routes.json`), recognises its own earlier routing changes, and when in doubt Pause gives the VPN all traffic back (what VPN Gate and most VPN apps do).
- The log now says what Pause did with the VPN's routes.

## 0.3.1 — 20 Dec 2026, 5:15 PM IST
Fix.
- **Chrome routing never took effect.** Chrome refused Intent's routing script ("'pacScript.data' supports only ASCII code") because its first line had a long dash (—) in a comment, so every profile browsed directly on Wi-Fi. The script is now always plain ASCII (any other character, including international domain names, is escaped), with a test for it.
- The extension popup no longer says "Can't reach Intent" when Intent was reached but Chrome refused the settings; it now says that Chrome refused them.

## 0.3.0 — 20 Dec 2026, 12:45 AM IST
New features and fixes (from testing on a real PC with VPN Gate, Wi-Fi and Ethernet).

**Browser page: every open site, grouped**
- Each paired profile lists everything open in it: tab groups with the sites inside each, and sites not in any group. Updates live as you open and close tabs.
- **Profile route**: Intent off here · Follow Intent default · Normal · VPN · Wi-Fi · Ethernet · any adapter · Block.
- **Group route** applies to every site in the group (*Follow profile* = none of its own).
- **Site route** overrides its group or profile, in that profile only (*Follow group* / *Follow profile* = none of its own).
- Order: site → group → profile → Intent default. Each site shows where it goes now and why (e.g. "→ VPN · from its group").
- Pairing code: **Copy** button, and the code can be selected.

**Pause instead of Disconnect**
- Overview's main button is now **Pause Intent / Resume Intent** (tray menu too). Pausing stops Intent's routing only: apps and Chrome browse normally, and the VPN client's own routing is put back. The VPN, Wi-Fi and Ethernet are never disconnected. A separate **Connect VPN** appears only while no VPN is connected.

**Works without any VPN**
- Wi-Fi/Ethernet rules for apps and profiles work with no VPN connected; Overview shows Intent's state, the VPN state and the connected networks separately.

**Fixes**
- *Whole profile → Ethernet still browsed while Ethernet was unplugged*: the profile had been saved as "selected sites" (a mode change from the extension dropped the route). Mode changes now keep the profile's route, and the new single "Profile route" picker can't get out of step. Pinned to a disconnected adapter = blocked, verified.
- *Choosing Wi-Fi still went through the VPN*: VPN Gate removes Wi-Fi's default gateway, so Intent thought Wi-Fi had no internet ("No normal adapter found"). Intent now learns the router from the routing table, and gives a pinned adapter its own low-priority route while a VPN holds the default route (made an ordinary route again after the VPN disconnects — never deleted).
- *Wi-Fi lost internet after disconnecting*: Intent could add VPN routes without a gateway (on-link), which breaks SoftEther-type adapters. It never does that now; when the VPN gateway is unknown it leaves the VPN's routes alone, and it doesn't change routes when the VPN already carries everything.
- Proxy ports are never reused by a different route (Wi-Fi, Ethernet and the VPN adapter all used 47820 in turn, so Chrome could briefly use the wrong network).
- Chrome picks up changes within about half a second (long-poll) instead of up to 30 s.
- While a profile is routed, WebRTC may only use the proxy, so pages can't see the real IP through it.

Chrome extension 0.3.0 — reload it in chrome://extensions after updating (it asks for the "privacy" permission for the WebRTC setting).

## 0.2.3 — 20 Dec 2026, 12:10 AM IST
Fix.
- `build.ps1` failed for Windows user names with a space (e.g. "R V"): Windows gives a short "8.3" temp path (`C:\Users\RV15A8~1\…`) that PowerShell's Remove-Item can't handle. The build now works in `build\.tmp` inside the project and uses literal paths for every file step.

## 0.2.2 — 19 Dec 2026, 7:05 PM IST
Fixes (from the first run on a real PC).
- **Works with any VPN, no setup.** New default VPN type **Automatic (any VPN)**: Intent watches your adapters and uses whichever VPN adapter is connected. It recognises adapters from SoftEther (incl. VPN Gate), WireGuard, OpenVPN, Windows built-in VPNs, Proton, Nord, Express, Mullvad, Surfshark, Cisco AnyConnect, FortiClient, GlobalProtect, Zscaler, Cloudflare WARP, PIA and others, and never mistakes Hyper-V/VirtualBox/VMware/Bluetooth adapters for a VPN. Connect/Disconnect from Intent works for SoftEther and Windows VPNs.
- Fixed: Intent said "Choose a VPN connection" while SoftEther was connected, because no connection had been saved. It now follows the active connection (SoftEther's VPN Gate creates "VPN Gate Connection" fresh each time).
- Settings save by themselves; the "Save changes" button is gone. New Connection choice: **Automatic**.
- A VPN adapter named in Settings counts as connected whenever it is up (for VPNs with unusual adapter names).
- **Installer**: `Install Intent.cmd` puts Intent in Program Files, adds Start menu + Desktop shortcuts and an entry in Settings › Apps › Installed apps (Uninstall removes it, the startup task and the WinDivert service). `build.cmd` offers to install at the end.
- Older settings files are upgraded once (SoftEther without a saved connection → Automatic).
- The log lists all adapters when no normal adapter is found, to diagnose it.
- "Any VPN (network adapter)" is renamed "One specific adapter".

## 0.2.1 — 19 Dec 2026, 6:25 PM IST
Fix.
- `build.ps1` accepts .NET SDK 8 **or newer** (9, 10…), and when none is installed offers to install the .NET 8 SDK with winget, then continues in the same window.

## 0.2.0 — 19 Dec 2026, 6:15 PM IST
New features.
- **Spaces**: group apps, Chrome profiles, websites and tab groups under one route (VPN / Wi-Fi / Ethernet / Normal / Block), with one on/off switch. An item is in one Space at a time. Its own rule always beats its Space.
- **Everything else** switch on Overview:
  - *Only my choices use the VPN* (as in 0.1.0): apps without a rule use the normal internet.
  - *Everything uses the VPN, except…*: apps without a rule use the VPN; "Normal" exceptions are pinned to your normal adapter (Ethernet, else Wi-Fi, or the one you choose) so they skip the VPN.
- **When something needs the VPN and it's off** (Settings): connect automatically (default, for SoftEther and Windows VPNs), block and notify, or use the normal internet until it's on. Pressing Disconnect pauses auto-connect until you connect again.
- Windows notifications for auto-connect and "the VPN is off".
- Version and release time shown under the menu, in the window title and the tray tooltip.
- API: `/spaces` endpoints; `/status` shows the mode, the normal adapter and the version.
- Removed settings: "Kill switch" (now part of the VPN-off choice) and "Only my rules use the VPN" (now the Everything-else switch).

## 0.1.0 — 19 Dec 2026, 5:47 PM IST
First version.
- Route apps, Chrome profiles, websites and tab groups through Normal / VPN / a specific adapter (Wi-Fi, Ethernet) / Block.
- VPN types: SoftEther, Windows built-in VPN, any VPN's adapter.
- Split routing, kill switch, DNS through the VPN for browser traffic.
- Local API + pairing, headless daemon, Chrome extension.
- WPF app with design system; screens: Overview, Apps, Browser, Websites, Activity, Settings.
