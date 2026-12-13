# SpotLight Copy
**Free file copy program for Windows, by SpotLight Software**

> ⚠️ **Beta version (v0.7.0)** – the main features are in place, but there may still be bugs, and features may still change. Your feedback helps a lot!

![SpotLight Copy](SpotLight-Copy.png)

SpotLight Copy copies and moves your files through a queue. It can take over normal copying in Windows Explorer (Ctrl+C / Ctrl+V, Ctrl+X / Ctrl+V and drag and drop), so big copy jobs no longer block each other. Your original files are always opened read-only and are never changed.

---

## What's new in v0.7.0
- **Everything stays exactly as the original** – copies keep all original dates (created, modified, accessed), attributes and extra file data, for files and folders
- **Details tab** – see every single file of a task while it is copied, and what happened to each file afterwards
- **Fix** – a skipped task now shows the status Stopped, not Done

See the [release notes](../../releases/latest) for details.

---

## Features

### Safe copying
- **Your originals are never changed** – they are only read, never written (not even the "last accessed" date)
- **Copies stay exactly the same** – all original dates (created, modified, accessed) and attributes are kept, for files and folders, including extra file data such as the "downloaded from the internet" mark
- **Copy to a temporary file first** – the copy gets its real name only when it is complete
- **Check after copying** – the copy is compared with the original (can be switched off)
- **Cut (move)** – the original is deleted only after the copy has been checked, even when the check after copying is switched off
- **Free-space check** – if the target drive is full, the task waits and continues when space is freed (or right-click → Resume)

### Queue
- **Copy queue** – copy jobs run one after another instead of all at once
- **Small files are copied right away**, without waiting in the queue (limit in Settings)
- **Two lists** – active tasks at the top; at the bottom the tabs **Finished** and **Details** (finished tasks are cleared automatically); drag the line between them to resize
- **Details tab** – click a task at the top to see its files while they are copied; double-click a finished task to see what happened to each file (copied and checked, moved, skipped, overwritten, renamed, error …). Sort by clicking a column; right-click a file for Open folder and Copy path
- **Drag tasks up and down** to change the order
- **Priority queue** – right-click a task: Start next, To the top, To the bottom, Hold / Release, Remove from queue
- **Pause and start this one** – pauses the current task, starts the chosen one, and then continues the paused task
- **Sort by clicking a column** (name, size, status …) – only changes the view, not the copy order
- **Errors don't stop the queue** – they are shown in the status column, with a separate error window

### Explorer integration
- **Default copier** – normal Ctrl+C / Ctrl+V, Ctrl+X / Ctrl+V and drag and drop in Explorer go through SpotLight Copy
- **Right-click menu** – "Paste (SpotLight Copy)", and "Copy here" / "Move here" when you drag with the right mouse button
- **Windows copy stays available** – choose SpotLight Copy or Windows copy in Settings
- **Portable-safe** – if Windows can't find SpotLight Copy (for example when the USB stick is removed), normal Windows copy is used
- **Remove from system** – one button in Settings removes the Explorer integration completely

### Target folders
- **Up to 5 small folder squares** in the main window
- Drag files onto a square, or select it and press Ctrl+V – SpotLight Copy asks: Copy or Cut

### Window and system tray
- **Can work in the background** – only the tray icon is visible while copying, the window opens only when you click the tray icon (option in Settings)
- **Animated tray icon** while copying, green when done, red when there is an error
- **Notifications** for "done" and "error", each with an optional popup above the tray
- **After completion** – close the window, shut down or put the PC to sleep (always goes back to the default afterwards)
- **Always on top** (pin button)
- **Start with Windows** (hidden in the background)
- **First-run setup wizard**
- **Presets**, **Export / Import** of settings
- **Dark and light theme** (or follow Windows)
- **Languages:** English, German, Croatian
- Built-in update (About → Check for update)

---

## Download

👉 **[Download the latest version](../../releases/latest)**

1. Open the **Releases** page and download `SpotLightCopy.zip`.
2. Unzip the file.

