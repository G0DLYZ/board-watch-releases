# Board Watch downloads

**Newest version: 3.3** — [Download BoardWatch-3.3-update.zip](https://github.com/G0DLYZ/board-watch-releases/raw/main/BoardWatch-3.3-update.zip)

## Install or update
1. Download the zip above. Right-click it → **Extract All…** → Extract.
2. In the folder that opens, double-click **Update Board Watch to 3.3.cmd**. It finds your Board Watch folder, closes Board Watch,
   installs the new version and starts it again. Settings, history, racks and charts are kept.
   (If Windows says "Windows protected your PC": More info → Run anyway.)

From 3.1 on you don't need to come back here: Board Watch shows an **"Update to x.x"** button at the top
whenever a new version is published here.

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
