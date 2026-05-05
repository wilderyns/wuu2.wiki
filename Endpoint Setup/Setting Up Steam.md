# Setting Up Steam

Requires a Steam account, a public profile, and a Steam Web API key.

Log in to Steam and generate a Web API key at https://steamcommunity.com/dev/apikey

Steam asks for a domain name when creating the key. If you do not have one, use `localhost`. Using a real domain name does not impact you testing wuu2 locally.

Find your SteamID64. The app expects the numeric Steam ID, not your profile vanity URL. This can be found by inspecting the page source of your profile or using a website like [Find Steam ID](https://findsteamid.com/).

Set the Steam env block as such:

```bash
STEAM_ENABLED=true
STEAM_WEBAPI_KEY=YOURSTEAMWEBAPIKEY
STEAM_ID=76561198000000000
```

Start Wuu2. Steam does not require an extra browser authorization step.
