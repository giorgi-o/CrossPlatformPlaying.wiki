Similarly to Steam, Hypixel provide a [public API](https://api.hypixel.net/), including an [endpoint](https://api.hypixel.net/#tag/Player-Data/paths/~1status/get) where you can fetch the online presence of any Minecraft account on Hypixel.

The plugin uses two endpoints in particular:
- The `/status` [endpoint](https://api.hypixel.net/#tag/Player-Data/paths/~1status/get) to fetch what gamemode and map the player is in
- The `/player` [endpoint](https://api.hypixel.net/#tag/Player-Data/paths/~1status/get) to fetch the display name and login time
