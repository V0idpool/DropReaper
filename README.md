<div align="center">
  <p>DropReaper is a Windows app that watches Twitch and Kick streams in the background and farms drops for you. You can run multiple Twitch and Kick accounts at the same time since each account gets its own separate browser profile.</p>

<img width="1220" height="902" alt="Screenshot 2026-12-19 071941" src="https://github.com/user-attachments/assets/fd6e9b4f-f272-4882-ae6f-8220f86e449c" />
</div>

## Setup

1. Download the release zip and extract it somewhere (like your Desktop). Don't put it inside `Program Files` so Windows doesn't fight it over permissions.
2. Run `DropReaper.exe`. Windows SmartScreen will probably pop up the first time since I don't pay for a code-signing cert. Click `More info` and then `Run anyway`.
3. Click `+ Twitch Account` or `+ Kick Account` on the Dashboard (or the Accounts tab).
4. Log in through the popup window. Once it connects, DropReaper loads your active campaigns and starts farming automatically.

What you need to run it:
- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2 Runtime (already installed on Windows 11, and usually already on Windows 10)

## How to Use It

### Dashboard

The three boxes at the top show how many accounts are currently mining, how many active campaigns are tracked, and whether you're running in `160p Muted Video` or `HEAD-Only Mode`. Clicking any of those boxes jumps straight to its tab.

Right above the `Active Sessions` list you've got the quick add buttons, a `Stats Report` button, and a live `Today:` counter showing how many drops, bonus/raid points, and watch streaks you've got today.

Under that is the `Active Sessions` list showing all your accounts, what channel they're watching, the current campaign, next drop, and progress. Click any account row to see the drop image and progress bars in the `Selected Session` box at the bottom (or your Kick viewer level / Twitch watch streak progress when idle farming).

Right-click any row in `Active Sessions` to:
- Open the stream in your browser (if dual-channel idle farming is running, it opens both)
- Copy the channel name
- Jump straight to that account's campaigns
- Reload drops for that account
- Enable or disable the account

### Accounts

This is where you manage your saved Twitch and Kick logins. Pick an account from the list to sign back in, enable or disable it, reload its drops, open its `Settings...`, or remove it.

If you want one account to behave differently from the rest, hit `Settings...` (or right-click it and click `Account Settings...`). You can override your global settings just for that account, including giving it its own game filter using the same picker window. You can also set a custom proxy (`http://`, `https://`, `socks4://`, or `socks5://`) if you're running multiple accounts. Saving a new proxy restarts that account's background browser automatically. Note: proxies with `user:pass@` in the URL don't work directly with WebView2, so stick to an IP-whitelisted or local proxy.

The `Proxy` column shows whether an account is `Direct` or using a proxy, and the bottom shows where that account's browser profile folder is stored (plus a note if it has custom overrides turned on). You can also right-click any account and hit `Open Profile Folder` to jump straight to it in Explorer.

### Campaigns

Pick an account from the dropdown at the top to see all of its campaigns. Leave `Hide Completed` checked if you don't want finished campaigns clogging up the list.

Click a campaign to load all of its rewards in the bottom table. Clicking any reward shows a bigger preview of the item and its watch time on the right side. If you're farming unlinked campaigns, finished ones will show as `LINK TO CLAIM` until you link your account.

If there's a specific game you want farmed right now instead of waiting on the automatic queue, select the campaign and hit `Pin & Mine Selected`. It'll stay prioritized until you click `Clear Pin`.

Right-click any campaign to:
- Pin or unpin it
- Add the game slug straight to your whitelist or blocklist
- Copy the game slug
- Open the Twitch or Kick drops page in your browser

Right-click any reward to copy its name or open your drops inventory in your browser.

Tip: You can click any column header in the tables to sort by that column, and drag the dividers between column headers to resize them. It saves your column widths now so you won't have to redo them every time you open the app.

### Settings

**Mining & Bandwidth**

- `Auto-Claim Completed Drops` - Claims drops automatically as soon as they finish on both Twitch and Kick.
- `HEAD-Only Mode (Low Bandwidth)` - Uses lightweight polling instead of playing a muted 160p video stream. Good if you want to save bandwidth. (Potato Net)
- `Prioritize Badge Campaigns` - Farms chat badge drops before normal item drops.
- `Kick Level Farming` - Enables Kick viewer XP/level farming.
- `Claim Twitch Bonus Points (+50)` - Automatically clicks the +50 channel points bonus chest on Twitch while watching.
- `Twitch Watch Streaks (When Idle)` - Watches channels for 12 minutes each to build watch streaks when you don't have active Twitch drops.
- `Farm Followed Streamers (When Idle)` - Pulls your live followed Twitch and Kick channels when idle so you're farming watch streaks, channel points, and Kick levels on streamers you actually watch.
- `Farm Unlinked Campaigns (Watch Only)` - Keeps watching `LINK NEEDED` campaigns so you can earn the time now and link your game account later before they expire. It won't try to auto-claim them.
- `Campaign Priority` - Controls how campaigns get picked when nothing is pinned (`Availability Then Progress`, `Ending Soonest`, `Least Time To Next Reward`, or `Highest Completion`).
- `General Drop Streamers` - Controls how channels get picked for general drops (`Top Viewers (Default)`, `Prefer Followed`, or `Smaller Streamers`).

