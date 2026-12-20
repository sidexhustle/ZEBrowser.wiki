**ZE Browser** is a portable Windows browser for people who keep **many accounts of the same websites** — for example several accounts on the same social network and the same forum, plus Instagram and LinkedIn. Every account has its own separate login that survives restarts, and every account is **one click away** in a permanent sidebar. Chrome or Edge stay your normal browsers; ZE Browser is for multi-account work.

> **Current version: 1.8.0** (stable) — [download it here](https://github.com/sidexhustle/ZEBrowser/releases/latest).
> Windows 10 or 11 (64-bit). No installation, no account, no cloud, free.

---

## Contents

1. [Status and releases](#status-and-releases)
2. [Download and start](#download-and-start)
3. [First steps](#first-steps)
4. [Everyday use](#everyday-use)
5. [Second monitor: a tab in its own window](#second-monitor-a-tab-in-its-own-window)
6. [Bookmarks](#bookmarks)
7. [Accounts and groups](#accounts-and-groups)
8. [Saving memory: sleeping accounts](#saving-memory-sleeping-accounts)
9. [Notifications](#notifications)
10. [Saved passwords](#saved-passwords)
11. [Privacy and safety](#privacy-and-safety)
12. [Your data, backups and moving to another PC](#your-data-backups-and-moving-to-another-pc)
13. [Updating](#updating)
14. [Keyboard shortcuts](#keyboard-shortcuts)
15. [Troubleshooting](#troubleshooting)
16. [Known limitations](#known-limitations)
17. [Asking for changes](#asking-for-changes)
18. [About the project](#about-the-project)

---

## Status and releases

| Version | Date | What it is |
|---|---|---|
| **1.8.0** | 2026-12-20 | **Bookmarks per account group** (each bar shows its group's bookmarks; existing bookmarks start without a group — assign them in Settings › Bookmarks), **select, drag and delete several bookmarks** in Settings, **Open all** for folders, **Close tabs to the left / right** ([Bookmarks](#bookmarks)). [Release notes and download](https://github.com/sidexhustle/ZEBrowser/releases/tag/v1.8.0) |
| 1.7.0 | 2026-12-20 | **Pictures and icons from a link**: paste the link of an image to use it as an account picture or a bookmark icon (bookmarks can also use an image file); **backups bring everything except logins** — also bookmarks, open tabs and website permissions; bookmarks get their **website icon** when you open the page ([Your data, backups and moving to another PC](#your-data-backups-and-moving-to-another-pc)). [Release notes](https://github.com/sidexhustle/ZEBrowser/releases/tag/v1.7.0) |
| 1.6.0 | 2026-12-20 | **Bookmarks** shared by all accounts and groups: a bookmarks bar below the address bar with folders, the star (or Ctrl+D) to bookmark a page, and import/export with Chrome and Edge ([Bookmarks](#bookmarks)). [Release notes](https://github.com/sidexhustle/ZEBrowser/releases/tag/v1.6.0) |
| 1.5.0 | 2026-12-20 | **Duplicate account**: right-click an account → *Duplicate account* — a copy with the same website, group, picture, options and remembered website permissions, right below the original; it starts signed out for your other login ([Accounts and groups](#accounts-and-groups)). Fewer websites are recognized by name; accounts of other websites show their address and a globe icon. [Release notes](https://github.com/sidexhustle/ZEBrowser/releases/tag/v1.5.0) |
| 1.4.1 | 2026-12-20 | **First release from this repository** — updates now come from here. A shorter list of websites is recognized by name; accounts of other websites show their address and a globe icon (they stay signed in). **Using an earlier version?** Update once by hand ([Updating](#updating)). [Release notes](https://github.com/sidexhustle/ZEBrowser/releases/tag/v1.4.1) |
| 1.4.0 | 2026-12-20 | **A tab in its own window** — for example on your second monitor: right-click a tab → *Move to new window*. Use both windows at the same time; closing the window brings the page back; tab windows reopen where they were. |
| 1.3.0 | 2026-12-20 | **ZE Browser.ico** next to Start.bat and **Create desktop shortcut** (Settings › General): start ZE Browser from a shortcut with its icon, pinnable to the taskbar. |
| 1.2.0 | 2026-12-20 | **See your saved passwords**: the eye in Settings › Passwords and in the key menu shows a password; Settings can also copy it. |
| 1.1.0 | 2026-12-19 | **Saved passwords** per account (fill with one click), an **export that brings everything** (pictures, settings and — protected by a file password — saved passwords), *Import a configuration…* on the welcome screen, and the fix for **uploading account pictures**. |
| 1.0.1 | 2026-12-19 | Fixes *Check for updates* / *Download and restart*, which could not download in 1.0.0. |
| 1.0.0 | 2026-12-19 | First stable release: everything planned for v0.1–v1.0 is done. Replaced by 1.0.1. |

- **What is planned next:** nothing is scheduled right now. New ideas and bugs you report appear on the [project board](https://github.com/users/sidexhustle/projects/3) (view *⭐ Product Dashboard*).
- **Downloads:** [GitHub Releases](https://github.com/sidexhustle/ZEBrowser/releases) — from 1.4.1 on; the changes of earlier versions are in the [CHANGELOG](https://github.com/sidexhustle/ZEBrowser/blob/main/CHANGELOG.md). Every release has a ZIP, a release manifest and `SHA256SUMS` (checksums to verify the download).

## Download and start

1. Open the [latest release](https://github.com/sidexhustle/ZEBrowser/releases/latest) and download **`ZE-Browser-<version>-portable-win-x64.zip`**.
2. Right-click the ZIP → *Properties* → tick **Unblock** (if shown) → OK.
3. Extract it to a folder where you can write files, for example `D:\Apps\ZE Browser`, your Documents folder or a USB drive — **not** `C:\Program Files`.
4. Double-click **`Start.bat`** in the `ZE Browser` folder (or `app\ZE Browser.exe`).
5. Windows may say *"Windows protected your PC"* because the app is not code-signed: choose **More info → Run anyway**. This appears once.

6. **Make a shortcut once:** Settings › General › **Create desktop shortcut**. A *ZE Browser* shortcut with the ZE icon appears on your desktop — right-click it to **pin it to the taskbar** or Start. From then on, start ZE Browser from there. (If you prefer your own shortcut: `ZE Browser.ico` next to `Start.bat` is the icon — shortcut *Properties › Change Icon… › Browse…*.)

Starting it again brings the open window to the front. Two copies in different folders run independently, each with its own data. If you move the folder, create the shortcut again.

**What are Start.bat and Update.bat for?** You don't need them in daily use. The program files in `app` are replaced as a whole when ZE Browser updates; `Start.bat` lives outside that folder so it can finish or undo an update that was interrupted (for example by a power cut) before starting ZE Browser — if the app ever tells you to use Start.bat, double-click it once. `Update.bat` is only the manual way to update from a downloaded ZIP (see [Updating](#updating)).

## First steps

1. Click **Add your first account**. Enter a name (for example *Shop*) and the website address (for example `example.com`). Choose a colour, a group and optionally a picture or initials.
2. The website opens in the new account. **Sign in on the website as usual.** ZE Browser never sees or stores your password; the website keeps you signed in.
3. Add the next account — even for the same website. Each account is completely separate: separate cookies, logins and storage.
4. **Click an account in the sidebar to switch.** One click, no menus. The active account is highlighted in the sidebar and its name is shown in the toolbar.

Tip: accounts of the same website are told apart by name, colour, picture/initials and the website badge, so you never post from the wrong one.

## Everyday use

- **Tabs:** each account has its own tabs (Ctrl+T new tab, Ctrl+W close, Ctrl+Shift+T reopen). Open tabs come back after a restart. Right-click a tab → **Close tabs to the left** or **Close tabs to the right**.
- **Links and sign-in windows:** links that open new windows become tabs of the **same account**; "Sign in with …" windows open as small popup windows in the same account. Popup windows always show the website address first in their title and can always be closed.
- **Address bar, back/forward, reload, home:** in the toolbar; the home button opens the account's home page.
- **Find in page** (Ctrl+F), **zoom** (Ctrl+Plus/Minus/0 or Ctrl+mouse wheel — remembered per website in each account), **full screen** (F11; videos can go full screen too).
- **Downloads:** saved to your Windows *Downloads* folder with progress in the toolbar; *Open* or *Show in folder* from the downloads button.
- **Uploads and drag-and-drop** into web pages work as in Chrome.
- **Right-click menu:** copy, paste, *Open link in new tab*, *Open link in default browser*, save or copy images, spelling suggestions.
- **Unread counts:** numbers like "(3) Messages" in page titles appear as a badge (or dot) on the account; right-click → *Mark as read*.
- **Audio indicator:** a speaker icon shows which tab and account play sound.
- While a menu or dialog is open, a still picture of the page stays visible behind it.
- **Second monitor:** any tab can move into its own window — see the next section.

## Second monitor: a tab in its own window

Use one account's page on your second monitor while you keep working in the main window — both at the same time.

1. **Right-click a tab** → **Move to new window** (or *More actions* ⋯ › *Move tab to new window*). The page moves into its own window **without reloading** and stays signed in.
2. **Drag the window** to your second monitor (grab it by its top row) and maximize it if you like.
3. Keep using the main window: switch accounts with one click as usual. The tab window keeps its page.

- **The tab window's top row:** the account it belongs to (picture, name, website), **Back**, **Forward**, **Reload**, **Home**, the **address bar**, the saved-password key, zoom and **Move back to main window**. Ctrl+F finds in its page; website questions (permissions, *Save password?*) appear in that window.
- **Close the tab window** (its **X**, Alt+F4 or Ctrl+W) and the page goes back into the main window's tabs — nothing reloads and the account you are looking at does not change. **Move back to main window** also shows it there.
- In the main window the tab is marked with a small window symbol. Selecting it shows **Show window** (brings the window to the front) and **Move back here**.
- Links that open a new tab from the tab window open it in the main window (in the same account). Sign-in popups open over the tab window.
- **After a restart** your tab windows come back on the same monitor, position and size. If that monitor is not connected, they open on one you can see.
- Closing the **main** window closes ZE Browser, tab windows included — they reopen next time.
- You can open several tab windows, also of different accounts. An account with a tab window never falls asleep automatically; *Sleep now* on it closes its window.
- Tab windows show the **bookmarks bar** too: a click opens the bookmark in that window.

## Bookmarks

Each bookmark or folder on the bookmarks bar **belongs to one account group, or to none**. The bar below the address bar shows the bookmarks of the group of the account you are using, and a bookmark opens in that account. Bookmarks without a group are listed only in Settings › Bookmarks — useful as a collection you sort later. To have a bookmark in two groups, make a copy.

- **Bookmark a page:** click the **star** at the right end of the address bar, or press **Ctrl+D**: it goes onto the bar of the account's group. A small panel lets you change the name, choose a folder, or **Remove** it. A filled star means the page is already bookmarked (Ctrl+D then edits it instead of adding it again).
- **Open:** click a bookmark to open it in the current tab. **Ctrl+click** or **middle-click** opens it in a new tab in the background.
- **Folders:** a folder on the bar opens a menu; folders inside it open submenus — as deep as you like. Bookmarks that do not fit on the bar are in the **»** menu at its end. Everything in a folder shows where its folder shows.
- **Open all:** right-click a folder on the bar → **Open all** opens the bookmarks directly in it (not in its subfolders) as new tabs of the account you are using. Handy for checking a list of pages with one account, closing them, then doing the same with another account.
- **Organise:** right-click the bar or a bookmark → *Open in new tab*, *Edit…* (name, address, icon, folder, group), *Delete*, *Add bookmark…*, *Add folder…*. All bookmarks as a list: **Settings › Bookmarks** (Ctrl+Shift+O) — each item on the bar shows its group, and you can show only one group. **Click** selects a bookmark, **Ctrl+click** adds one, **Shift+click** selects a range; **drag** the selection between items or onto a folder to move it; **Set group…** gives the selected items a group; **Delete selected…** deletes them together. The arrows move one item up or down. Deleting a folder that still contains bookmarks asks first.
- **Icons:** a bookmark shows its website's icon — also bookmarks added without one get it once you open their page. To choose another icon: *Edit…* › **From link…** (paste the link of an image and choose *Use*) or **From file…**; **Automatic icon** goes back to the website's icon.
- **Show or hide the bar:** **Ctrl+Shift+B**, right-click the bar → *Show bookmarks bar*, or Settings › Bookmarks.
- **From Chrome or Edge to ZE Browser:** in Chrome, *Bookmark manager* (Ctrl+Shift+O) › **⋮** › *Export bookmarks*; in Edge, *Favorites* › **⋯** › *Export favorites*. Then in ZE Browser: Settings › Bookmarks › **Import…** and choose that file. They arrive in a new folder **Imported** (or *Imported (1)*, …) **without a group**: give it a group in Settings › Bookmarks to show it on a bar. Entries that are not web pages (for example bookmarklets) are skipped and counted.
- **From ZE Browser to Chrome or Edge:** Settings › Bookmarks › **Export…** saves a bookmarks file. In Chrome: *Import bookmarks and settings* › *Bookmarks HTML file*; in Edge: *Import browser data* › *Favorites or bookmarks HTML file*.

## Accounts and groups

- **Edit:** right-click an account → *Edit account…* (name, address, colour, picture, website icon, notifications). Your login is not affected.
- **Picture:** in *Edit account…* choose **Upload image…** (a file) or **Image from link…**: paste the link of an image on the internet and choose *Use*. ZE Browser downloads it only then — without any of your logins — and keeps it only when you press *Save*. Links to your own computer or local network are refused; PNG, JPEG, GIF, WebP and ICO images up to 5 MB work.
- **Duplicate:** right-click an account → **Duplicate account** — the quick way to add another login for the same website. The copy has the same website, group, picture, website icon, *Never sleep*, notification setting and remembered website permissions, is called "… (copy)" with a different colour and appears right below the original. It opens the website **signed out**: sign in with the other login, then rename it with *Edit account…*. Sign-ins, saved passwords and open tabs are never copied.
- **Groups:** create, rename, collapse/expand, reorder and delete groups (Settings › Account groups, or right-click a group). Deleting a group lets you move its accounts elsewhere or delete them.
- **Order:** Settings › Manage accounts → arrows; right-click → *Move to group*.
- **Find account:** Ctrl+K.
- **Clear website data** (right-click → *Clear website data…*, or Settings › Manage accounts):
  - **Clear cache** — removes stored images and files; you stay signed in.
  - **Sign out and clear everything** — removes cookies and website storage of **this account only**; its open pages reload signed out. Name, group, tabs and settings stay. Other accounts are not touched.
- **Delete an account:** right-click → *Delete account…* — asks first, then removes the account and its login data from this computer (your account on the website itself is not deleted).

## Saving memory: sleeping accounts

- At start-up only the last used account loads; others load when you open them.
- Background accounts **sleep** after 15 minutes without use (Settings › Performance: change the time or choose *Never*). Sleeping accounts stay signed in and wake with one click.
- Right-click → *Sleep now*, or *Never sleep* for accounts that must stay awake.
- Accounts never fall asleep automatically while they play audio, use the camera or microphone, download a file, have a popup open or have a tab in its own window.
- **Memory use:** Settings › Performance › *Memory use* shows how much memory each awake account uses, the shared part of ZE Browser and the total, with a **Sleep** button per account.

## Notifications

- Websites can show desktop notifications only after you allow it, and only while Settings › Notifications allows them: an app-wide switch, and per account *Badge and pop-ups*, *Badge only* or *Off*.
- Notifications are labelled with the account; clicking one opens that account and tab (waking it if needed).
- If notifications do not appear: Settings › Notifications › **Enable Windows notifications** (adds one Start-menu shortcut for this copy of ZE Browser; no installer, no administrator rights). Also check Windows *Focus assist / Do not disturb*.

## Saved passwords

- **Saving:** after you sign in on a secure (HTTPS) website, a bar asks **Save the password for *you@example.com* on *example.com* in this account?** → *Save password* or *Not now*. If you later sign in with a different password, it offers **Update password**.
- **Filling:** when a website shows its sign-in form, a **key** appears in the toolbar (next to the ad-blocker shield). Click it → **Fill *you@example.com*** → click the website's *Log in*. No typing. The **eye** next to *Fill* shows the password in the menu.
- **Saving without signing in:** type the username and password on the page, click the key → **Save the login on this page**.
- **Managing:** Settings › **Passwords** lists your saved passwords per account (website and username). The **eye** shows a password, the **copy** button copies it, *Delete* removes it; *Offer to save passwords* switches the question off. A shown password hides itself again after 30 seconds.
- **Safety:** each password belongs to **one account and one exact website** — another account (even on the same website) or another website never gets it. Passwords are filled only when you click *Fill* in the toolbar, never because of something a page does, and they are encrypted for your Windows user. *Clear website data* keeps them; deleting an account deletes them.

## Privacy and safety

- **No telemetry, no account, no cloud.** ZE Browser itself only contacts ad-blocking filter servers (weekly) and GitHub when you click *Check for updates* / *Download and restart*.
- **Ad and tracker blocking:** one global switch for all accounts and websites (the shield in the toolbar shows how many requests were blocked).
- **Website permissions** are asked per account and website: notifications, **camera** and **microphone** (separately — allowing one never allows the other), location, reading the clipboard. Answers can be remembered and removed in Settings › Website permissions; a duplicated account starts with the same remembered answers.
- **Links to other apps** (`mailto:`, `tel:`, app links) open only after you confirm; known dangerous ones are always refused.
- Web pages run isolated and sandboxed; popups cannot pretend to be other programs.
- Downloaded files are marked as coming from the internet, so Windows SmartScreen and Office protect you as usual.

## Your data, backups and moving to another PC

All personal data is in the **`data`** folder next to `app`. Treat it like a browser profile and keep it when you update or move ZE Browser. Settings › About shows and opens it.

| In `data\` | Contents |
|---|---|
| `application.db` | Groups, accounts, open tabs, settings, remembered permissions, saved passwords (encrypted for your Windows user), bookmarks |
| `browser\` | Website data; each account's login is in `browser\Partitions\<account id>` |
| `backups\` | Automatic copies of the settings (newest five), copies made before upgrades and imports |
| `logs\` | `main.log` — records only website names, never full addresses or page content |

- **Export / import:** Settings › Backup and restore › *Export…* saves your groups, accounts (names, addresses, colours, **pictures**), settings, **bookmarks** (with icons), the **open tabs** of each account and the **website permissions** you allowed or blocked as a `.json` file. It contains the addresses of your tabs and bookmarks as readable text: keep it private. With **Include saved passwords** (on when you have any) it also contains your saved passwords, protected by a **file password** you choose (at least 10 characters — write it down; it cannot be recovered). *Choose file…* shows a preview first (also how many bookmarks, tabs and permissions, with an option to leave the permissions out), asks for the file password, and saves a copy of your current data; a wrong password changes nothing. Restoring adds the bookmarks in a new folder **Imported** without a group — your bookmarks stay; give the folder a group in Settings › Bookmarks. Accounts that are new on that computer open their saved tabs; accounts already there keep theirs.
- **Never in a backup:** cookies and website storage (your logins — you sign in once per account on the new computer), browsing history, zoom levels, the window size and position, and the download list.
- **Automatic copies:** if the settings file is ever damaged, ZE Browser offers to restore the newest good copy instead of starting empty. Logins are not affected.
- **Moving to a new computer:** on the old one, *Export…* with *Include saved passwords*. On the new one, download and start ZE Browser, choose **Import a configuration…** on the welcome screen, pick the file and enter the file password. Your accounts, groups, pictures, settings, bookmarks, open tabs, website permissions and saved passwords are there. Each website asks you to sign in once (logins never leave a computer): click the key → *Fill* → *Log in*.
- **Copying the whole folder** to another PC or Windows user also brings accounts and settings, but logins and saved passwords are encrypted for the old Windows user: Settings › Passwords marks them "saved on another computer" — import your export file to restore them.

## Updating

- **In the app:** Settings › About › **Check for updates**. If a newer version exists, click **Download and restart**. ZE Browser verifies the download, replaces only the program files, keeps your data and restarts. Finish calls and downloads first.
- **By hand:** download the new ZIP, close ZE Browser and drag the ZIP onto **`Update.bat`**.
- **Coming from a version before 1.4.1:** it cannot find new versions by itself — update once by hand (above) with the 1.4.1 ZIP. From 1.4.1 on, the in-app update works.
- The previous program files are kept in `app.previous` and restored automatically if an update fails. An older version will not open data that a newer version has upgraded.
- ZE Browser never checks for updates by itself — check now and then, because security fixes for the built-in Chromium arrive with new versions.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Alt+1 … Alt+9 | Switch to account 1–9 (sidebar order) |
| Alt+↑ / Alt+↓ | Previous / next account |
| Ctrl+K | Find account |
| Ctrl+T / Ctrl+W | New tab / close tab |
| Ctrl+Shift+T | Reopen closed tab |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab |
| Ctrl+1 … Ctrl+8, Ctrl+9 | Go to tab 1–8, last tab |
| Ctrl+L | Edit address |
| Alt+← / Alt+→ | Back / forward |
| F5 / Ctrl+R | Reload |
| Alt+Home | Home page of the account |
| Ctrl+F | Find in page |
| Ctrl+Plus / Ctrl+Minus / Ctrl+0 | Zoom in / out / reset |
| Ctrl+D | Bookmark this page |
| Ctrl+Shift+B | Show or hide the bookmarks bar |
| Ctrl+Shift+O | Bookmarks (in Settings) |
| F11 | Full screen |
| Ctrl+, | Settings |
| Esc | Close settings, dialog or find bar |

These also work while a web page has focus (except Ctrl+K, which websites often use themselves).
In a **tab window**, Ctrl+L, F5/Ctrl+R, Alt+←/→, Alt+Home, Ctrl+F, Ctrl+Plus/Minus/0 and F11 act on that window, and Ctrl+W closes it (the page goes back to the main window); account, tab and bookmark shortcuts work in the main window.

## Troubleshooting

| Problem | What to do |
|---|---|
| "Windows protected your PC" | Builds are not code-signed: **More info → Run anyway** (only for ZIPs from the official releases page). |
| A website says the browser is not supported, or "Sign in with Google" refuses | ZE Browser identifies itself honestly as an Electron-based browser. Use the website's own login (Instagram and LinkedIn work, for example). |
| No key in the toolbar on a sign-in page | The key appears only on secure (HTTPS) websites that show a password field in the page itself. Sign in by hand once and choose *Save password*. |
| A saved password says "saved on another computer" | It was encrypted for another Windows user (copied folder). Import your export file, or sign in and save it again. |
| An account behaves strangely or shows an old page | Right-click → *Clear website data…* → *Clear cache*. If that does not help: *Sign out and clear everything*, then sign in again. |
| No desktop notifications | Allow notifications for the website, check Settings › Notifications, click *Enable Windows notifications*, check Windows Focus assist. |
| "The data folder was used by a newer version" | Start the newer version again. The previous program files are in `app.previous`. |
| A version before 1.4.1 says "Could not check GitHub Releases" or finds no new version | It looks in a place that is no longer used: update by hand once — drag the 1.4.1 ZIP onto `Update.bat` (ZE Browser closed). |
| An update was interrupted | Start ZE Browser with `Start.bat`; it finishes or rolls back the update without touching your data. |
| "ZE Browser cannot write to its data folder" | Move the `ZE Browser` folder somewhere you can write files (not `C:\Program Files`). |
| Something else | Open an issue (below). The log file is `data\logs\main.log`; check it before sharing — it contains folder paths but no passwords or full web addresses. |

## Known limitations

- Builds are not code-signed (SmartScreen warns on first start).
- **Screen sharing is not available.** Websites cannot capture your screen in ZE Browser: the browser engine cannot reliably limit what a website captures, so every request is refused for your safety. Use Chrome or Edge for video calls in which you share your screen.
- Some sign-in providers (notably "Sign in with Google") may refuse ZE Browser.
- Notification action buttons and notifications from websites that are not open are not supported.
- Backups do not contain logins (cookies and website storage), history, zoom levels, the window size and position or the download list: after an import, sign in once per account (the key fills the password).
- Saved passwords work only on HTTPS websites and in the page itself (not in sign-in forms embedded from another website).
- The ad blocker filters network requests only; empty ad spaces can remain.
- A tab window shows one tab. Downloads started in it are listed in the main window's toolbar. Bookmarks are added and organised in the main window.
- Bookmarks are dragged only in Settings › Bookmarks, not on the bookmarks bar. A bookmark gets its website's icon only for exactly its address (a page that moves you elsewhere keeps the globe until you choose an icon).
- Images from links: some websites refuse direct downloads of their images or need you to be signed in; then save the image and use *From file…* / *Upload image…*.
- Updates are manual (*Check for updates*); ZE Browser bundles its own Chromium.

## Asking for changes

Open a [new issue](https://github.com/sidexhustle/ZEBrowser/issues/new/choose) and choose a template — **Quick task** needs only a title (a screenshot helps for bugs). The AI agents that develop ZE Browser complete the details, ask you only when a decision is needed (status *Waiting for Owner* on the [project board](https://github.com/users/sidexhustle/projects/3)), implement, test and release it.

Security problems: please report them privately (repository *Security* tab → *Report a vulnerability*).

## About the project

- **Licence:** [MIT](https://github.com/sidexhustle/ZEBrowser/blob/main/LICENSE). The download lists all bundled open-source components in `app\THIRD-PARTY-NOTICES.txt`.
- **Source code:** <https://github.com/sidexhustle/ZEBrowser>. Development is done by AI coding agents following [AGENTS.md](https://github.com/sidexhustle/ZEBrowser/blob/main/AGENTS.md); technical documentation is in the repository.
- **Project board:** [ZE Browser project](https://github.com/users/sidexhustle/projects/3) — *⭐ Product Dashboard* shows what needs your attention.
- **Changes per version:** [CHANGELOG](https://github.com/sidexhustle/ZEBrowser/blob/main/CHANGELOG.md).
