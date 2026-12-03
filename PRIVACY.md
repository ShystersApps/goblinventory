# Privacy

Goblinventory runs on your PC. There are no accounts, ads, analytics or telemetry, and ShysApps receives nothing from the app.

**What stays on your PC**
- Settings, library index and history: `%APPDATA%\Goblinventory`.
- API keys and passwords you enter are encrypted with Windows' own protection for your user account (`secrets.dat`), never written in plain text.
- A log file (`goblinventory.log`) with file names it handled.

**What it contacts, and only when you turn it on and give it your own key where needed**
- TMDB (`api.themoviedb.org`, `image.tmdb.org`): movie and show details and posters.
- TVmaze (`api.tvmaze.com`): episode details.
- OMDb (`www.omdbapi.com`): extra ratings.
- fanart.tv (`webservice.fanart.tv`): extra artwork.
- qBittorrent on your own PC, if you set it up, to see what is still seeding.

Each data service can be switched off in Settings > Metadata & keys. What gets sent is the title or ID it is looking up, plus your key for that service.

**MediaShelf**: on first start Goblinventory copies MediaShelf's settings folder on the same PC into its own. Nothing leaves your PC.
