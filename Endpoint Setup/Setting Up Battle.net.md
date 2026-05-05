# Setting Up Battle.net

Requires a Blizzard developer application and a World of Warcraft character you can access with the authenticated Battle.net account.

Log in to the Blizzard developer portal and create a new client. Add your callback URL as the redirect URI. This should point to your Wuu2 instance and end in `/auth/battlenet/callback`.

Choose the region your character belongs to and the API base URL for that region:

```bash
US: https://us.api.blizzard.com
EU: https://eu.api.blizzard.com
KR: https://kr.api.blizzard.com
TW: https://tw.api.blizzard.com
CN: https://gateway.battlenet.com.cn
```

Find your realm slug and character ID. Wuu2 uses the protected character endpoint, so the Battle.net account you authorize must have access to that character.

Set the Battle.net env block as such:

```bash
BATTLENET_ENABLED=true
BATTLENET_REQUEST_URI=https://eu.api.blizzard.com
BATTLENET_CLIENT_ID=YOURCLIENTID
BATTLENET_CLIENT_SECRET=YOURCLIENTSECRET
BATTLENET_REALM=silvermoon
BATTLENET_CHARACTER=Wilderyn
BATTLENET_CHARACTER_ID=123456789
BATTLENET_REGION=eu
BATTLENET_LOCALE=en_GB
BATTLENET_REDIRECT_URI=http://localhost:8080/auth/battlenet/callback
BATTLENET_SCOPE=wow.profile
```

`BATTLENET_CHARACTER` is optional, but recommended.

Start Wuu2 and navigate to `/auth/battlenet/start`

