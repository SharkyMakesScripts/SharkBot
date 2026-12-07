# SharkBot

A free helper panel for the browser game [Space Alpha](https://spacealpha.net/). SharkBot reads the game pages you open, saves them in your browser, and turns them into numbers you can plan with: calculators, an empire overview, income tools and net worth statements. It only reads and calculates; it never clicks or plays for you.

**Version 4.2.56** · made by Sharky · not affiliated with Space Alpha's developers · [Privacy policy](PRIVACY.md)

## Install

Use **one** of these, not both.

**Option 1: Chrome extension (Chrome, Edge, Brave and other Chromium browsers)**
Install **[SharkBot for Space Alpha](https://chromewebstore.google.com/detail/sharkbot-for-space-alpha/ddphjfnmibmfhbebdmnpkadikapichnf)** from the Chrome Web Store, then refresh any spacealpha.net page. Nothing else to set up, and Chrome keeps it updated by itself. New versions reach the store a little later than Tampermonkey, because Google reviews each one.

**Option 2: Tampermonkey (any browser, newest versions first)**
1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension.
2. **Chrome / Edge / Brave:** open `chrome://extensions`, click Tampermonkey's **Details** and turn on **Allow User Scripts** (on older versions, turn on **Developer mode** instead). New browser profiles need this too.
3. Open **https://raw.githubusercontent.com/SharkyMakesScripts/SharkBot/main/SharkBot.user.js** and click **Install** on Tampermonkey's page.
4. Refresh any spacealpha.net page. The panel appears at the top right.

**Opera / Opera GX:** install Tampermonkey from Opera's own add-ons store, then in `opera://extensions` turn on **Developer mode** and Tampermonkey's **Allow user scripts**.

**Switching between them:** in the one you're leaving, use ⚙ Settings → **Download my data**, then turn it off. In the new one, use **Import data**. Each keeps its own saved data, and running both shows a red "two copies" bar.

**Phones and tablets** aren't supported yet.

**With Tampermonkey, install only from that link and update with SharkBot's Update button.** Don't paste SharkBot into a new script: two copies running at once make it glitchy (a red bar tells you if that happens; delete the older one in Tampermonkey's dashboard).

## Getting started

1. **Password:** the first time, SharkBot asks you to create a password (8+ characters). Everything it saves is encrypted with it, and it never leaves your browser. Nobody, including Sharky, can see or recover it. Tick **Remember me** to stay unlocked on your own computer.
2. **Register:** click **Register** on the Welcome tab and wait for Sharky to accept you. Registering sends only your game name, a random install code and the SharkBot version.
3. **Take the tour:** a short tour shows how everything works. Replay it any time from ⚙ Settings.
4. **Just play.** SharkBot saves each page as you open it. For the best results, visit on each planet: **Nation, Units (Train Units), Facilities, Research, Bank** (all its tabs), **Market** and **Cards**. Click **Manual Scan** to rescan a page.

New accounts work too: anything you don't have yet (research, facilities, Barracks) counts as level 0.

## What it does

**Panel**
- Drag it by its header; it always stays on screen. Resize from the corner, or **⤢** to fill the screen.
- **−** shrinks it to a small shark logo: click the logo to open it, drag it to move it. A dot on the logo shows when an update is out.
- Drag tabs to reorder them, drag one off the panel to pop it out, or hide it. Sort any table by clicking a column title. All text can be copied.
- Colour schemes, including **Solarized Dark**, plus your own custom colours, and a UI size slider.

**Planet, Empire and Global tabs**
- Every planet's units, facilities, areas, inventory, nation stats, colony status, defense and pollution, side by side or compared with another planet.
- **Empire → Overview:** every planet on one screen (training, factory, resources per tick, attacks, fleets, heroes), with anything idle or ending soon flagged. Per planet: **resources at risk**, **turns at risk** (to retrain your units) and **abandon cost** (to rebuild the colony from zero).
- Research, bank, Central bank, Hero cards (with exact time left), spy reports, market prices, TRAPs and NERDs.

**Calculators** (about 20)
- **Income:** Credit Gen, Resource Gen, Unit Value (training and selling slaves and professors), TRAPs, Invest Create.
- **Costs:** Area Size, Turn Gen, Barracks, Money Printer, Research, Training, Energy, Turn Storage, Factory.
- **Productivity:** how your productivity is made (worker penalty × sick part × √(happiness ÷ 100)) next to the game's number, with what-ifs you can feed into Credit Gen and Resource Gen. Also sickness per tick.
- **Best Spend:** splits your capital between Areas, the Tick Generator and income research wherever it adds the most credits a day, with payback, and compares it with the Income Facility.
- **Value Optimizer:** the best use of every turn across all your planets (printing, resources, selling units), including saving turns for print days. With **Use a card**, it names the one card to have active (only one can be) and what it adds a day.
- **Formula Finder:** open a facility's upgrade popup at a few amounts and SharkBot works out its cost formulas, and its effect and maintenance per level. **Known formulas** lists every formula found so far and what's still unknown.
- **Attack** and **Assassination** simulators.
- Every result shows its formula with your own numbers, where each input came from, and how old the data is. Hover **ⓘ** on any input for help. Your best Hero card is used automatically. Search your cards by type or effect.

**Passive income**
Free, no-effort income you can switch on: empty training slots with no professors, mines or the Blast Furnace below 100%, Food Factories switched off. Ranked by credits per day.

**TRAP tracker**
For investments you run: open an investment's Info, Top Holders and Trades tabs and its Earning report, and SharkBot keeps its earnings per day (interest minus each tax), holder changes over time and a log of every buy and sell. Saved on your computer only.

**Statements**
Net Worth tracker with daily history (and import from your own spreadsheet), plus Income, Cash Flow and Stockholder statements.

## Your data

- Everything SharkBot reads is saved **in your browser**, encrypted with your password.
- **Your game data is never sent unless you click Send** and confirm; you see exactly what goes first. You can choose **Don't share** for good.
- Automatic checks send only your game name, a random install code, the SharkBot version and whether it runs in Tampermonkey or Chrome, to check your access and updates.
- ⚙ Settings → Backup & restore: **Download my data**, **Import data**, and **Delete what I've shared**.
- Full details: [Privacy policy](PRIVACY.md).

## Updating

SharkBot checks for updates when you open a game page and every 15 minutes. When one is out, a bar says so (or a dot on the shark logo). Your data is kept.

- **Chrome extension:** Chrome updates it by itself. To get it sooner, click **Update** in the bar, then **refresh the game page (F5)**. If the store doesn't have it yet, the bar says so.
- **Tampermonkey:** click **Update**, click **Update** on Tampermonkey's page, then **refresh the game page (F5)**.

- A new **x.y.0** version is strongly recommended (amber bar).
- A new **x.0.0** version is required: SharkBot stays locked until you update.

If SharkBot ever freezes the page, switch it off (in `chrome://extensions` or Tampermonkey), update, switch it back on and refresh.

## Problems

- **General → Debug** shows what the last scan saw; **⧉ Copy** copies it.
- **⏱ Copy lag report** records 30 seconds of play if the game feels slow. Send either to Sharky.

## Version numbers

**public release . feature . fix**: 4.2.56 is the fourth public release, with two feature updates and fifty-six fixes since.
