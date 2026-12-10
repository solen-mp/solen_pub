# Settings

Every page and option of the Settings window, with its choices and its default.

[Back to the table of contents](README.md)

## The settings window

Open Settings in any of these ways:

- **File > Settings…** or **Settings…** in the right-click menu
- The **Settings** button in the title bar (see [Show Settings in the title bar](#bars))
- The **Settings** control, if you put it on the [control bar](control-bar.md#every-control)

**Open settings** has no shortcut until you give it one (see [Changing a shortcut](shortcuts.md#changing-a-shortcut)). **Help > Keyboard Shortcuts…** opens Settings at the Keyboard & mouse page.

### Finding a setting

- The list down the left side has a page for each subject: Playback, Video, Audio, Subtitles, Appearance, Controls, Window, Keyboard & mouse and Plugins (and [Debug](#debug), when it is shown). While a page is open, the list also shows the page's group headings, so you can jump to one.
- **Search settings**, at the top, finds settings by their name, by the heading they sit under, by the words of their description, or by the name they have in the settings file. A search of several words finds a setting that has all of them, in any order ("dark mode", "subtitle language"). It finds shortcuts too, by the action's name or by its keys ("fullscreen", "ctrl+o"): choosing one opens Keyboard & mouse at that shortcut. Choose a result to go to it. Plugins' options are found too.

### Changing a setting

- A change takes effect and is saved at once; **Saved** appears for a moment at the bottom of the window. If the settings could not be saved, **Saved** does not appear, and a notice says so instead.
- A setting marked **Applies at next start** is read when Solen starts, so a change to it waits until you next start Solen.
- A setting you have changed shows a small revert button beside its name. Click it to put that setting back to its default.
- A setting that only matters under another choice is dimmed while it does nothing, and its line says which choice it needs. JPEG quality, for example, is dimmed while screenshots are saved as PNG.
- Some settings have a **Why?** under their description, which explains more.
- A number beside a slider can be typed into. If what you type is not a number, the box says **Not a number** for a moment and nothing changes.
- **Reset page**, at the top of a page, puts every setting on that page back to its default. It asks **Reset these settings?** first; press it again within four seconds to confirm. On Keyboard & mouse it also puts back every shortcut. It is dimmed while nothing on the page differs from its default.
- **Reset everything**, at the bottom of the window, puts every setting back. It asks **Reset everything?** first, and says what goes with it: every setting, shortcut and preferred language goes back, and every plugin is switched off and loses its permissions. Press it again within four seconds to confirm. Your plugins stay installed, and the places where videos stopped, how each video was left, and the keys for services are kept.
- The bottom of the window shows where the settings file is, with **Reveal** to show it in File Explorer.

### Use the new defaults

If an update changed a default and you kept your earlier setting (by leaving its box unticked in **What's new**, the first time the new version started), a notice at the top of the Settings window says so, with **Use the new defaults** to change your mind (see [Updating Solen](getting-started.md#updating-solen)). **Not now** puts the notice away until you next start Solen; nothing is changed.

### Settings a plugin can replace

Some rows have a padlock or a plug icon beside them. A plugin with the right permission can offer to replace one of Solen's rows with its own. The icon's menu lets you choose **Always use Solen's own row** or allow the plugin to replace it, and go to the plugin's settings.

## Playback

What plays next, languages, where a video resumes, and which files go with it.

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Lock the playing file | On, Off | On | Keeps the playing file open so no other program can delete, rename or move it; copying and reading still work. Other programs get a "file in use" message naming Solen. |
| Auto-play next in folder | Off, Sequential, All media | Sequential | When the queue finishes, keeps playing from the current file's folder. Sequential continues only a numbered run (ep3 to ep4); All media plays the next file in natural order. See [What plays next](opening-files.md#what-plays-next). |
| Sort files opened together | On, Off | On | Several files picked or dropped at once play in natural order (Episode 2 before Episode 10). Off, they play in the order they arrive. |
| Offer to restore the queue | On, Off | On | When Solen starts, offers to bring back the queue you had when you closed it (two or more files). |
| MKV segments | Off, Autoplay, Combine | Combine | For a film split over several MKV files: Combine joins them on one seek bar, Autoplay starts the next part, Off plays each alone. Takes effect with the next file you open. |
| Repeat | Off, All, One | Off | What happens when the queue or the file ends: All plays the queue again, One plays this file again. The Repeat button and the Playback menu change it too. |
| Media keys from any program | On, Off | Off | Windows shows the file's name in its media pop-up and on the lock screen, and the keyboard's Play/Pause, Next, Previous and Stop keys work with another program in front. Off, Windows shows nothing of Solen and the media keys work only while Solen is in front. Takes effect at once. See [Media keys and Windows' media controls](window.md#media-keys-and-windows-media-controls). |

### Languages

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Preferred languages | Up to six languages | None (English is used) | Audio and subtitle languages, in priority order. Drag them, or press Alt+Up and Alt+Down, to reorder. See [How tracks are chosen](playback.md#how-tracks-are-chosen). They are also listed first in the audio and subtitle pickers. |
| Prefer SDH subtitles | On, Off | Off | Picks SDH subtitles (for the deaf and hard of hearing), which also describe sounds, over plain ones when both exist. Takes effect with the next file, or when you change the audio. |

### Files

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Load matching files from the folder | On, Off | On | Opening Film.mp4 also loads Film.srt, a picture and audio named for it, and the folder's cover.jpg. Only files in that folder. Takes effect with the next file you open. |
| Keep looked-up info beside my videos | On, Off | Off | Reads and writes a `Film.mkv.solen` file next to the video, holding the movie a lookup plugin found. With it on, Solen makes this file in your video's folder without asking each time. |
| Use the settings a video carries | On, Off | On | Applies a crop, track timing or loop saved inside a video file when it opens. Off, they are not read or used, and they stay in the file. Takes effect with the next file you open. See [Saving your settings into the video file](tags-and-metadata.md#saving-your-settings-into-the-video-file). |

### Security

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Media isolation | Relaxed, Strict | Strict | How much the part of Solen that plays your videos can reach on this computer. **Strict:** the player can read only the file it is given, and a file on this computer has no network at all; a web stream is played by a second player that has the network and nothing else. **Relaxed:** it can read anything you can, but cannot change your files or start programs. If Strict cannot start, Solen says so and plays nothing until you choose Relaxed. Takes effect for the player with the next file, and for seek previews and plugins when Solen next starts. |
| Allow network streams in playlists | On, Off | Off | Lets a playlist file (.m3u) point to internet radio and other streams. Off, those entries are skipped and Solen says how many. Turn it on only for playlists you trust. |
| Allow streams from your own network | On, Off | Off | Lets a playlist or a dropped link point to this computer or a device on your home network, such as a media server. A link you paste yourself, or open again from Recent, is always opened. Under Strict media isolation the player of web streams may reach the internet only, and Windows keeps it from this computer and usually from your home network, so such a link does not play there even with this on, or pasted: choose Relaxed to play from your own server. |

### Resume

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Remember where I stopped | On, Off | On | Remembers how far into each video you got, so reopening it can go on from there. Music is never resumed. Saved as an anonymous fingerprint of the file and a time, never its name or location. |
| Keep a place for | 7 to 3650 days | 365 days | How long a place is kept after you last played the video. Dimmed while Remember where I stopped is off. |
| Most places kept | 100 to 10000 videos | 2000 | How many videos Solen remembers a place in; the least recently played go first. Dimmed while Remember where I stopped is off. |
| Reopening a video I stopped partway | Ask me, Resume at once | Ask me | Ask shows a small bar over the picture ("Resume at 41:12 / Start over") for ten seconds; the other goes on at once. Dimmed while Remember where I stopped is off. |
| Keep a list of recent files | On, Off | On | Lists the last eight files you played on the empty screen. Unlike the places above, this keeps each file's name and location, in `recent.toml` beside the settings. Turning it off empties the list. Shown only while Remember where I stopped is on, and dimmed while it is off. |
| Forget where I stopped | **Forget** button | | Forgets every remembered place. The row says how many files are remembered. It asks **Forget all …?** first; press it again within four seconds to confirm. |

### Each video

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Remember how I left each video | On, Off | On | Keeps each video's tracks, zoom, loop, crop and timing on this computer, and puts them back when you open it. Kept under a key made from the file's contents, never its name. |
| Ask to write views to the video file | On, Off | On | When you close Solen after making, renaming or deleting views for an MKV or WebM video, asks whether to write them into the file. A view is a named way of showing the picture (its turn, zoom, pan and crop), saved with **Save View** (see [Named views](picture.md#named-views)). See [Named views in the file](tags-and-metadata.md#named-views-in-the-file). |
| Keep a video's choices for | 1 to 365 days | 30 days | How long a video's tracks, zoom, loop, crop and timing are kept after you last played it. Dimmed while Remember how I left each video is off. |
| Forget how I left each video | **Forget** button | | Forgets every video's choices. The row says how many videos are remembered. It asks **Forget all …?** first; press it again within four seconds to confirm. |

## Video

Crop, HDR, picture quality and screenshots.

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Crop | Original, Auto | Original | How each video starts: Original shows the full frame, Auto trims letterbox bars. The menus change only the video that is playing. See [Cropping](picture.md#cropping). |
| HDR passthrough | On, Off | On | Sends HDR to an HDR display as it is. A display that is not HDR gets it tone-mapped instead. |
| Tone-mapping | Auto, BT.2390, Spline, Hable, Mobius, Reinhard | Auto | How an HDR video's brighter range is squeezed to fit a display that is not HDR. Each choice is a different curve: BT.2390 is the one the broadcast standard describes; Spline and Mobius soften only the highlights; Hable is film-like; Reinhard is the simplest and can look flat. Auto suits nearly every video. |
| Picture quality | Fast, Balanced, High | Balanced | Higher is sharper when the video is scaled, and uses more graphics power. |

### Screenshots

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Folder | Any folder (**Browse…**, **Use default**) | Solen, in your Pictures folder | Where screenshots are saved. |
| Format | JPEG, PNG (lossless) | JPEG | JPEG is about a seventh the size of a PNG. PNG is lossless, and large. |
| JPEG quality | 1 to 100 | 90 | Higher is sharper and larger. Dimmed while Format is PNG, which has no quality to set. |
| Screenshot size | The video's own size, The window's size | The video's own size | Subtitles that are showing are always in the screenshot; Solen's controls never are. |

## Audio

Output device, channel handling and volume.

### Output

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Output device | Default (system), or any sound device | Default (system) | Which sound device to play through. A saved device that is not connected shows as "(not connected)". |
| Channel layout | Automatic, Everything the device lists, Stereo, 5.1, 7.1 | Automatic | Automatic keeps to layouts known to work. "Everything the device lists" offers whatever the device reports, which some drivers get wrong. Stereo, 5.1 and 7.1 force that layout. |
| Exclusive mode (WASAPI) | On, Off | Off | Takes exclusive control of the device for bit-perfect output. Other apps are silent while Solen plays. WASAPI is the way Windows hands sound to a device: normally Windows mixes every app's sound and may resample it, and in exclusive mode Solen's sound goes to the device as it is. |
| Bitstream passthrough | On, Off | Off | Sends surround sound in Dolby Digital (AC3), DTS or Dolby TrueHD untouched, for an AV receiver or soundbar to decode; only for one that decodes these formats itself, connected by HDMI or optical. Off, Solen decodes them. Sound that is passed through cannot be mapped in Map Audio. |

### Map Audio

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Default map | Off, Straight through, Swap left and right | Off | What a file with no saved map starts with. A map changes the output layout while it plays, so Off leaves audio alone. See [Map Audio](playback.md#map-audio). |
| Remember maps for each file | On, Off | On | Map Audio's "Remember this for this file" switch starts on, and a map is put back when its file opens. |
| Decode passthrough audio to map it | On, Off | Off | Decodes Dolby and DTS sound so it can be mapped. A Dolby Atmos track loses its height and objects. Only matters with Bitstream passthrough on; off, Map Audio asks for each file. |

### Loudness

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Volume leveling | Off, Track, Album | Off | Evens out loud and quiet files using their ReplayGain tags. Track levels each file by its own gain; Album by the album's gain. Bitstream passthrough is not leveled. |
| Pre-amp | −15 to +15 dB | 0 dB | Gain added to the leveled volume. Available only while Volume leveling is Track or Album; dimmed otherwise, and its line says so. |
| Prevent clipping | On, Off | On | Holds the gain down to the file's loudest peak so leveling never distorts. Opus files carry no peak. Available only while Volume leveling is Track or Album; dimmed otherwise, and its line says so. |
| Untagged files | −20 to +6 dB | 0 dB | Gain for files with no ReplayGain tags. Available only while Volume leveling is Track or Album; dimmed otherwise, and its line says so. |

### Volume

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Maximum volume | 100%, 125%, 150% | 100% | How far up the volume goes. Past 100% is louder than the file, and can distort or hurt your speakers. |
| Remember volume and mute | On, Off | On | Saves the volume and mute as you change them and opens at them next time. Off, Solen always opens at the two settings below. |
| Starting volume | 0% up to the maximum | 100% | The volume Solen opens at, in percent of the file's level. With Remember volume and mute on, it follows where you leave it. |
| Start muted | On, Off | Off | Opens with the sound off. With Remember volume and mute on, it follows whether you left Solen muted. |

## Subtitles

How text subtitles look. When subtitles turn on follows [Preferred languages](#languages). A preview at the top of the page shows each change as you make it; with Position on Auto it shows the line at the bottom, where a plain subtitle goes. While a picture-based subtitle track is playing, the page says that Font, Color and Bold do not apply to it.

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Font | Default, Segoe UI, Arial, Verdana, Tahoma, Times New Roman, Comic Sans MS | Default | Used for text subtitles without their own styling. |
| Size | 8 to 120 px | 55 px | How big the text is. |
| Position | Auto, Manual | Auto | Auto follows the subtitle file; with Manual you set the position yourself. They differ only for subtitles that carry their own placement (ASS/SSA, WebVTT); for SRT, Auto is the bottom edge. |
| Vertical position | 0 to 120% | 100% | Shown only when Position is Manual. 0 is the top of the picture, 100 the bottom edge, and up to 120 moves the text below it, into letterbox bars. |
| Color | White, Yellow, Cyan, Green, Magenta, Red | White | The color of the letters of a text subtitle. |
| Outline thickness | 0 to 10 px | 3 px | The edge drawn around each letter so it reads over a bright picture. 0 draws none. |
| Outline color | Black, White, Yellow, Cyan, Green, Magenta, Red | Black | The color of that edge. Dimmed while Outline thickness is 0. |
| Bold | On, Off | Off | Draws the letters of text subtitles heavier and thicker. |
| Use my style for styled subtitles | On, Off | Off | Applies these styles even to subtitles that carry their own (ASS/SSA). |

## Appearance

Theme, accent and how big the controls are. See also [Appearance](appearance.md).

### Theme

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Theme | Dark, Light, System | System | Light or dark mode, or whichever Windows is set to. The arrow keys move between the choices. |
| Accent | Blue, Violet, Green, Orange, System | Blue | The color of the play button, the seek fill, selection and focus. System follows the Windows accent color. Tab reaches the chosen color, and the arrow keys move between them. |

### Motion and size

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Animations | On, Off | On | Fades and hover tints. Off, everything changes at once. While Windows has animations turned off (Accessibility > Visual effects), this is unavailable and Solen shows none. |
| Ambient fill | On, Off | Off | Fills the bars around a video with a soft blur of the picture instead of black. Costs a little graphics time, more in a bigger window. |
| Larger touch targets | On, Off | Off | Bigger buttons and hit areas, for a touch screen. |

## Controls

The title, menu and control bars: where they sit, when they hide, and what is on the control bar. A picture at the top of the page shows the bar.

### Bars

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Title, menu and control bars | Over the video, Outside the video | Over the video | Over the picture, or on strips of their own that never fade. Only a control bar along the bottom has strips; a bar at the top or on a side, a small window, full screen and the mini player keep them over the video. The window grows by the strips, so the picture keeps its size. |
| Show menu bar | On, Off | On | The File / View / … bar along the top of the window. |
| Show Settings in the title bar | On, Off | On | A Settings button beside the pushpin while a video plays. The empty screen always has one. |

### Position

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Control bar position | Bottom, Top, Left, Right | Bottom | Where the control bar sits in a wide window. |
| Control bar position in tall windows | Bottom, Top, Left, Right | Bottom | The same, for a window taller than it is wide. |

### When over the video

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Auto-hide delay | 0.5, 1, 1.5, 2, 3, 4, 5, 7, 10, 15, 20 or 30 s, Never | 1.5 s | How long the controls stay while the pointer is still over the picture. Never keeps them up. |
| Glow behind controls | On, Off | On | A soft glow behind the controls on the video, so they read over a bright picture. |
| Control bar transparency | 0% up to a limit that depends on the theme | 26% | How much of the picture shows through the control bar. |

### Layout

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Slim control bar | On, Off | Off | A one-row layout: your controls, the times and the seek bar in a pill. The button at the bar's right end does the same. |
| Customize the control bar | **Customize…** button | | Makes the control bar editable in place. See [Customizing the control bar](control-bar.md#customizing-the-control-bar). |

### Seek bar

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Progress line after a seek | On, Off | On | A thin progress line for two seconds after a seek, where the control bar sits, while the controls are hidden. |
| Seek thumbnail previews | On, Off | On | A picture of the frame while you point at the seek bar. |
| Seek bar precision | Keyframe, Exact | Keyframe | Where clicking or dragging the seek bar lands: Keyframe is fast, and Exact is the very frame, slower on some files. It also sets what the preview shows. The arrow keys and chapters are always exact. |

## Window

Sizing, resize behavior and multiple windows.

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Size on open | Same area, Fit to screen, Actual size | Same area | Same area: one window area for every video, in its own shape, so a wide film and a narrow one open about as big. Fit to screen fills the monitor; Actual size is the video's own size. |
| Portrait videos | Same size as a wide video, Fit inside the same box | Same size as a wide video | How tall or square videos open with Size on open set to Same area: as big as a wide one, or fitted inside the empty window's box. Dimmed while Size on open is not Same area. |
| Lock aspect while resizing | On, Off | On | The window keeps the picture's shape while you drag an edge. A window snapped to a side or corner is left alone. |
| Remember where the window was | On, Off | On | Reopens where it was closed (same spot, same screen), maximized if it was. Off: centered on the main screen. |
| Always on top | On, Off | Off | Keeps Solen above other windows, as the pushpin in the title bar does. |
| Allow multiple windows | On, Off | Off | Off: opening another file reuses this window. On: each launch opens its own, and command-line control is off. Command-line control is `solen ctl`, which steers the open window from a command prompt or a script (play, pause, seek, next); with a window for each launch there is no one window for it to steer. |
| Panels grow the window | On, Off | Off | Opening a panel widens the window instead of covering the picture; a long list (Queue, Chapters, Properties) makes it taller instead of scrolling. Ignored when maximized, in full screen or in the mini player. |

### System tray

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Tray menu style | Text menu, Compact icons | Text menu | The menu the tray icon opens: a list of commands with their keys, or a small bar of buttons. |

## Keyboard & mouse

Seek steps, the wheel, and every shortcut.

### Seek steps

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Small seek | 1 to 300 s | 5 s | The jump for Shift+Left and Shift+Right. |
| Normal seek | 1 to 300 s | 10 s | The jump for Left and Right, and the Back and Forward buttons on the control bar and in the menu. |
| Large seek | 1 to 300 s | 60 s | The jump for Ctrl+Left and Ctrl+Right. |

The descriptions name the keys you have bound to each step.

### Shortcuts

Below the seek steps, every action is listed under a heading (File, Playback, Seeking, Speed, Panels and chapters, Frames, Subtitles, Picture, Zoom and pan, Window), with its shortcut and **Rebind** and **Clear** buttons. Plugins' commands are listed under **Plugins**. **Reset shortcuts**, at the bottom, puts every shortcut back after asking **Reset all shortcuts?** first. See [Keyboard shortcuts](shortcuts.md) for the full list and how to change them.

### Mouse wheel

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Zoom with the wheel | Ctrl+Alt, Shift, Alt, None | Ctrl+Alt | Which modifier the wheel needs before it zooms the picture. Ctrl on its own resizes the window. A plain wheel seeks half a second a notch, unless this is None, when it zooms instead. |
| Swipe left and right to skip | On, Off | On | Two fingers sideways over the picture, or a tilt wheel, skip by the small seek step. |
| Swipe distance | Short, Normal, Long | Normal | How far a swipe goes for one skip. Touchpads differ a lot. Dimmed while Swipe left and right to skip is off. |

## Plugins

Plugins run walled off, with only the permissions you give them. A plugin's own switch acts at once; **Run plugins** takes effect when Solen restarts. See [Plugins](plugins.md) for installing and managing them. This page has no Reset page button.

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Run plugins | On, Off | On | Off keeps every plugin from loading, from the next time Solen starts (the row is marked **Applies at next start**). Each plugin keeps its own switch and permissions. |
| Allow plugins to use the network | On, Off | On | Off keeps every plugin off the network, whatever it was granted. It takes effect at once; a request already under way is allowed to finish. |

Below these are **Install from file…**, the **Installed** plugins, and the **Components** they downloaded.

### Advanced

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Allow unchecked plugins | On, Off | Off | Lets you install a plugin whose signature could not be checked or does not match. Only for plugins you trust. A plugin with no signature at all is always only a warning. |

- A **key** row for each online service a plugin may be allowed to use, with **Save** and **Clear**.
- **Folders: Plugins**, with **Reveal**, shows the folder that holds one folder for each plugin.

## Debug

Options for tuning and troubleshooting. The Debug page is shown in pre-release builds, such as this beta. There, **Help > About Solen** says that debug options are always shown. In a final release, turn on **Show debug options** in **Help > About Solen** to show it.

| Setting | Choices | Default | What it does |
|---|---|---|---|
| Keep unfinished edit journals | 0 to 365 days | 30 days | How long Solen keeps the safety copy of a write to a video file that never finished. 0 deletes it at once and turns crash recovery off. See [If a write did not finish](tags-and-metadata.md#if-a-write-did-not-finish). |
| Use native window move | On, Off | On | Lets Windows move the window: no lag behind the pointer, but Solen waits while you drag. Off, Solen moves the window itself, a little behind the pointer. |
| Controls fade-out | 0 to 5000 ms | 500 ms | How long the controls take to fade away. |
| Folder search depth | 0 to 4 levels | 1 level | How many levels of subfolders a folder you open or drop is searched for media; 0 is the folder alone. |
| Crop detection frames | 3 to 25 | 11 | How many frames across the film are looked at to find black bars. More is steadier and slower to load. |
| Mini player edge spacing | 0 to 400 px | 24 px | How far the mini player stands from the screen's edges when it snaps to one. |
| Detailed log | Automatic, On, Off | Automatic | Whether the detailed log is written. Automatic writes it in pre-release builds, such as this beta, and not in a final release. Takes effect at the next start (the row is marked **Applies at next start**). See [Logs](privacy.md#logs). |
| Diagnostic log size | 256 KB, 1 MB, 4 MB, 16 MB | 256 KB | How big `solen.log`, the small log beside your settings, may grow. It holds no file names. |
| Polished track names | On, Off | On | Tidies the names of audio and subtitle tracks. Off, they show exactly as the file wrote them. |
| Track picker rows | 3 to 6 rows | 4 rows | How many language rows the track picker shows before it scrolls. |
| Skip message time | 1 to 30 s | 5 s | How long the message naming a file that would not play stays up as the next one starts. |
