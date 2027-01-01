# Password Wallet changelog

## 1.4.0 (2027-01-01)
- New name: Passwords. Search also finds it by its old name and everyday words. Fuller description on its About tab.
- Its page now also says that it calls Windows directly.

## 1.3.2 (2027-01-01)
- Clearer description; the confirm button says Confirm instead of OK.

## 1.3.1

- Says where its updates come from (Ledge's public download page), so Ledge 3.3.0 can check for newer versions and update it (Settings › Updates).
- Works with Ledge 3.2.0 and newer (unchanged otherwise).

## 1.3.0

- **Circle menu** (needs Ledge 3.2.0): Hold the icon: lock right away, or open. Names, sites and passwords never appear in the circle. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- **Two-factor codes**: paste the setup key a website shows (or its otpauth:// address) and the wallet shows the 6-digit code, with the seconds left. Works without the internet. Copied codes stay out of the clipboard history.
- **Password health**: finds reused, weak and old passwords, each with a Change button. Worked out on this PC; nothing is sent anywhere.
- Settings: after how many months a password counts as old (0 = never), and hiding codes until you press the eye.
- Going back to 1.2.1 after adding codes: the older version drops them when it saves. Make a backup first.

## 1.2.1
- When Windows doesn't confirm it's you (wrong tries, cancelled, not possible), the wallet asks for the main password straight away, with a way back to Windows Hello.
- Every step of the Windows check is written to Ledge's log (results and error codes only).

## 1.2.0 (Ledge 3.0.0_preview9)
- Unlocking settings: ask for the main password every 1 to 30 days (default 7); in between, a device check opens the wallet: Windows Hello (face, fingerprint, PIN) or, without Hello, Windows' own prompt for your Windows password, like Chrome.
- How long it stays open after a device check: every time, 1, 5, 15 or 30 minutes (default 30), 1 or 4 hours, once each Windows sign-in, or once a day. It must be shorter than the main password time; longer choices are greyed out.
- Optional: ask for the main password again after the PC restarts.
- Between main passwords, Windows keeps a copy of the wallet key that only your Windows account can open (DPAPI). It's dropped when the main password is due, when device checks are turned off, or when the wallet is deleted.
- Deleting the wallet and making a new recovery key still always ask for the main password.
- "Lock after unused minutes" is replaced by the device check time; "Lock when the PC is idle" stays.

## 1.1.0 (Ledge 2.9.0)
- Security questions: 3 questions (2 from a list, 1 of your own); choose whether all 3, any 2 or any 1 must be right.
- Recovery with the questions: a waiting period you set (3 to 48 hours), then answer again; the wallet opens and shows your master password, with an offer to change it.
- Offers logins to the Browser companion (suggestions and saving in Chrome and Edge).
- Needs Ledge.Sdk 1.1.

## 1.0.0
- Released with Ledge 2.7.0.
