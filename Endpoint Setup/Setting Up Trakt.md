# Setting Up Trakt

Requires a Trakt API application.

Log in to Trakt and create an API application. You can manage these from your Trakt API apps page.

Copy the Client ID from that application.

Set the Trakt env block as such:

```bash
TRAKT_ENABLED=true
TRAKT_ID=YOURTRAKTCLIENTID
```

Start Wuu2. Trakt does not require an extra browser authorization step in the current implementation.

At the moment the Trakt integration reads a fixed history feed in code and only uses `TRAKT_ID` for the API key.
