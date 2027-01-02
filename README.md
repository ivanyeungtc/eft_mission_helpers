# Stash Scout

A companion page for Escape from Tarkov. It looks at the game window you share, works out what is on screen, and shows what your items are worth, where your quests are and when to head for the exit.

**Open it: https://ivanyeungtc.github.io/eft_mission_helpers/** (Chrome or Edge on the PC you play on)

![In raid page with the map, your position, quest stops and exits](docs/in-raid.png)

## Start

1. Run Tarkov in borderless mode, with the game in English and a 16:9 screen.
2. Open the page and press **Start**. Share the Tarkov **window**, not the whole screen.
3. Connect two folders when asked. Both are optional:
   - **Screenshots** (normally `Documents\Escape from Tarkov\Screenshots`), for your position.
   - **Logs** (in the game folder), for your quests and the current map.

## Features

### In raid
- **Map with your position.** Updates each time you press the game's screenshot key.
- **Floors.** Inside a building the map switches to the level you are on. Woods, Lighthouse, The Labyrinth and Terminal have no floor plans.
- **Quest and story stops.** Accepted quests are numbered in a sensible order from where you stand, one number per quest, with 2.1, 2.2 for its steps. Optional steps are left out.
- **Pick something up first.** Quests that need an item from another map are kept apart until you have it.
- **Photos of the place.** Within 80 m of a quest step, in-game photos from the wiki open by themselves. The *Pictures* button opens them any time.
- **Exits.** Open the exit list in the game (double-press O) and only your exits for this raid stay on the map. Co-op exits are hidden.
- **Raid time.** Press O once and the page keeps counting down.
- **When to leave.** Works out when to go, from the time left, your position and the closest usable exit, with an optional sound. Pace and spare minutes can be changed.
- **High value loot, possible bosses and locked doors** as map layers. Bosses are known spawn places with their chance, not live positions.
- **Keep on top**, on the corner of the map. A small window with the map, time and loot that stays over other windows.

### Loot
- Shows the value of everything in the container you are searching, best first, with the better of flea market and trader price.
- Compares it with your backpack and says what to swap out.
- Opens by itself only in a raid, never while you are in your stash.
- Marks items you need for quests, the hideout, crafts or Kappa.
- Optional chime when something valuable comes into view.

### Stash
- Scroll through your stash once and it is remembered. Open a case once and its contents are added. Sold items drop out.
- The numbers come from the scan. Nothing to count by hand.
- Items are shown as picture tiles, grouped by who buys them or why you need them. Click one for details and where it lies.
- Items marked for the hideout, with the bright frame, are recognised too.
- Says what to keep, what to sell and where. Storage cases are never marked for sale.

### Planning
- **Next raid** picks the map where your quests overlap most and lists what to pack, such as markers and jammers.
- **Quests**, separated by trader, with search, filters and wiki links.
- **Story** chapters with their current objectives.
- **Hideout**: station levels and what each upgrade needs.
- **Crafts**: pictures of every item, the cheapest place to buy each part (flea market or trader), what the parts cost, what the result sells for after the flea fee, and the profit. Search, and sort by every column.
- **Kappa and Lightkeeper** (on the Quests page): which Collector items are still missing and where the ones you have lie, which quests Collector still needs, and every quest on the way to Lightkeeper and from him.

### Filled in by itself
- Mode and side from the Gear screen, level from the Overall screen.
- Accepted and finished quests from the game's logs.
- Sub-tasks when you open a quest on the Tasks tab, or when the game shows "Subtask completed". Each automatic tick from that message can be undone.
- Story progress when a chapter is open on the Story tab.
- Hideout levels when you open the hideout in the game and scroll along its bottom bar once.
- The page changes to *Stash* or *In raid* as you play. This can be switched off in Setup.

### Play with friends
- Up to four friends see each other's position and can mark enemies by hand. You swap a code; the pages then talk to each other directly, and use Google's and Cloudflare's public address lookup only to find each other.

### Setup
- Prices from tarkov.dev, or from tarkov-market.com with your own Pro key.
- Delete raid screenshots after each raid. Off unless you tick it, and only for screenshots taken after that.
- Save your progress to a file and load it at another address or on another PC.

## Privacy and fair play

- It reads the picture you share and the two folders you choose. It does not read the game's memory, change game files, look at network traffic, or press keys.
- Your stash, quests and settings stay in your browser. Nothing is uploaded. With friends, your name, map, position and marks go to them.
- It asks tarkov.dev for prices, pictures and maps, tarkov-market.com if you add a key, and the wiki for quest photos.
- There is no enemy detection of any kind.
- The page uses the Barlow typefaces by The Barlow Project Authors, under the SIL Open Font License 1.1.
- This is a fan project. Battlestate Games has not approved it and is not connected to it. Use it at your own risk.

## Known limits

- Your position is as fresh as your last screenshot, never live.
- Modified weapons are usually skipped, and stack sizes are not read.
- The time to an exit uses an assumed walking speed and a straight line with some extra for detours.
- After a game patch with new items, the page needs an update before it knows them.

## Credits

- Game data, prices and maps: [tarkov.dev](https://tarkov.dev). Maps by their authors, CC BY-NC-SA.
- Quest photos and descriptions, loaded live: [Escape from Tarkov Wiki](https://escapefromtarkov.fandom.com).
- Optional prices: [tarkov-market.com](https://tarkov-market.com).
- Escape from Tarkov, its names and pictures belong to Battlestate Games. The licence in this repository covers the code only.
