# DropReaper

DropReaper is a Windows app that watches Twitch and Kick streams in the background and farms drops for you. You can run multiple Twitch and Kick accounts at the same time since each account gets its own separate browser profile.

<div align="center">
  <h1>DropReaper | Twitch & Kick Drop Miner v0.8a</h1>
  <p>DropReaper is a Windows app that watches Twitch and Kick streams in the background and farms drops for you. You can run multiple Twitch and Kick accounts at the same time since each account gets its own separate browser profile.</p>

  <img width="1222" height="758" alt="image" src="https://github.com/user-attachments/assets/29522d0f-0448-47c2-abb1-6f8a3921ea6b" />
</div>

## Setup

1. Download the release zip and extract it somewhere (like your Desktop). Don't put it inside `Program Files` because it saves its settings, logs, and browser profiles locally.
2. Run `DropReaper.exe`. Windows SmartScreen will probably pop up the first time since I don't pay for a code-signing cert. Click `More info` and then `Run anyway`.
3. Click `+ Twitch Account` or `+ Kick Account` on the Dashboard (or the Accounts tab).
4. Log in through the popup window. Once it connects, DropReaper loads your active campaigns and starts farming automatically.

What you need to run it:
- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2 Runtime (already installed on Windows 11, and usually already on Windows 10)
- .NET 10 Desktop Runtime (only needed if you downloaded a non-self-contained build)

## How to Use It

### Dashboard
The three boxes at the top show how many accounts are currently mining, how many active campaigns are tracked, and whether you're running in `160p Muted Video` or `HEAD-Only Mode`. Clicking any of those boxes jumps straight to its tab.

Under that is the `Active Sessions` list showing all your accounts, what channel they're watching, the current campaign, next drop, and progress. Click any account row to see the drop image and progress bars in the `Selected Session` box at the bottom (or your Kick viewer level if you're level farming).

Right-click any row in `Active Sessions` to:
- Open the stream in your browser
- Copy the channel name
- Jump straight to that account's campaigns
- Reload drops for that account
- Enable or disable the account

### Accounts
This is where you manage your saved Twitch and Kick logins. Pick an account from the list to sign back in, enable or disable it, reload its drops, or remove it.

The bottom shows where that account's browser profile folder is stored. You can also right-click any account and hit `Open Profile Folder` to jump straight to it in Explorer.

### Campaigns
Pick an account from the dropdown at the top to see all of its campaigns. Leave `Hide Completed` checked if you don't want finished campaigns clogging up the list.

Click a campaign to load all of its rewards in the bottom table. Clicking any reward shows a bigger preview of the item and its watch time on the right side.

If there's a specific game you want farmed right now instead of waiting on the automatic queue, select the campaign and hit `Pin & Mine Selected`. It'll stay prioritized until you click `Clear Pin`.

Right-click any campaign to:
- Pin or unpin it
- Add the game slug straight to your whitelist or blocklist
- Copy the game slug
- Open the Twitch or Kick drops page in your browser

Right-click any reward to copy its name or open your drops inventory in your browser.

Tip: You can click any column header in the tables to sort by that column, and drag the dividers between column headers to resize them.

### Settings

**Mining & Bandwidth**
- `Auto-Claim Completed Drops` - Claims drops automatically as soon as they finish on both Twitch and Kick.
- `HEAD-Only Mode (Low Bandwidth)` - Uses lightweight polling instead of playing a muted 160p video stream. Good if you want to save bandwidth. (Potato Net)
- `Prioritize Badge Campaigns` - Farms chat badge drops before normal item drops.
- `Kick Level Farming` - Enables Kick viewer XP/level farming.
- `Campaign Priority` - Controls how campaigns get picked when nothing is pinned (`Availability Then Progress`, `Ending Soonest`, `Least Time To Next Reward`, or `Highest Completion`).

**System & Notifications**
- `Start with Windows` - Launches DropReaper when Windows boots.
- `Start Minimized to Tray` - Keeps the window hidden in the system tray on startup.
- `Notify on Auto-Claim` - Shows a tray popup whenever a drop gets auto-claimed.
- `Notify When Ready (Manual Claim)` - Shows a tray popup when a drop hits 100% and needs to be claimed manually.
- `Debug Logging` - Turns on extra log output if something acts up and you want to see what happened.

**Game Filters**
If you only want drops for specific games, type their slugs separated by commas (like `rust, escape-from-tarkov`) into the Twitch or Kick box and hit `Apply Game Filters`. Leave it blank to allow everything.

By default it acts as a whitelist (only farms the games you type in). Check `Exclude Mode (Blacklist)` if you want to farm everything except the games you list.

Once your accounts load campaigns, discovered game slugs show up right underneath the boxes so you don't have to guess them, or you can just right-click a campaign on the Campaigns tab to add its slug automatically. Hit `Clear All Filters` to wipe them back to default.

### Logs
Shows live miner output with color coding for Twitch, Kick, warnings, and errors. Use the top buttons or right-click inside the log window to copy all logs, clear them, or open the logs folder on disk.

### Sidebar & System Tray
At the bottom of the sidebar you've got three quick controls:
- `Pause Mining` / `Resume Mining` - Pauses or resumes every account at once.
- `Refresh Drops` - Forces a drop refresh across all connected accounts.
- `Minimize to Tray` - Hides DropReaper to the system tray while it keeps farming.

Double-click the tray icon to bring the window back up, or right-click it to open DropReaper, refresh all drops, or exit. Clicking the X button on the main window will ask if you want to minimize or close the app completely.


### If You Need Help
Feel free to ping me, or DM me if you have questions!

https://discord.com/users/152639779584999434
