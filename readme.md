# VDH Media Center

**VDH Media Center** is a screen-reader-friendly media application built with AutoIt v3 by **VDH Productions**. Search and play YouTube and SoundCloud, download audio and video, listen to radio and podcasts, and play your local audio files.

## Table of Contents

- [Getting Started](#getting-started)
- [Main Features](#main-features)
- [Using the App](#using-the-app)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Settings](#settings)
- [Troubleshooting](#troubleshooting)
- [For Developers](#for-developers)
- [License & Credits](#license--credits)
- [Contact](#contact)

## Getting Started

### Requirements

- **Windows 10 or 11** (recommended).
- **[AutoIt v3](https://www.autoitscript.com/site/autoit/downloads/)**, 32-bit or 64-bit. The script loads the matching VLC and NVDA libraries automatically.
- Other libraries and helper tools are already in `lib/`.

### Run

1. Clone or download this repository.
2. Keep the folder structure unchanged.
3. Double-click `VDHMediaCenter.au3`, or run `AutoIt3.exe VDHMediaCenter.au3` (64-bit: `AutoIt3_x64.exe VDHMediaCenter.au3`).

> [!NOTE]
> **No need to disable your antivirus:** Because you are running the `.au3` source script directly through the official AutoIt interpreter instead of a compiled `.exe` binary, you do **not** need to turn off your antivirus software.

### YouTube Components

YouTube features need `yt-dlp` and `deno`, stored in `%APPDATA%\VDHMediaCenter\YouTube components` so they survive software updates.

1. If either is missing at startup, the app asks whether to download them. Press **Yes** to download now, or **No** to do it later with **Help > Download YouTube Components**.
2. When the download finishes, the app asks to restart. Press **Yes** to restart now.

To update them, use **Help > Updates > Check YouTube components updates** (`Ctrl+Shift+Y`).

## Main Features

Main window shortcuts can be changed in **Settings > Shortcuts**.

| Shortcut | Feature | What it does |
| :--- | :--- | :--- |
| `Alt+P` | Play Video or Music Link | Play a YouTube or SoundCloud link, in the app or in your browser. |
| `Alt+L` | Play a Direct Link | Play a stream link from YouTube or another supported site. |
| `Alt+D` | Download from Link | Download audio or video from YouTube, Facebook, TikTok, Instagram, SoundCloud and others. |
| `Alt+S` | Search Videos and Music | Search YouTube or SoundCloud. |
| `Alt+F` | Favorites | Your saved videos. |
| `Alt+M` | Saved Bookmarks | Positions saved with `B`. |
| `Alt+C` | Your Collections | Your own video collections. |
| `Alt+W` | Watch History | Videos you have watched. |
| `Alt+Q` | Play Queue | Tracks waiting to play. |
| `Alt+Z` | Download Queue | Tracks waiting to download. |
| `Alt+U` | Listen to Audio File | Play a file or a folder from your computer. |
| `Alt+E` | Recent Files | Recently played local files. |
| `Alt+O` | Recent Folders | Recently played folders. |
| `Alt+R` | Radio Player | Radio stations worldwide, with recording. |
| `Alt+V` | Favorite Stations | Your saved stations. |
| `Alt+K` | Podcasts | Search, subscribe and listen. |
| `Alt+Y` | YouTube Subscriptions | Follow channels and see new videos. |
| `Ctrl+Shift+S` | Settings | All preferences. |
| `F1` | Readme | In-app instructions. |
| `F2` | View changelog | What is new in this version. |
| `Ctrl+W` | Exit | Close the application (also `Alt+F4`). |

The **Help** menu (press `Alt`) also has About, Visit Website, Readme, Contact, Download YouTube Components, Updates, changelog, Contribute and Send feedback.

## Using the App

### Search

- In the Search window, **Source** selects **YouTube** (default) or **SoundCloud**. **Filter** applies to YouTube only.
- Search filters (one at a time):
  - **No Filter:** normal YouTube search.
  - **Video / Shorts / Channels / Playlist / Movies:** only that kind of result. Shorts also adds the word "shorts" to the keyword.
  - **Live streams:** only videos broadcasting live now (formerly "lives").
  - **Today / This Week / This Month / This Year:** videos uploaded in that period, in YouTube's order.
  - **Under 4 minutes / 4 - 20 minutes / Over 20 minutes:** videos of that length, checked again by the application. Live streams are left out.
  - **4K / HD:** videos available in 4K, or in HD.
  - **Subtitles:** videos with subtitles or captions.
  - **Creative Commons:** videos published under a Creative Commons licence.
  - **Location:** videos that have a location attached. It does not mean videos near you.
  - **Most recent:** collects videos from today, this week and this year and lists the newest first (replaces "upload date"). Dates are approximate, one batch only.
  - **Most viewed:** asks YouTube to favour popular videos.
  - **Rating:** YouTube removed sorting by rating in 2026, so this may give normal results.
- Browse results with the arrow keys and press `Enter` to open the options.
- **Search History** (`Alt+H`): `Enter` searches again, `Delete` removes, `Esc` closes.

### Faster replay

The stream link of a YouTube or SoundCloud item is saved in stream_cache.dat in %APPDATA%\VDHMediaCenter\cache. Playing it again starts without fetching the link, until the link expires or stops working (usually a few hours for YouTube). A link is saved only after it has played for 3 seconds; if loading or playback fails, nothing is saved. Live streams are not saved. The file holds links only, not audio or video; you can delete it at any time.

### Downloading

- Formats: MP4, WebM, MP3, WAV, M4A, OGG. A playlist link downloads the whole playlist, which takes longer.
- **Split into chapters** also saves one file per chapter. It is available for links, search results, all favorites and collections. Videos without chapters give only the normal file.

### Favorites, Collections and Bookmarks

- **Favorites:** download all (`Alt+D`), export (`Alt+X`) or import (`Alt+I`). Importing adds only videos you do not have.
- **Collections:** can be exported and imported. Importing always creates a new collection.
- **Bookmarks:** press `B` while playing. In the list, `Enter` plays, `F2` edits the note and `Delete` removes.

### Play Queue

Shows tracks waiting to play. Add tracks from a list's context menu (**Add to queue**) or the player's **Options** menu. Tracks play in order and are removed when started; once empty, playback returns to the previous list.
  - In the Queue window: `Alt+Up` / `Alt+Down` reorders items, `Enter` plays (`Ctrl+Enter` plays as audio), `Applications` key or `Shift+F10` opens the context menu (with **Remove from queue**), plus **Clear all queue** and **Close** buttons.

### Local Files and Radio

- **Recent Files** and **Recent Folders**: press `Enter` to continue (files resume if Resume is enabled).
- **Radio:** browse by country or language, or search by name. It reconnects automatically if the connection drops; `Alt+G` changes country or language.

### Podcasts

Open **Podcasts** from the main window (`Alt+K`):

- **Search box**: Type a podcast name and press `Enter` to search the Apple podcast directory, or paste an RSS feed URL to open it directly.
- **Search**: Press `Enter` on a podcast to list its episodes (newest first), then press `Enter` on an episode to play.
- **My subscriptions**: Lists podcasts you follow. `Enter` opens a podcast, `Delete` unsubscribes, and **Check for new episodes** counts new episodes per podcast.
- **New episodes**: Lists episodes published since you last opened each followed podcast (`Enter` plays one).

#### Episode List Shortcuts

- `Enter`: Play episode
- `Ctrl+D`: Subscribe or unsubscribe
- `Ctrl+M`: Mark episode as played or not played
- `Ctrl+K`: Copy episode link
- `Ctrl+I`: Show notes
- `Esc`: Close

Episodes use the standard player (speed, seek, Go to time, Sleep Timer, chapters, bookmarks, selection repeat, voice enhancement). `Shift+N` / `Shift+B` play the next/previous episode, and `N` toggles auto-play of the next episode. Each episode remembers its playback position and shows `New`, `Listened to (time)`, or `Played`.

### YouTube Subscriptions

Open **YouTube Subscriptions** from the main window (`Alt+Y`):

- **Subscribe**: Press `Ctrl+D` in a channel's video list, choose **Subscribe to channel** in a video's context menu (search results, history, favorites, collections), or use **Options > Subscribe to Channel** in the player.
- **Browse channel**: Press `Enter` on a channel to view its latest 100 videos (videos published since your last visit are marked `New`). Press `Enter` to play or `Ctrl+Enter` to play as audio.
- **Unsubscribe**: Press `Delete`.
- **Check for new videos**: Counts new videos across followed channels.
- **New videos**: Lists new videos from all followed channels (`Enter` plays, `Ctrl+Enter` plays as audio). Once viewed, they are no longer marked new.

### New Content Notifications

When a followed podcast or YouTube channel publishes new content, the app plays `sounds/new_content.wav` and opens a notification dialog:

- **Watch new video**: Focused by default when new YouTube videos are found; pressing `Enter` marks them as seen and starts playing the new video immediately in video mode (not play as audio).
- **Open new episodes**: Opens the new podcast episodes list when new podcast episodes are available.
- **Close** (or `Esc`): Closes the dialog.
- If **Check subscriptions for new content on startup** is enabled (**Settings > General**, on by default), the app checks quietly at startup and stays silent if nothing is new.
- If disabled, check manually via **Check for new episodes** / **Check for new videos**.
- The same new items are announced only once.

### Chapters

When a video, podcast episode, or local file has chapters:

- `Page Down`: Jump to next chapter.
- `Page Up`: Jump to the start of the current chapter (press again within 3 seconds to go to the previous chapter).
- `H`: Open the chapters list (`Enter` jumps to the selected chapter).
- Enable **Announce the chapter title when a new chapter starts** in **Settings > Player** to have your screen reader announce each chapter automatically.

Chapter sources:
- **YouTube & other sites**: Loaded via `yt-dlp` a few seconds after playback starts.
- **Local audio/video files**: Read via `ffmpeg`.
- **Podcasts**: Read from the feed's chapters file or timestamp lines (e.g., `12:30 Title`) in show notes (minimum 3 entries).

### Voice Enhancement

Improves speech clarity using a compressor and a speech-range equalizer (the equalizer part applies only when the main Equalizer in Settings is `Off`).

- Switch between **Off**, **Light**, and **Strong** in **Settings > Player > Voice enhancement** or press `Ctrl+Shift+V` while playing (also applies to Radio from the next station).

### Player Options Menu

Accessible via `Alt+O` in the player:

- **Play** / **Play as audio**
- **Navigate to the channel**: Submenu with **Open in app** (browse the channel's videos inside VDH Media Center) and **Open in browser**.
- **Download**: Choose format, bitrate, custom output filename composition (**No numbering**, **No numbering and create subdirectory**, **Numbering**, **Numbering and create subdirectory**), and optionally **Split into chapters**.
- **Copy link**: Opens a dialog to choose the standard link (`youtube.com/watch?v=...`) or short link (`youtu.be/...`). SoundCloud links, playlists, and channels copy immediately without a dialog. (Shortcuts: `Ctrl+K` copies standard link, `Ctrl+Shift+K` copies short link immediately.)
- **Add to queue** / **Play queue** / **Add to download queue**
- **Open in Browser**
- **Add to Favorite**
- **Video description**: Read or export to `.txt` or `.html`.
- **Video comments**: Read, copy, or export comments.
- **Go to time**: Jump to a specific timestamp.
- **Sleep Timer**: Schedule playback/app stop with optional volume fade-out duration (also available in Radio Player via `Alt+T`).
- **Add to collection** (or **Remove from Collection** if already added)
- **Subscribe to Channel**
- **Chapters**: Open the chapter list.
- **Video Transcript**: View text-only or with timestamps.
- **View lyrics**
- **Share**: Share via **Telegram** or **Facebook** (with standard/short link choice for YouTube videos).

## Keyboard Shortcuts

### Player Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `Up` / `Down` | Increase / Decrease volume |
| `Left` / `Right` | Rewind / Fast forward |
| `Alt+Left` / `Alt+Right` | Rewind / Fast forward 1 minute |
| `Home` / `End` | Jump to beginning / end of video |
| `1` – `9` | Jump to 10% – 90% of video duration |
| `-` / `=` | Decrease / Increase seek step (seconds) |
| `S` / `D` / `F` | Slower / Normal speed / Faster |
| `Ctrl+Left` / `Ctrl+Right` | Pan audio left / right |
| `Ctrl+E` | Open Equalizer |
| `Ctrl+Shift+V` / `Ctrl+Alt+V` | Voice Enhancement: next / previous level |
| `Ctrl+Shift+E` / `Ctrl+Alt+E` | Equalizer: next / previous preset |
| `Ctrl+G` | Go to time (player interface only) |
| `P` | Announce percentage of video |
| `Ctrl+T` | Read elapsed time |
| `Ctrl+R` | Read remaining time |
| `Ctrl+Shift+T` | Read total duration |
| `R` | Toggle Repeat |
| `N` | Toggle Auto Next (recommended videos / next episode) |
| `Shift+N` / `Shift+B` | Next / Previous video (or episode) |
| `[` / `]` | Mark selection start / end |
| `L` | Toggle repeat for the `[` – `]` selection |
| `Ctrl+S` | Save selection as |
| `B` | Save bookmark at current position |
| `Page Up` / `Page Down` | Previous / Next chapter |
| `H` | List of chapters (`Enter` to jump) |
| `C` | Copy track title to clipboard |
| `Ctrl+K` | Copy standard link (`youtube.com/watch?v=...`) immediately |
| `Ctrl+Shift+K` | Copy short link (`youtu.be/...`) immediately |
| `Ctrl+C` | Copy link with current timestamp |
| `Ctrl+Q` | Add current track to Play Queue (YouTube & SoundCloud) |
| `Ctrl+Shift+Q` | Open Play Queue |
| `Ctrl+D` | Add current track to Download Queue (YouTube & SoundCloud) |
| `Alt+O` | Open Player Options menu |
| `Alt+G` | Open the channel in the app |
| `Alt+Shift+G` | Open the channel in the browser |
| `Alt+B` | Open in browser |
| `Alt+H` | Search History |
| `Alt+W` | Watch History |
| `Ctrl+Enter` | Play as audio |
| `Ctrl+Shift+F` | Turn full screen on or off (video only) |
| `Ctrl+Shift+D` | Video Description |
| `Ctrl+Shift+C` | Video Comments |
| `Ctrl+Alt+T` | Video Transcript |
| `Ctrl+Alt+L` | View Lyrics |
| `Ctrl+Shift+U` | Check application updates |
| `Ctrl+Shift+Y` | Check YouTube components updates |
| `Ctrl+Shift+S` | Open Settings |
| `F1` / `F2` | Readme / View changelog |

### Radio Player Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Enter` | Play selected station |
| `Ctrl+Up` / `Ctrl+Down` | Increase / Decrease volume (slider also supports `Left`/`Right` by 5, `Page Up`/`Page Down` by 10) |
| `Ctrl+Left` / `Ctrl+Right` | Pan audio left / right |
| `Page Up` / `Page Down` | Previous / Next station |
| `Ctrl+D` | Add station to Favorites (Radio Player) |
| `Delete` | Remove station from Favorites (Favorite Stations) |
| `Ctrl+R` | Start / Stop recording station |
| `Ctrl+I` | Hear currently playing song |
| `Alt+S` | Stop playback |
| `Alt+K` | Copy station link |
| `Alt+T` | Open Sleep Timer |
| `Alt+G` | Change country or language |
| `Esc` | Close window |

### Local File & Folder Player Shortcuts

Applicable to **Listen to Audio File**:

- **Listen File**:
  - `Space`: Play / Pause
  - `S` / `D` / `F`: Slower / Normal speed / Faster
  - `Home` / `End`: Beginning / End of file
  - `1` – `9`: Jump to 10% – 90% of duration
  - `-` / `=`: Decrease / Increase seek step
  - `Up` / `Down`: Increase / Decrease volume
  - `Left` / `Right`: Rewind / Fast forward
  - `Alt+Left` / `Alt+Right`: Rewind / Fast forward 1 minute
  - `Ctrl+Left` / `Ctrl+Right`: Pan left / right
  - `B`: Save bookmark
  - `[` / `]` and `L`: Mark selection and toggle selection repeat
  - `C`: Copy file title
  - `I`: View file info
  - `Ctrl+Alt+L`: View lyrics
  - `Ctrl+E`: Open Equalizer
- **Listen Folder** (includes all file shortcuts above plus):
  - `N` / `Shift+N`: Next file
  - `Shift+B`: Previous file
  - `Ctrl+Home` / `Ctrl+End`: First / Last file

## Settings

Press `F1` on any option to hear a short description, and `Enter` to press **OK** and save.

### General Tab

- **Application language (requires restart)**: Choose interface language.
- **Automatically check for application updates on startup**: Checks for app updates at launch.
- **Start program automatically after login**: Launches automatically when signing in to Windows.
- **Check subscriptions for new content on startup**: Quietly checks followed podcasts and YouTube channels at startup.
- **Automatically detect YouTube and SoundCloud links in clipboard on launch**: Offers to play or download if a YouTube or SoundCloud link is in your clipboard at startup.
- **Automatically check for YouTube components updates on startup**: Checks for new versions of `yt-dlp` and `deno`.
- **Turn off sound in application**: Disables UI sound effects.
- **Show logo when the application starts**: Toggles the startup logo sound.
- **Remember where I stopped in each audio file (Resume)**: Resumes local audio files from their last position.
- **Show license confirmation when the application starts**: Toggles the startup license confirmation dialog and door sound.
- **SponsorBlock**: Automatically skips community-marked segments in YouTube videos (both video and audio playback). Off by default.
  - **Enable SponsorBlock (Automatically skip sponsor segments)**: Toggles the feature and shows/hides the options below.
  - **Categories** (all 5 checked by default): `Sponsor`, `Intro`, `Outro`, `Self-promotion`, `Interaction`.
  - **Also skip after seeking or pressing Home** (on by default): Re-skips marked segments after seeking or pressing Home (rewinding into a segment jumps just before it). Unchecking skips each segment only once per playback.
  - Uses community data from the public SponsorBlock server (`https://sponsor.ajay.app/`), licensed under **CC BY-NC-SA 4.0** (separate from VDH Media Center's GPL v2 license). Video IDs of played videos are sent to the SponsorBlock server when enabled.

### Player Tab

- **Audio Output Device**: Select playback speakers/headphones.
- **Skip silence (Recommended only for music)**: Automatically skips silent parts.
- **Equalizer**: Choose a preset (`Off`, `Flat`, `Classical`, `Rock`, `Pop`, etc.) or press `Ctrl+E` in the player to adjust the preamp and frequency bands (`Left`/`Right` by 1 dB, `Page Up`/`Page Down` by 5 dB, **Reset (flat)** to zero all sliders).
- **Normalize volume**: Keeps loudness consistent across tracks.
- **Voice enhancement**: `Off`, `Light`, or `Strong`.
- **Announce the chapter title when a new chapter starts**: Screen reader announces new chapters.
- **Seeking Announcement Mode**: `Silent`, `Read percentage`, or `Read time`.
- **After Video Finishes**: `Close the player`, `Replay video`, `Do nothing`, or `Next video`.
- **Auto play next track** / **Repeat**: Play the next item automatically, or repeat the current one.
- **Fast Forward Interval (Seconds)** / **Rewind Interval (Seconds)**: Step size for `Right`/`Left` arrow keys.
- **Continue watching (Resume from last position)**: Resumes videos from where you stopped.
- **Save watch history** & **Watch history order**: Records watched videos and lets you choose newest at top (default) or bottom.
- **Play video in full screen** (off by default): videos open in full screen. `Ctrl+Shift+F` in the player turns the same option on or off.
- **Remember the volume level**: Off by default; when off, clicking OK resets volume to 100% and each start begins at 100%.
- **Save search history** & **Search history order**: Records search keywords and lets you choose newest at top (default) or bottom.
- **Play button action**: Play with the computer's default player or the application's built-in player.
- **Audio channels**: `Stereo (Normal)`, `Reverse stereo`, `Left ear only`, `Right ear only`, or `Mono` (applied immediately).
- **Auto pan audio (`Ctrl+Left` / `Ctrl+Right` are disabled)**: Automatically sweeps audio smoothly between left and right channels.
- **Auto pan cycle time (seconds, 1 - 60)**: Duration of one full sweep when Auto pan audio is enabled.

### Download Tab

- **Download path**: Read-only display of the current download folder (default `download/` in the repository folder).
- **Change path** / **Reset path to default**: Pick another folder or reset to default.

### Radio Tab

- **Recording Folder**: Default is `radio_recording/` in the repository folder (use **Change Path**, **Reset to Default Directory**, or **Open Recording Folder**).
- **Recording format**: `MP3`, `M4A`, `OGG`, or `WAV`.
- **Recording bitrate**: Quality for MP3, M4A, and OGG (ignored by uncompressed WAV).
- **Recording channels**: Stereo or Mono.
- **Sample rate**: Specific rate or `Same as the station`.
- **Stop recording automatically after (minutes, 0 = never)**: Auto-stop timer.
- **Recording volume (0-100)**: Recording gain level.

### Search Tab

- **Automatically search after voice input**: Starts searching immediately after voice input finishes.
- **Enable typing sounds in search box**: Plays sound effects while typing in search boxes (Search window and Podcasts).
- **Select typing sound**: Choose a sound pack from `sounds/` (visible when typing sounds are enabled).
- **Add numbers before items in lists**: Off by default so items in search results, watch history, favorites, playlists, channels, queues, collections, recent files/folders, radio, chapters, and new videos have no leading numbers (`1.`, `2.`, `3.`), allowing quick first-letter keyboard navigation. Turn this on if you prefer numbered list items.

### Data Tab

- **Backup Configuration**: Save your current settings to a backup file.
- **Restore Configuration**: Load settings from a previously saved backup file.

### Shortcuts Tab

- **Show shortcuts for**: Switch between Main Window and Player shortcuts.
- **Shortcuts list**: Select an action and press `Enter` (or **Change...**) to assign a new key combination, **Reset this one**, **Remove**, or **Reset all shortcuts**.

## Troubleshooting

Logs are in `%APPDATA%\VDHMediaCenter\logs` (press `Win+R`, paste the path, press `Enter`):

- `app.log`: startup and exit, versions, missing components, warnings and errors.
- `yt_client.log`: YouTube client messages.
- Radio recording logs.

If `Enter` on a search result returns you to the list without playing, press `Enter` once more.

> [!TIP]
> When reporting a problem, attach the relevant logs. Check them first: they may contain links, titles, search words or folder paths.

## For Developers

```text
.
├── VDHMediaCenter.au3   # Application source code
├── lib/                 # Engines, DLLs and helper executables
├── sounds/              # Sound effects and typing sound packs
├── lang/                # Language files (English is built in)
├── docs/                # about, changelog, contribute, license, readme
└── unzip.exe            # Used by the application updater
```

- **Single instance:** `_Singleton` prevents a second copy; `/restart` lets the new copy wait for the old one to close.
- **Playback:** `libvlc.dll` is called directly with `DllCall`.
- **Accessibility:** speech output through the NVDA controller DLLs, plus standard Windows controls.
- **Media extraction:** `yt-dlp`, `deno` and `ffmpeg`, with helpers in `lib/` for transcripts, lyrics, descriptions, comments and voice search.
- **User data:** stored in `%APPDATA%\VDHMediaCenter`.

## License & Credits

- **Application License**: GNU General Public License v2.0 — see [docs/license.txt](docs/license.txt).
- **SponsorBlock Data**: Provided by [sponsor.ajay.app](https://sponsor.ajay.app/) under **CC BY-NC-SA 4.0** (separate from the application's GPL v2 license).

## Contact

- **Phone**: 0366934510
- **Email**: [Contact via Gmail](https://mail.google.com/mail/u/0/?fs=1&tf=cm&source=mailto&to=vodinhhungtnlg@gmail.com)
- **Facebook**: [Follow developer](https://www.facebook.com/profile.php?id=100083295244149)