**System & Notifications**

- `Start with Windows` - Launches DropReaper when Windows boots.
- `Start Minimized to Tray` - Keeps the window hidden in the system tray on startup.
- `Notify on Auto-Claim` - Shows a tray popup whenever a drop gets auto-claimed.
- `Notify When Ready (Manual Claim)` - Shows a tray popup when a drop hits 100% and needs to be claimed manually.
- `Debug Logging` - Turns on extra log output if something acts up and you want to see what happened.
- `Discord Rich Presence` - Off by default (needs the Discord desktop app). Shows your current game, drop, and account count without showing your Twitch or Kick usernames, switches to today's drop count when idle, and clears when you pause or close the app.

**Game Filters**

Click `Manage Game Filters...` to pick which Twitch or Kick games you want farmed. You can search through discovered games, double-click to move them over, or add one manually by typing its name or slug. Leave the list empty to allow everything.

By default it acts as a whitelist (only farms the games you pick). Check `Exclude Mode (Blacklist)` if you want to farm everything except the games in your list. You can also right-click a campaign on the Campaigns tab to add it straight from there, or hit `Clear Game Filters` to wipe everything back to default.

**Priority Channels**

Click `Manage Channels...` to load your followed Twitch and Kick channels, set the order you want them farmed when idle, or ignore channels you don't want watched. You can also add a channel manually if you don't follow them.

**Discord Webhook**

Click `Discord Webhook...` to paste in a webhook URL from your own Discord channel (don't share your webhook URL with people you don't trust) and choose which alerts you want (`Drop Claimed`, `Drop Ready to Claim`, `Session / Cookie Expired`, and `New Drop Campaigns Go Live`). Hit `Send Test` to make sure it went through.

If you want it to `@` ping you, paste your Discord User ID into `Ping Discord User ID` or hit `Detect` to grab it from the Discord desktop app. `Only @ Ping on Ready to Claim / Session Expired` is on by default so you don't get pinged for every auto-claim. Even if you turn that off, `New Drop Campaigns Go Live` still posts as a normal message without pinging you, since only your own drop and session alerts use the ping. Leave the webhook URL blank if you don't want Discord alerts.

**History & Stats**

Click `Open Stats Report` to generate a local HTML report and open it in your browser. The left sidebar splits it into four views:
- `Overview` - Charts and recent activity.
- `Loot Vault` - Your claimed drops as cards or a table, with a badges-only toggle.
- `Activity Feed` - Timeline of bonus chests, raids, predictions, streaks, and Kick level-ups.
- `Accounts & Games` - Breakdown by account and game.

Everything filters live by date, platform, account, or search, and you can copy a Discord summary, print it, or export to CSV/JSON.

**Twitch Points**

Click `Points & Raids...` for extra Twitch channel point stuff:
- `Stay Through Twitch Raids (+250)` - Sticks around through a raid countdown and briefly after the redirect so you get the +250 raid bonus.
- `Dual-Channel Idle Farming` - Opens a second hidden tab when you don't have active Twitch drops so you can farm streaks and points on two channels at once. It closes itself as soon as a real drop campaign kicks in.
- `Auto-Bet on Twitch Predictions` - Off by default. If you turn it on, you can stick to `Majority Odds Only` (at least 55%) and set a `Max Bet Per Prediction`, `Minimum Point Reserve`, and `Max Daily Risk Cap Per Account` so it can't drain your points. If it can't read your balance for whatever reason, it just skips the bet.

**Config Backup**

Use `Export...` and `Import...` to save or restore your settings, filters, priority channels, window size/columns, and Discord webhook as a JSON file. Your logins, cookies, browser profiles, and per-account proxies aren't included. Just keep the exported file to yourself if you have a Discord webhook set, since the URL is saved in it.

### Logs

Shows live miner output with color coding for Twitch, Kick, warnings, and errors. Use the top buttons or right-click inside the log window to copy all logs, clear them, or open the logs folder on disk.

### Sidebar & System Tray

At the bottom of the sidebar you've got three quick controls:
- `Pause Mining` / `Resume Mining` - Pauses or resumes every account at once.
- `Refresh Drops` - Forces a drop refresh across all connected accounts.
- `Minimize to Tray` - Hides DropReaper to the system tray while it keeps farming.

Double-click the tray icon to bring the window back up, or right-click it to open DropReaper, refresh all drops, open the stats report, check for updates, or exit. Clicking the X button on the main window will ask if you want to minimize or close the app completely. Window size and position are saved automatically when you close it.

### If You Need Help

Feel free to ping me, or DM me if you have questions!

https://discord.com/users/152639779584999434
