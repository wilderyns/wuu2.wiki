# Setting Up Apple Music

Requires an Apple Developer subscription and an active Apple Music subscription.

Log in to Apple Developer and head to Identifiers. Create a Media ID identifier, provide a description and identifier, and select MusicKit.

Now head to [Keys](https://developer.apple.com/account/resources/authkeys/list) at and create a new key. Provide a name and optional description, then select Media Services (MusicKit, ShazamKit, Apple Music Feed). Configure this and link it to the identifier created in step 1.

Create the key and download the `AuthKey_(KEYID).p8` file. This is your private key.

Add this `.p8` file to the `app/tokens` directory, or the directory specified in your env.

Set the Apple Music env block as such:

```bash
APPLEMUSIC_ENABLED=true
APPLEMUSIC_TEAM_ID=YOURTEAMID
APPLEMUSIC_KEY_ID=YOURKEYID
APPLEMUSIC_PRIVATE_KEY_PATH=tokens
```

Your Team ID can be found in your Apple Developer [Membership Card](https://developer.apple.com/account#MembershipDetailsCard).

Start Wuu2 and navigate to `/auth/applemusic/start`
