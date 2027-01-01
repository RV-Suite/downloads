# Install Ledge

You need Windows 10 or 11 (64-bit). You don't need admin rights or .NET.

## Install

1. Download the zip from the [Ledge page](README.md#download).
2. Right-click the zip, choose **Extract All** and open the new folder. The same steps are in `HOW TO INSTALL.txt`.
3. Double-click `Ledge-Setup.exe`. If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. This appears because the app isn't code-signed.
4. The bar appears at the bottom of your screen.

## Add an extension

The installer (Ledge Basic) already has 12 extensions: Clipboard, Paste Queue, App Groups, Calendar, Reminders & Alarms, Screenshot, Text Capture, Media Controls, Calculator, Stay Awake, Focus Timer and Colour & Measure. The others are separate downloads.

1. Open the extension's folder in [extensions](extensions), download its zip and extract it.
2. Double-click the `.ledgeext` file inside. Ledge opens and asks you to confirm.

If double-clicking doesn't work, open **Settings › Extensions › Install from file** in Ledge and choose the same file.

## Update

Open **Settings › Updates** in Ledge and click **Check for updates**. It covers Ledge and every extension. Coming from a version before 3.3.0, download the zip and install it over the old one. Your data is kept.

## Files that some extensions need

Video editor uses FFmpeg, and Enhance in Image tools uses RePixel. Ledge asks before it downloads them. To set them up by hand, open `files` in that extension's folder and follow the README there.

## Connect Chrome or Edge

Needed for the Downloads tool and password suggestions.

1. Copy the **Ledge Companion** folder for your browser from the zip to a place you will keep.
2. Open `chrome://extensions` or `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder.
4. In Ledge, open Downloads, then **Browser setup › Connect Ledge to Chrome and Edge**.

## Shortcuts

- **Ctrl+Alt+Space** shows or hides the bar.
- **Ctrl+Alt+V** opens clipboard history.

## Update

Install the new version over the old one. Your settings, notes, passwords and extensions are kept.
