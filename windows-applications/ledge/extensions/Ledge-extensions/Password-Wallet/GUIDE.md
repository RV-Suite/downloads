# Password Wallet: how to use it

1. Install the extension; Password Wallet appears on the bar.
2. Create a master password (at least 10 characters). Write down the recovery key it shows and keep it somewhere safe.
3. Add logins by hand, or import a CSV exported from Chrome or Edge (Settings › Passwords › Export).
4. Click a login to copy the user name or password; the password is cleared from the clipboard after 30 seconds and never goes into Clipboard history.
5. Optional: Settings › Password Wallet › Security questions. Pick 2 questions from the list and write 1 of your own, choose how many right answers are needed (1, 2 or 3) and the waiting time (3 to 48 hours).
6. Forgot the master password? On the unlock screen choose **Forgot it? Answer your security questions**. Right answers start the waiting time; when it's over, answer again. The wallet opens and shows your old master password once, so you can write it down or change it.
7. With the Ledge Companion browser extension, your logins are suggested under sign-in boxes in Chrome and Edge.

8. Between main passwords the wallet opens with **Unlock with Windows Hello**: Windows asks for your face, fingerprint or PIN (or your Windows password if Hello isn't set up). **Use the main password instead** is always there.

## Unlocking settings (Settings › Extensions › Password Wallet › Unlocking)
| Setting | Default | Choices |
|---|---|---|
| Ask for the main password | Every 7 days | Every day to every 30 days |
| Device check in between | On | On / Off |
| Ask for the device check | After 30 minutes | Every time, 1, 5, 15, 30 min, 1 h, 4 h, once each Windows sign-in, once a day |
| Main password after the PC restarts | Off | On / Off |

The device check must be shorter than the main password time. Defaults follow NIST SP 800-63B (a fresh check at least daily during use and after inactivity) and what common password managers do.

Settings: Ledge › Settings › Password Wallet (unlocking, idle lock, security questions, change master password, import, export).

## Two-factor codes (1.3.0)

1. On the website, turn on two-factor sign-in with an "authenticator app".
2. Choose "Can't scan the code?" (or "Enter key manually") and copy the setup key.
3. In the wallet, edit the login, paste it under **Two-factor codes** and save. Type the code it shows on the website to finish.

Keep the website's backup codes somewhere else, too. Keeping the password and the code in one place is handy but less strict than two separate apps; for your most important accounts you may prefer a phone app.

## Password health (1.3.0)

**Health** under the list shows passwords used in more than one place, weak ones, and ones older than a year.

## Circle menu

- Hold the icon: lock right away, or open. Names, sites and passwords never appear in the circle.
- Hold the mouse button and let go on a choice, or let go first and then click. Esc or the middle closes it.
- Turn it off, or hide and reorder the choices, in Settings › Circle menu.
