# Changelog

All Goblinventory test builds, newest first. Dates are 2026. beta.8 was the first published here; earlier ones were private test builds.

## 0.1.0-beta.9 (3 Dec)

- **Plugins room:** a new room on the shelves.
- **Card Inspector:** Examine lifts a Hoard Card into a big centred view.

## 0.1.0-beta.8 (3 Dec): first public test build

- **Built-in updates:** Goblinventory checks GitHub for new versions. The goblin tells you when there is one ("The goblin found a new crate"), with **Update now**, **Later** and **What changed?**. Nothing installs until you click; then **Restart** finishes it. Settings > Updates: check automatically, download in the background, install when closing (off), Beta or Stable channel, and Check now.

## 0.1.0-beta.7 (3 Dec)

- **Tray and start-up:** a tray icon (Open / Quit). With "Close to tray" on (the default) the X hides the window instead of quitting. "Start with Windows" opens Goblinventory quietly in the tray when you sign in. Both are in Settings > Desktop app.
- **New installer:** the ShysApps installer stage. Grubbin walks in with a crate and fills the shelves as files really copy, with a plain status line underneath, an options page (shortcuts, start with Windows, close to tray), a checklist that only ticks what it found on disk, and a purple gem that does nothing.
- The uninstaller also removes the start-with-Windows entry (but not when an update replaces the old version).

## 0.1.0-beta.6

- **Quick start:** a welcome card on first visit with "Show me around" (a four-stop tour: rooms, Intake, search, Settings) or "I'll explore myself". Replay it from Settings or Help.

## 0.1.0-beta.5

- **Own settings folder:** Goblinventory keeps its data in `%APPDATA%\Goblinventory` and its own server port, instead of sharing MediaShelf's. On first start it copies your MediaShelf settings, index and history over once (never overwrites; MediaShelf untouched) and tells you. If MediaShelf is open, it asks you to close it so downloads aren't filed twice.
- **Custom rooms:** a "New room" tile builds rooms from rules (genre, quality, watched, rating, decade, text); they fill themselves.
- Friendlier Settings, a soft rarity glow on tooltips (off with reduced motion), and the desk.

## 0.1.0-beta.4

- **Fix:** Intake no longer treats program code files (`.ts` TypeScript files and anything in code folders) as videos.
- The installer got its ShysApps look: goblin art on the setup pages, plain text beside every fun line.

## 0.1.0-beta.3

- Rarity-coloured borders on item tooltips; the private room is shown as "The Stash".
- Each data service (TMDB, TVmaze, OMDb, fanart.tv) can be switched off in Settings > Metadata & keys; credits and third-party notices added.
- New goblin-head app icon.

## 0.1.0-beta.2

- **Fix:** subtitles in less common languages were saved as anonymous `.2.srt` files; about 60 more languages are now recognised, and words in a movie's title are no longer mistaken for a language.
- Item tooltips show "sockets": subtitle languages and audio format.

## 0.1.0-beta.1

- First Goblinventory desktop build: a new face on the MediaShelf library, installed beside MediaShelf.
- Item rarity worked out from real data (Normal, Magic, Rare, Unique, Set, Unidentified) and item tooltips with the real file stats.
