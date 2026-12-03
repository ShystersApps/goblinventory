# Testing Goblinventory

Thanks for helping. Use it like a normal app and tell us where it confuses you or breaks. "I didn't understand this screen" is a useful report too.

## Good things to try

1. **Install it** and read the installer's plain status line. Did anything it said turn out wrong?
2. **First start:** the welcome card and the four-stop tour. Did it make sense?
3. **Settings > Metadata & keys:** add your free TMDB key (the app explains where to get one).
4. **Intake:** point it at your downloads folder and let it file a movie or an episode. Did it land in the right place with the right name and poster?
5. **Browse:** Home, the rooms, hover a poster for its item tooltip, make a custom room.
6. **Close the window:** with Close to tray on, it should keep running in the tray. Quit from the tray icon.
7. **Restart Windows** if you turned on Start with Windows: it should be in the tray, not in your face.

## Sending a bug report

[Open an issue](https://github.com/ShystersApps/goblinventory/issues/new/choose), or send it on [Discord](https://discord.gg/5e5CUZZHk) or by email (shysapps.bridge@gmail.com). Please include:

- What you did, what you expected, what happened instead.
- The version (Settings > At a glance, or the installer file name).
- A screenshot if it's about something on screen.
- The log file if it's about filing: `%APPDATA%\Goblinventory\goblinventory.log` (paste that into the File Explorer address bar). **Look it over first**: it lists file names from your downloads folder. It never contains your API keys.

## Known rough edges

- The installer and app are not code-signed yet, so Windows warns on first run ("More info" > "Run anyway").
- Windows only.
