# Third-party notices

MediaShelf / Goblinventory is built on free and open-source software and free data services.

## Software shipped in the desktop app
- **Electron** (MIT License). Its licence ships as `LICENSE.electron.txt` in the installed app folder.
- **Chromium** and its components (BSD-style and other licences). Full notices ship as `LICENSES.chromium.html` in the installed app folder.
- **Node.js** runtime inside Electron (MIT License), included in the notices above.

The app has no other runtime npm dependencies. Build tools (electron-builder, NSIS) are not shipped.

## Optional tools the app can use if you have them installed
ffmpeg/ffprobe, VLC, 7-Zip and qBittorrent are separate programs you install yourself; they are not bundled.

## Data services (each can be switched off in Settings → Metadata & keys)
- **TMDB**: This product uses the TMDB API but is not endorsed or certified by TMDB. https://www.themoviedb.org/
- **TVmaze**: TV information from TVmaze, licensed CC BY-SA. https://www.tvmaze.com/
- **OMDb**: ratings from the OMDb API (your own key). https://www.omdbapi.com/
- **fanart.tv**: artwork from fanart.tv (your own key). https://fanart.tv/

## Original artwork
The goblin character, the goblin-head app icon (`assets/goblinventory.ico`) and all UI art are original, drawn as SVG code in `public/hoard/kit.js`. See `../Docs/GOBLINVENTORY_ICON_RECORD.md`.
