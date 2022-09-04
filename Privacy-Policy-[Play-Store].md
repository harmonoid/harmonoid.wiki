## Privacy Policy

This is the privacy policy for version of [Harmonoid](https://github.com/harmonoid/harmonoid) available on the [Google Play Store](https://play.google.com/store/apps/details?id=com.alexmercerind.harmonoid&hl=en&gl=US).

## User Data Collection

[Harmonoid](https://github.com/harmonoid/harmonoid) does not collect or retain any user data. There is no such implementation inside project's source code that can be used to identify an user.

## Device Permissions

### Storage

- [Harmonoid](https://github.com/harmonoid/harmonoid) requires access to the user's device storage for building music library & displaying available music in group of albums, artists, genres & tracks.
- This includes an indexing process, which involves searching for audio files, `.LRC` files & optionally fallback album arts _e.g._ `cover.jpg`, `Folder.jpg` etc.
- No files are modified or deleted from user's storage, unless user explicitly performs a delete within application's UI.
- The user can specific multiple directories where application looks for music. In this way, selected folders can be avoided from ever being read/traversed.
- Application saves it's cache inside a folder named `.Harmonoid` at the root of local storage. This includes:
  - Cached albums, tracks, genres & artists.
  - Created playlists.
  - Extracted album arts.
  - `.LRC` files loaded.
  - Cached application settings.
  - Last application state _i.e._ volume, pitch, playlist, queue index etc.

### Network

- The only internet usage by the app is while retrieving the lyrics of currently playing track _i.e._ the audio file selected by the user for playback.
- For retrieving the lyrics, the track's title, album & artist is sent, to which the lyrics are sent back as response from [the serverless function](https://harmonoid-lyrics.vercel.app/api/lyrics).
- This cannot be used to identify/track the user, their information or any other personal data.
- If the user sets a dedicated `.LRC` file for a track, from the local storage, no query is made for fetching lyrics.

## Contact

Feel free to mail me at <alexmercerind@gmail.com> or have a conversation at [Discord](https://discord.gg/2Rc3edFWd8).

## Changes to Our Privacy Policy

This privacy policy may be changed in future, as felt necessary. You are free to review these before any version updates.

<hr>

This privacy policy was last modified on September 04, 2021.