The zip contains:
- `SpotLightCopy.exe` – the program
- `Open SLS Programs Folder` – shortcut to the recommended folder
- `README.txt` – this information
- `EULA.txt` – license terms

**Download SpotLight Copy only from the official GitHub page:**
https://github.com/spotlight-software/SpotLight-Copy/releases
Copies from other websites may be changed or unsafe.

---

## Installation (Windows)

SpotLight Copy is **portable** – no installation needed. Copy `SpotLightCopy.exe` to any folder and start it. On the first start, a short setup wizard helps you choose your settings.

SpotLight Software recommends:
```
Documents\SpotLight Software\Programs
```

The zip includes the shortcut **Open SLS Programs Folder**. It opens `Documents\SpotLight Software\Programs` (and creates the folder if it does not exist yet). It always finds your Documents folder, even if you moved it to another drive.

⚠️ **The shortcut only opens the folder. It does not copy the program.** Copy `SpotLightCopy.exe` into the opened folder yourself.

**Antivirus check on first start:** when you start a new version for the first time, your antivirus or Windows SmartScreen may check the program before it opens. This can take a few seconds up to a minute, and nothing seems to happen meanwhile. Please wait and start the program only once, otherwise several copies may open after the check. SpotLight Copy was tested with **Avast Free Antivirus**.

If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.

### Explorer integration
The Explorer integration is switched on in **Settings → Explorer**. SpotLight Copy then places a small helper DLL in `Documents\SpotLight Software\Data\SpotLight Copy\`, which Explorer loads.

- After Windows starts, Explorer loads the helper on the first right-click or Ctrl+C in Explorer. If you first drag files with the left mouse button, that one copy is done by Windows, and from then on everything goes through SpotLight Copy.
- To remove the integration, click **Remove from system** in Settings **before** you delete the program.

---

## Requirements

- Windows 10 / 11 (64-bit)

---

## Files and folders

SpotLight Copy saves everything in your Documents folder:
```
Documents\SpotLight Software\
```
- `Settings\spotlightcopy.sett` – settings for SpotLight Copy
- `Settings\yourglobal.sett` – shared settings for all SpotLight Software programs and plugins
- `Data\SpotLight Copy\` – presets, exported settings and the Explorer helper DLL

Nothing is saved in AppData. New versions read your settings from there, so you keep them after updating.

---

## Updating

Open **About** and click **Check for update**. If a new version is available, click it: the built-in SLS Updater downloads the new version from GitHub, checks it, replaces `SpotLightCopy.exe` in the same folder and starts the program again. While SpotLight Copy is copying, the update waits until the copying is finished.

---

## Privacy

SpotLight Copy **does not collect or send any personal data** to SpotLight Software.

- No tracking, no analytics, no ads.
- No registration, account or email address needed.
- No strings attached. You don't have to follow any social media accounts or sign up for anything to download and use the program. Free means free!
- The Explorer helper DLL works only inside Explorer, on your computer.
- The program connects to the internet only:
  - to **GitHub**, when you click **Check for update** (in the About window). No data about you or your computer is sent.
  - when you click **Update**: the built-in SLS Updater downloads the new version from GitHub, checks it, and replaces the old version in the same folder.
  - when you click a link in the About window (GitHub, Issues, Donate): it opens in your web browser.

When you use GitHub or PayPal, their own privacy policies apply.

---

## Bugs and ideas

Found a bug or have an idea? Open an **[Issue](../../issues)**.
Please include your Windows version, the SpotLight Copy version, and the steps that cause the problem.

---

## Support the project

SpotLight Copy is free. It is developed by one person in their free time. If the program helps you, every donation, big or small, means a lot. It helps me spend more time on new features, bug fixes and new programs.

☕ **[Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=PWL2E4NL8B722)**

Thank you to everyone who supports the project! ❤️

---

## License

SpotLight Copy is **freeware**: free to use and free to share (original, unmodified, with the EULA). You may **not** sell, modify or repack it. See [EULA.md](EULA.md) for the full terms.

© 2026 SpotLight Software. All rights reserved.
