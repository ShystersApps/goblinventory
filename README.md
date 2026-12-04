# Goblinventory (beta)

**A goblin quartermaster for your movie and TV library.** Goblinventory files new downloads into a tidy library, fetches posters and details, and shows your collection as a hoard: rooms for movies and shows, item rarity, tooltips with the real file stats, and custom rooms that fill themselves.

> This is a **free test build** for friends and family. It works, but it is still a beta: expect rough edges, and tell us what breaks.

![Goblinventory Home: the hoard, its rooms and new arrivals](docs/screenshot-home.png)

![The Movies room](docs/screenshot-movies.png)

*Screenshots use a demo library with placeholder art and made-up drives.*

## Download

**[Download the newest beta](https://github.com/ShystersApps/goblinventory/releases)**: open the top release and pick `Goblinventory-Setup-<version>.exe` (about 116 MB). The `Goblinventory-Update-...` file is for the built-in updater; you don't need it.

- Windows 10 or 11, 64-bit.
- Installs for your Windows account only. No admin rights needed.
- Each release lists the file's SHA-256 checksum if you want to check the download.

## Installing

![The Goblinventory installer](docs/installer-options.png)

1. Run `Goblinventory-Setup-<version>.exe`.
2. Windows will probably say **"Windows protected your PC"**. The installer is not code-signed yet (signing costs money; it will come before a paid release). Click **More info**, then **Run anyway**.
3. The installer opens on a small dark stage with Grubbin the goblin. Click **NEXT**.
4. **Options** (you can change the last two later in Goblinventory's Settings > Desktop app):

   | Option | Default | What it does |
   |---|---|---|
   | Desktop shortcut | on | An icon on your desktop. |
   | Start Menu shortcut | on | Find it by typing Goblinventory in Start. |
   | Start with Windows | off | Opens quietly in the tray when you sign in, so downloads keep getting filed. |
   | Close to tray | on | The X hides the window; quit from the tray icon. |

5. Click **INSTALL**. Grubbin carries crates onto the shelves while the files really copy; the plain status line underneath always says what is actually happening.
6. The checklist only ticks what it found on disk. Then **OPEN GOBLINVENTORY**.

### Already using MediaShelf?

Goblinventory is MediaShelf's successor. The first time Goblinventory starts, it **copies** your MediaShelf settings, index and history into its own folder (`%APPDATA%\Goblinventory`). MediaShelf is left exactly as it was. Close MediaShelf before using Goblinventory, so the two don't both watch your downloads folder.

## Updating

From beta.8 on, Goblinventory checks for new versions by itself. When one is out, the goblin tells you ("The goblin found a new crate"), and nothing installs until you click **Update now** and then **Restart**. You can change this, or check by hand, in **Settings > Updates**.

Running the newer `Goblinventory-Setup` installer over the old one works too. Either way it updates in place and keeps your library and settings.

## Uninstalling

Windows **Settings > Apps > Installed apps > Goblinventory (beta) > Uninstall**. This removes the app, its shortcuts and its start-with-Windows entry. Your media files, library and settings (`%APPDATA%\Goblinventory`) are kept.

## Testing and feedback

See **[TESTING.md](TESTING.md)**: what to try, and how to send a useful bug report.

- Bugs and ideas: [open an issue](https://github.com/ShystersApps/goblinventory/issues/new/choose)
- Chat: [ShysApps Discord](https://discord.gg/5e5CUZZHk)
- Email: shysapps.bridge@gmail.com

## Privacy

No accounts, no ads, no tracking, no telemetry. Details: **[PRIVACY.md](PRIVACY.md)**.

## Versions

Every beta and what changed: **[CHANGELOG.md](CHANGELOG.md)**.

## Credits and license

Made by ShysApps (Bry Shy). Free to use for testing; see **[LICENSE.md](LICENSE.md)**. Open-source parts and data sources: **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**.

Goblinventory is free. If it helps tame your hoard, you can [buy the goblins a coffee](https://buymeacoffee.com/shysapps). Totally optional.

This product uses the TMDB API but is not endorsed or certified by TMDB. TV data from TVmaze (CC BY-SA).
