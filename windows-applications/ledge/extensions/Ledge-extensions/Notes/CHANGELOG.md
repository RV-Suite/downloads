# Secure Notes changelog

## 1.4.0 (2027-01-01)
- New name: Notes. Search also finds it by its old name and everyday words. Fuller description on its About tab.
- Its page now also says that it calls Windows directly.

## 1.3.2 (2027-01-01)
- Clearer description; the password button says Unlock instead of OK.

## 1.3.1

- Says where its updates come from (Ledge's public download page), so Ledge 3.3.0 can check for newer versions and update it (Settings › Updates).
- Works with Ledge 3.2.0 and newer (unchanged otherwise).

## 1.3.0

- **Circle menu** (needs Ledge 3.2.0): Hold the icon: a new note, or lock everything. Titles never appear in the circle. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- New: a small card (widget) for the desktop or floating on top of other windows.
- Needs Ledge 3.2.0.

## 1.2.0
- Forgot your Notes password? **Forgot password?** in the password box, on the locked Notes screen and in Settings opens **Get back in**: Windows Hello (within the main password time), the recovery key, or security questions (with a waiting period). Then choose a new password; nothing is lost.
- A recovery key is shown once when you set the Notes password (Copy, Save to file). Settings can make a new one. Existing Notes passwords get a one-time reminder to make one.
- Optional security questions for the Notes password (2 from a list, 1 of your own; all 3, any 2 or any 1; 3 to 48 hours waiting).
- When Windows doesn't confirm it's you (wrong tries, cancelled, not possible), the Notes password box opens at once, with **Try Windows Hello again**.
- Last resort **Start over** (Windows check + typing DELETE): normal notes stay, locked notes are deleted, the Notes password is removed.
- Changing the Notes password keeps the recovery key and questions working.
- Every step of the Windows check is written to Ledge's log (results and error codes only).

## 1.1.0 (Ledge 3.0.0_preview9)
- Notes no longer ask for a password. They're saved in notes.dat, encrypted with a key that Windows keeps for your Windows account.
- Lock modes in Settings › Extensions › Secure Notes: **Only notes I lock** (default), **Lock the whole Notes tool**, **Never lock**.
- "Lock this note" on any note, with "Hide the title too". A locked note's text and pictures are encrypted again and open with a device check (Windows Hello face, fingerprint or PIN, or the Windows password), or the main password when it's due.
- Locked notes open with the Password Wallet (its Unlocking settings apply) or with a Notes password of its own (same schedule settings: main password every 1 to 30 days, device check every time to once a day).
- Opened locked notes relock after a time you choose (default 5 minutes), when the panel closes or when Windows locks.
- 1.0's notes are moved over on first open: keep them all locked (default) or make them normal notes; 1.0's hidden notes become locked notes with the title hidden.
- Backups restored on another PC open once with the Password Wallet or the Notes password.

## 1.0.1 (Ledge 2.9.0)
- Rebuilt with the Password Wallet 1.1.0 code it shares.

## 1.0.0
- Released with Ledge 2.7.0.
