# Board Watch downloads

**Newest version: 3.11.1** — [Download BoardWatch-3.11.1-update.zip](https://github.com/G0DLYZ/board-watch-releases/raw/main/BoardWatch-3.11.1-update.zip)

## Install or update
1. Download the zip above. Right-click it → **Extract All…** → Extract.
2. In the folder that opens, double-click **Update Board Watch to 3.11.1.cmd**. It finds your Board Watch folder, closes Board Watch,
   installs the new version and starts it again. Settings, history, racks and charts are kept.
   (If Windows says "Windows protected your PC": More info → Run anyway.)

From 3.1 on you don't need to come back here: Board Watch shows an **"Update to x.x"** button at the top
whenever a new version is published here.

## What's new in 3.11.1
- **Updates no longer stop with "[WinError 5] Access is denied"** when OneDrive or an antivirus is busy with the Board Watch folder.
- **A warning when an update is blocked:** it says what happened and what to do, puts everything back and starts Board Watch again. If Board Watch is in a OneDrive folder, it says so before you update.

## What's new in 3.11
- **Alerts always get through:** history.csv open in Excel, a full disk or one wrong phone number no longer stops them. A rack that goes dark is one line instead of one per miner.
- **Auto restart** isn't held up any more by miners without power. Passwords follow a miner to its new IP, and newer Whatsminers use the right one.
- **Set the right pools** always asks first and lists the worker names it keeps, puts back or skips.
- **Stop watching** asks first: for 1 hour (it starts again by itself) or until you start it. An amber bar shows while nobody is watching.
- **Farm map:** Search works on it, wrong pools are a steady purple frame, and dead boards show on the temperature view too.
- **The window fits smaller screens** (from 1100 x 680) and Windows display scaling. Settings scrolls. F5 scans, Ctrl+F searches, Ctrl+1 to Ctrl+5 open the pages.
- **Phone updates:** tests use what is in the boxes without saving it, and there is a "Test call".

## What's new in 3.10
- **TH of each board:** hover a square on the farm map and each board's box shows the TH/s that board makes, instead of just "ok".
- **Double-click a square to open the miner's web page** again. One click still opens the menu; it waits about a third of a second for a second click.

## What's new in 3.9
- **Trend squares as big as miner squares:** the trend squares on the farm map are now the same size as a miner square and stand in one column right against the end of the full rows, no gap.

## What's new in 3.8.1
- **Restart works on stock Antminers:** instead of failing with "only allows a full reboot", it reboots the miner (the only restart stock firmware has) and says so. Same for Telegram /restart.

## What's new in 3.8
- **An update that goes wrong is undone by itself:** if the new version doesn't start within 90 seconds, the old one is put back.
- **Restore previous version.cmd** in the Board Watch folder goes back to the version before the last update, any time.
- The READ ME is now a short manual (quick start, daily routine, troubleshooting). The version history moved to CHANGES.txt.
- Unused old code removed; automated tests now run on every change.

## What's new in 3.7
- **Updates are signed.** From 3.7 on, Board Watch only installs an update signed with its own key, which is kept off GitHub.
- **Passwords are encrypted** with Windows' own encryption (only this Windows account on this PC can read them).
- **Changing passwords can't lock you out:** the new password is saved for each miner it worked on; Settings switches only when every miner has it.
- **SSH** remembers each miner's key and refuses a different one on the same IP.
- **Hung miners don't slow the scan**, and miners that aren't Antminers no longer get web logins every scan.
- LuxOS, Braiins, VNish and Antminer fixes (sessions closed after use, fewer logins, newer password and blink formats).
- Large networks: the real subnet size is used, history.csv rotates at 20 MB, Excel-safe CSV files.

## What's new in 3.6
- **Auto restart is safer.** Miners whose mining program stopped answering now count in the "a quarter of the farm is failing,
  so hold off" stop, so a switch or firewall problem can't make it reboot the farm. After a power cut it waits the full time
  again before rebooting. Miners with no power don't block the hung ones. At most 20 auto restarts an hour.
  **/autorestart off** in Telegram stops it right away.
- **Reboot** button (miner menu, selection bar, Problems, Telegram /reboot 045), and **In repair**: no alerts and no auto
  restart for a miner until a date, with a note.
- **Pools:** new installs no longer assume ViaBTC; the pools most of the farm uses are learned on the first scan. New
  **pool account** check (the wallet before the dot). A "devfee" pool in slot 1 is no longer hidden. "Set the right pools"
  shows now/after before it asks.
- **Alerts:** overheating alert, "keeps restarting" alert, boards already dead at install are reported, a rack that loses
  power is one message, failed phone alerts are sent again, max 3 pages an hour per miner, quiet hours.
- Settings, history and state survive a power cut while saving.

## What's new in 3.5
- **Auto restart** (off until you turn it on: Settings → Auto restart). A miner that makes 0 hashrate, has a hashboard down,
  or whose mining program stops answering is restarted by itself: first a mining restart, then a full reboot if that didn't help.
- No API keys: it signs in with the passwords under Settings → Miner passwords. **VNish** uses the VNish password;
  **stock Antminer** signs in to the miner's web page with the Antminer web password and presses Reboot.
  LuxOS, Braiins OS and Whatsminer restart mining like the Restart button.
- Safe by default: waits 10 minutes first, 30 minutes between tries, at most 3 tries per miner a day (then it tells you),
  at most 5 miners per scan, and nothing restarts when a quarter of the farm fails at once (pool, power or network problem).
  Every try is in History.

## What's new in 3.4
- **Total hashrate** is now what your pools accept: each miner's hashrate less the part of its work the pool rejected
  (rejected + stale shares). It shows every GH/s, e.g. 11.216244 PH/s, never rounded up. The phone updates use the same number.
- **Miners alive** (was "Miners watched"): miners that answer right now, with or without faults. Missing miners aren't counted.
- **No name**: miners that answer but have no worker name / pools set are listed at the bottom of the Miners tab.
- **Remove from map / Forget is only for now**: the miner comes back by itself when its last IP answers again or its
  worker name shows up. **Settings → Ignored miners** lists what's hidden, with "Show again".

## What's new in 3.3
- Farm map: **trend arrows** at the right edge of every row of miners (a row runs across racks standing side by side).
  Blue line up = the row makes more hashrate than its average, red line down = less, grey = within 1%.
  The % shows how much. Hover a square to see the numbers.
- **Trend** switch at the top right of the Farm map: 1h, 12h, 24h, 1 week, 1 month. Uses the chart history
  Board Watch already keeps, so it works right away.

## What's new in 3.2.1
- Fix: on some PCs the Update button said "Couldn't check ... CERTIFICATE_VERIFY_FAILED". It now checks GitHub's
  certificate the way Windows does. If your PC showed that message, install the newest version once by hand with the link above;
  after that the Update button works.

## What's new in 3.2
- Farm map: **left click** a square opens its menu (open web page, copy IP, rename, restart, blink...).
  **Right click** selects squares (hold the right button and drag to select many).
- **Reset rack layout** (Racks... window, or Edit racks): a warning shows first and nothing changes until you press Reset.
  Empty the racks, or delete everything. A copy of the old layout is saved first.
- **IP Report**: Rename and Restart mining straight from the pop-up and from the button-press list.

## What's new in 3.1
- The Update button: Board Watch looks for new versions by itself (when it opens, then every 6 hours)
  and installs them in one click, after asking you.
