# Install Intent

You need Windows 10 or 11 (64-bit) and an administrator account, because Intent changes network routes and loads a network driver.

## Install

1. Download the zip from the [Intent page](README.md#download).
2. Right-click the zip, choose **Extract All** and open the new folder. The same steps are in `HOW TO INSTALL.txt`.
3. Double-click `Intent-Setup.exe` and allow the administrator prompt. Windows may warn about an unknown publisher, because the app isn't code-signed.
4. Start Intent from the Start menu or the Desktop.

## Set it up

1. Connect your VPN as usual. Intent detects it. With no VPN, skip this step.
2. On **Overview**, choose what everything else uses.
3. In **Apps**, pick a program and choose VPN, Wi-Fi, Ethernet, Normal or Block.

## Add Chrome

Repeat for each Chrome profile you want to route.

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and choose `C:\Program Files\Intent\chrome-extension`.
3. Click the Intent icon and enter the pairing code from Intent's **Browser** page.

## Update

From 0.8.1 on: **Settings › Updates › Download and install**. From an older version, install the new one over the old one. Your rules and settings are kept. Then reload the extension in `chrome://extensions`.

## Uninstall

Open **Settings › Apps › Installed apps › Intent › Uninstall**.
