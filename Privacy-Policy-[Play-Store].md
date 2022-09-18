## Privacy Policy

This is the privacy policy for version of [Harmonoid](https://github.com/harmonoid/harmonoid) available on the [Google Play Store](https://play.google.com/store/apps/details?id=com.alexmercerind.harmonoid&hl=en&gl=US).

## User Data Collection

[Harmonoid](https://github.com/harmonoid/harmonoid) does not collect or retain any user data.
There is no such implementation inside project's source code that can be used to identify or track a particular user.

## Device Permissions

### Storage

- [Harmonoid](https://github.com/harmonoid/harmonoid) requires access to the user's device storage for building music library & displaying available music in group of albums, artists, genres & tracks.
- This includes an indexing process, which involves searching for music & audio files throughout the directories selected by the user. By default, [Harmonoid](https://github.com/harmonoid/harmonoid) only looks for music on your local storage.
- On Android 10 or higher, [Harmonoid](https://github.com/harmonoid/harmonoid) can only access music files on your device, due to restrictions by Google Play & stricter Android permissions system. Below Android 10, Harmonoid can technically access/index any file on your storage. This however, does not indicate that Harmonoid will attempt to read/change/delete any given file on your file system. [Harmonoid](https://github.com/harmonoid/harmonoid) will still only just index music & audio files.
- No files are modified or deleted from user's storage, unless user explicitly performs a delete operation within application's UI.
- The user can specific multiple directories where application looks for music. In this way, selected folders can be avoided from ever being read/traversed.
- Optionally, users may give persistent permissions to a directory on their storage, which will give [Harmonoid](https://github.com/harmonoid/harmonoid) ability to read `.LRC` files having same name as music file & optionally load fallback album arts _e.g._ `cover.jpg`, `Folder.jpg` etc.
- Application saves it's cache inside a private directory named `.Harmonoid` inside it's local directory.
  - Generally speaking, this cache directory may be located at `/storage/emulated/0/Android/data/com.alexmercerind.harmonoid/files`.
  - This includes:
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

### Notifications

- App may require notification permission on Android 13 or higher for displaying synced lyrics in them.

## Contact

Feel free to mail me at <alexmercerind@gmail.com> or have a conversation at [Discord](https://discord.gg/2Rc3edFWd8).

## Changes to Our Privacy Policy

This privacy policy may be changed in future, as felt necessary. You are free to review these before any version updates.

<hr>

This privacy policy was last modified on September 09, 2022.