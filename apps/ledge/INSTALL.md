# Install Ledge

You need Windows 10 or 11 (64-bit). You don't need admin rights or .NET.

## Install

1. Download an installer from the [Ledge page](README.md#download).
   - **Installer with all extensions**: everything included.
   - **Installer (normal)**: the 8 basic tools. You can add others later.
2. Double-click it. If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. This appears because the app isn't code-signed.
3. The bar appears at the bottom of your screen.

**Without installing:** download the portable zip, extract it and run `Ledge\Ledge.exe`. Keep the `extensions` folder beside it.

## Add an extension

1. Open the release page from the [Ledge page](README.md#download) and download a `.ledgeext` file. Use files from the same Ledge version.
2. In Ledge, open **Settings › Extensions › Install from file** and choose it.

## Connect Chrome or Edge

Needed for the Downloads tool and password suggestions.

1. Download **Ledge Companion** for your browser and extract it to a folder you will keep.
2. Open `chrome://extensions` or `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder.
4. In Ledge, open Downloads, then **Browser setup › Connect Ledge to Chrome and Edge**.

## Shortcuts

- **Ctrl+Alt+Space** shows or hides the bar.
- **Ctrl+Alt+V** opens clipboard history.

## Update

Install the new version over the old one. Your settings, notes, passwords and extensions are kept.

## Check your download (optional)

Compare the file with the `SHA256SUMS.txt` file on the release page. In PowerShell:

```powershell
Get-FileHash .\<file name> -Algorithm SHA256
```
