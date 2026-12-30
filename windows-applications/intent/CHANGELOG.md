# What changed in Intent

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
