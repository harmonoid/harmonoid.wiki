# Minimal Guide

![](https://github.com/harmonoid/harmonoid/raw/assets/harmonoid_W8Oi1qPZ0O.webp?raw=true)

## Indexing Your Music

By default, application just looks for music in your default "Music" folder.

To show music from other directories inside Harmonoid, you can go to the settings & click "ADD NEW FOLDER". This will show a new window, where you can select a folder where all your music is stored. After selecting the folder, your music collection inside the application will start building.

![harmonoid_CFDvBAW6Hg](https://user-images.githubusercontent.com/28951144/179371719-06af0484-5d96-434f-9080-d5a4b2413ff1.png)

_Settings page showing the "Collection" section for adding/removing local music directories._

Your music will be categorized into albums, artists etc. & you'll be able to freely browse music album-wise or artist-wise etc. while being able to sort it alphabetically or year-wise etc.

**You can still browse/play your music while it is being indexed.**

Next time when you start the app, your music collection will be retrieved from the cache instantly & you won't have to wait.

To remove a folder from your music collection, just click on "REMOVE" next to the folder you might wanna remove in the settings page.

## Refresh Your Music

There are two terms used inside the app:

- **REFRESH** : A simple action that searches for new songs that you added or deleted from your folders & quickly updates the cache.
- **REINDEX** : A more CPU-intensive action that takes every single song one-by-one and arranges it to build your music library from scratch. This is done when the app starts for the first time.

<br></br>

![harmonoid_mDoPLpQ5rd](https://user-images.githubusercontent.com/28951144/179371799-a765d29f-60a8-41d2-ad66-2692dd4661f8.png)

_The refresh button._

Just tap the circular refresh button in bottom-right of the application, it'll look for new files & remove the deleted ones from your library.

If you wish to completely re-build your music library (from scratch), go to Settings & press "REINDEX" under "Collection" section.

## Managing Playback Queue

By default, the app will attempt to play the song that you click on, while adding songs after it to the queue. To add more songs to the queue, simply right click on the new song & click "Add to now playing".

You can also configure to automatically play other songs from your collection when the queue is finished from the settings. This option is present with the name "Start playing other music from collection after queue completion".

_"Add to now playing" option in the context menu._

![harmonoid_D9ludt90ri](https://user-images.githubusercontent.com/28951144/179371852-6877c65a-1e73-4f54-b637-c0023e099a12.png)

_Clicking the album art on "now playing bar" leads to the "now playing screen._

![msedge_zSQpA1y0E1](https://user-images.githubusercontent.com/28951144/179371903-91fb62fe-c043-4d5b-b4ea-e6cdf240cb39.png)

_The "now playing screen" showing the playback queue._

![harmonoid_AbfZTxRzeK](https://user-images.githubusercontent.com/28951144/179371946-5817bbb7-eccf-4dbf-b50b-014b43746e44.png)

## Creating A Playlist

_A screenshot showing various existing playlists & a new playlist being created._

![harmonoid_wJ1hP45f4e](https://user-images.githubusercontent.com/28951144/179372267-b9540732-23d9-4177-8439-a2963d06f204.png)

To create a new playlist, you need to go the the "PLAYLISTS" tab & click "CREATE NEW PLAYLIST". This will ask you a name for your new shiny playlist. After its creation, you can click on your favorite song to add it to the required playlist. This can help you greatly organize your music collection.

You can add both local music & music from online URLs to these playlists.

## Changing Audio Pitch Or Speed

Click on bottom-right button to reveal the "Control Panel".

_Image showing the control panel._

![](https://user-images.githubusercontent.com/28951144/173228896-9a14aa06-7d65-43f2-977e-824b65eb14de.png)

NOTE: Clicking on the icons resets the slider to default value.

## Playing Songs From YouTube Music

Please see [complete guide](https://github.com/harmonoid/harmonoid/wiki/YouTube-Music-Support) for more details about YouTube Music support.

Click on the "earth icon" in top-right of the application, select "YT Music".
Currently, YouTube Music support works _well_ in terms of performance & features.

Right now, you can:

- Play songs.
- Play songs from URL.
- Search for songs, videos, albums, artists & playlists.
- Browse albums, artists & playlists.
- Get recommendations.
- Get suggestions.
- Save to playlists (still streamed over the internet).

## Importing a YouTube Music Playlist

Go to the "PLAYLISTS" tab & click on "IMPORT FROM YT MUSIC". Paste your link & hit enter. Your playlist will be saved locally.

Thing to note here is that the media present in the playlist will be streamed over the internet & won't be downloaded.

## Playing From File Explorer

You can play music directly from File Explorer, if you installed Harmonoid using the setup installer or from Microsoft Store.

You can also right click a folder to "Add to Harmonoid's Playlist".

The application's window is single instance on both Windows & Linux.

## Viewing A YouTube Music Song On Website

If you're playing a song from YouTube Music & want to hear it on website instead, you can simply click on the "Open in browser" icon in the Now Playing Bar (at the bottom of the screen) or same button from the Now Playing Screen.

_Two handy buttons for quickly copying & sharing links to your favorite song._

![Screenshot 2022-07-17 024454](https://user-images.githubusercontent.com/28951144/179372112-99b42064-c616-4e6f-bed7-2dd87973d23f.png)


## Playing Online URL

![harmonoid_9MlsgypI7O](https://user-images.githubusercontent.com/28951144/179372209-24302e85-929d-49b8-8f4e-89e0fb970a14.png)

Click on the "earth icon" in top-right of the application, select "Play URL".

## Troubleshoot

If you encounter some problem like you're unable to start the app or see an error screen, you can try to delete the `.Harmonoid` folder in your home directory.

WARNING: This will also delete your music indexing cache & playlists. Good decision can be to report us at our Discord.

## Hacking

If you wish to really configure properties of the app which are not available in the UI yet, you may edit the `.JSON` files in `~/.Harmonoid` directory.

## Keyboard Shortcuts

- <kbd>Space</kbd>: Play or pause.
- <kbd>Alt</kbd> + <kbd>N</kbd>: Next song.
- <kbd>Alt</kbd> + <kbd>B</kbd>: Previous song.
- <kbd>Alt</kbd> + <kbd>M</kbd>: mute or un-mute.
- <kbd>Alt</kbd> + <kbd>V</kbd>: Volume increase.
- <kbd>Alt</kbd> + <kbd>C</kbd>: Volume decrease.
- <kbd>Alt</kbd> + <kbd>X</kbd>: Seek forwards.
- <kbd>Alt</kbd> + <kbd>Z</kbd>: Seek backwards.

## End Notes

**A LOT** of features, settings & tweaks available within the application are NOT documented here. Discover more inside the app & feel free to improve this page.

