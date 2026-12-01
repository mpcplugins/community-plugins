# Expansion Manager (The Disk King)

**Install MPC expansion packs (`.xpn`) right on your MPC. No computer needed.**

An MPC on its own cannot install an `.xpn` file. Only MPC desktop can, by unzipping the pack into an
`Expansions` folder on a drive. Expansion Manager does the same thing on the MPC itself, and gets free
expansions from The Disk King straight onto your MPC.

**Version 1.1.1. Tested on Gen 2 (Akai MPC Live III), MPC OS 3.10.1. Gen 1 not tested yet. Use at your own risk.**

## Download

[![Total downloads](https://mpcplugins.github.io/downloads/expansion-manager.svg)](https://mpcplugins.github.io/p/expansion-manager/)

**Gen 1** (32-bit): MPC Live, Live II, One, One+, X, Key 61, Key 37, Force

[![Download Expansion Manager 1.1.1 for Gen 1](../assets/download-button.png)](https://github.com/mpcplugins/community-plugins/releases/download/expansion-manager-v1.1.1/Expansion-Manager-1.1.1-mpc-armv7.zip)

**Gen 2** (64-bit): MPC Live III, XL

[![Download Expansion Manager 1.1.1 for Gen 2](../assets/download-button.png)](https://github.com/mpcplugins/community-plugins/releases/download/expansion-manager-v1.1.1/Expansion-Manager-1.1.1-mpc-aarch64.zip)

[![Get updates with MPC Plugins Manager](../assets/updates-button.png)](https://mpcplugins.github.io/p/mpc-plugins-manager/)

**Get updates automatically:** a zip you download by hand never updates itself. Install **[MPC Plugins Manager](https://mpcplugins.github.io/p/mpc-plugins-manager/)** once on your MPC: it shows when a new version of Expansion Manager is out and installs it in one tap.

**Easiest:** on your MPC, open **MPC Plugins Manager**, find **Expansion Manager** and tap **Install**.

**By hand, step by step:**
1. Click the **DOWNLOAD** button above for your MPC.
2. Unzip it. On Windows: right-click the file, then **Extract All**. On a Mac: double-click it.
3. Connect your MPC to the computer with its USB cable and switch it to **Computer Mode**, so its **internal drive** shows up on the computer.
4. On the MPC's internal drive, open the folder **VST2 Plugins** (make it if it is not there).
5. Copy the folder **The Disk King - VST - Expansion Manager** from the unzipped files into **VST2 Plugins**.
6. On the MPC: **Preferences → Enhancements (Beta)** → turn on **Enable Enhancements** and **External Plugin Support** (needs MPC OS 3.10.1 or later). Restart the MPC.
7. Add a **Plugin track** and pick **Expansion Manager**.

## What it does

- **XPN FILES** lists every `.xpn` on your drives, each marked installed or not. Your `.xpn` files are kept:
  only DELETE .XPN (tap twice) deletes one.
- **INSTALL asks which drive** and shows each drive's free space. The pack goes into `<drive>/Expansions/<pack id>`,
  the same folder MPC desktop uses. Every drive keeps 10% free, so a full drive cannot be picked.
- **INSTALLED** shows every expansion on every drive: where it is, its size and when it was installed.
- **UNINSTALL** (tap twice) to make the MPC start faster. **RESTORE** brings it back.
- **GET / DOWNLOAD EXPANSIONS** (the green tab): free expansions from The Disk King, with their cover photos.
  Tap DOWNLOAD, pick a drive, then INSTALL. Stopped downloads carry on where they left off.
- **Cover photos** on every card, read out of each pack. New covers show after the MPC restarts.
- **Send packs from your phone or computer** on the same Wi-Fi (4-digit PIN).
- Same look and 10 themes as MPC Plugins Manager.

## Safety

- It only writes inside `<drive>/Expansions` and its own `<drive>/Expansion Manager` folder.
- A pack only gets its real name when every file has arrived and passed its check, so a half-installed pack never shows up.
- Locked (encrypted) packs are never opened. Install those with MPC desktop.
- It only goes on the internet when you open GET / DOWNLOAD EXPANSIONS or tap DOWNLOAD. No accounts, no tracking,
  nothing about you or your MPC is sent.

## Disclaimer

Provided as is, with no warranty of any kind. Use at your own risk; The Disk King is not responsible in any way for any
loss or damage. Back up your drives first.

More MPC sounds and plugins: https://thediskking.com
