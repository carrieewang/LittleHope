<p align="center"><a href="./README.md">简体中文</a>　·　<strong>English</strong></p>

<p align="center"><img src="./Images/icon.png" width="96" alt="Little Hope"></p>
<h1 align="center">Little Hope</h1>
<p align="center">Hover over the ghost in your Mac menu bar to see how many days are left until your next trip, birthday, or concert.</p>
<p align="center"><a href="https://github.com/carrieewang/LittleHope/releases/download/v0.4.1-beta.1/LittleHope-0.4.1-arm64-beta.dmg"><strong>Download DMG · 0.4.1 beta</strong></a>　·　<a href="https://github.com/carrieewang/LittleHope/releases/tag/v0.4.1-beta.1">Release notes</a>　·　<a href="https://github.com/carrieewang/LittleHope/issues/new">Feedback</a></p>

> Apple silicon · macOS 13+ · Free, unlimited countdowns. This beta is not notarized. **[What to do if macOS blocks it](#if-macos-blocks-the-app)**

![The desktop widget marks January 21 with a skier. The menu bar shows 18 days until Hokkaido.](./Images/en/overview.png)

## Check your next countdown

Hover to peek, then move away to dismiss. Click the ghost to pin the panel and click outside to close it. Use the arrows to switch events. The calendar opens the emoji month view. The clock shows the five most recent events, with **View All** for older ones.

![The emoji calendar and recent history in dark mode](./Images/en/menu.png)

## Pick a day on the calendar

Choose **… → Open Little Hope**, select a date, click **＋**, and name your event. Add ⛷️ to January 21 and the ski trip appears on your desktop calendar too.

![January calendar with upcoming dinners, birthdays, concerts, and trips](./Images/en/library.png)

**Add the desktop widget.** On macOS 14 or later, launch the app once, right-click your desktop, select **Edit Widgets**, search for Little Hope, and add **Emoji Calendar**.

## Get a reminder the day before

For a birthday, pick **Yearly** and **1 day before**, then set the time. Allow notifications when prompted. Press <kbd>⌘</kbd> + <kbd>,</kbd> to change the menu bar icon, adjust transparency, or switch between **System Default**, **简体中文**, and **English**.

![A yearly birthday reminder alongside language, icon, and appearance settings](./Images/en/edit.png)

---

### Install and open for the first time

**Apple silicon Macs only.** The app requires macOS 13 or later. The desktop widget requires macOS 14 or later. This beta is ad hoc signed and has not been submitted for Apple notarization. macOS may block the first launch even after a successful download.

1. Download `LittleHope-0.4.1-arm64-beta.dmg`. If someone sent you the DMG directly, confirm it came from them. Quit any previous version before upgrading.
2. Open the DMG, drag Little Hope into Applications, then eject the disk image. When upgrading, replace the app in its original folder.
3. In Finder, open Applications and double-click **Little Hope**. If the window opens normally, you’re done.

### If macOS blocks the app

**Read the alert first.** If macOS reports damage, detected malware, or that the app will harm your computer, stop. Delete that copy and contact the sender. If the alert only says the developer cannot be verified or Apple cannot check the app for malicious software, dismiss it. Proceed only if you trust the source and can confirm the file is unchanged.

1. **Verify the file.** Confirm the SHA-256 below with the sender through a trusted channel. If the original file is in Downloads, run this read-only command in Terminal. The first 64 characters must match exactly. Stop if the checksum differs or you cannot verify the source. A match confirms file integrity only.

   ```sh
   shasum -a 256 ~/Downloads/LittleHope-0.4.1-arm64-beta.dmg
   ```

   **0.4.1 beta SHA-256**
   `cc416c781f8b3fb7069e071cebcabd2b5b8e36c2e42084da781ed303396b5325`

2. **Find the alert.** Within **one hour** of trying to open the app, go to  → **System Settings → Privacy & Security**. Scroll to **Security** and look for **Little Hope**.
3. **Allow this app only.** Click **Open Anyway**. If you see **Open** first, click it, then **Open Anyway**. Authenticate with your Mac login password or Touch ID if prompted. Click **Open** if asked again. You can usually double-click the app normally after this.
4. **No button?** Double-click Little Hope in Applications again and return to Privacy & Security immediately. If the option is still missing or your Mac is managed by a school or employer, contact your administrator or wait for a notarized build. Leave macOS security protections enabled.

[Apple’s guide to opening apps safely](https://support.apple.com/en-us/102445) · [Finding Open Anyway](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

<p align="center"><img src="./Images/install.png" width="520" alt="Drag Little Hope into Applications"></p>

Closing the main window leaves the ghost in the menu bar. To quit, choose **… → Quit Little Hope**.

[Changelog](./CHANGELOG.md) · [Local data and privacy](./PRIVACY.md) · [简体中文](./README.md) · [@carrieewang](https://github.com/carrieewang)
