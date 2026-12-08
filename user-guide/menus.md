# Menus

Every menu in Solen and what is in it. Commands that act on the playing file are dimmed when nothing is playing. Each command shows its shortcut beside it, when it has one. In the longer menus a line separates groups of commands; the arrow keys step over it.

[Back to the table of contents](README.md)

## The menu bar

The menu bar runs along the top of the window. Show or hide it with **Ctrl+M** (see [The menu bar](window.md#the-menu-bar)).

### File

| Command | What it does |
|---|---|
| Open File… | Choose files to play ([Opening a file](opening-files.md#opening-a-file)) |
| Open Folder… | Play what is in a folder ([Opening a folder](opening-files.md#opening-a-folder)) |
| Play Link or File from Clipboard | Play what you copied |
| Recent | The files you played last, in a submenu; dimmed when there are none |
| Screenshot | Save the frame on screen ([Screenshots](picture.md#screenshots)) |
| Stop | Stop and go back to the empty screen |
| Close and Delete File… | Move the playing file to the Recycle Bin, after asking ([Deleting the playing file](#deleting-the-playing-file)) |
| Save Settings to MKV… | Write your settings for this video into the file ([Saving your settings into the video file](tags-and-metadata.md#saving-your-settings-into-the-video-file)) |
| Settings… | Open [Settings](settings.md) |
| Exit | Quit Solen |

### Playback

| Command | What it does |
|---|---|
| Play / Pause | Play or pause |
| Stop | Stop and go back to the empty screen |
| Previous File, Next File | Move through the queue |
| Back, Forward | Seek by the Normal seek step (the menu shows how many seconds) |
| Previous Chapter, Next Chapter | Jump between chapters; dimmed for a file with none |
| Speed Down, Speed Up, Reset Speed | Change the speed ([Speed](playback.md#speed)) |
| A-B Loop | Set or clear a loop ([A-B loop](playback.md#a-b-loop)) |
| Repeat | Shows the current mode and steps to the next: Off, All, One |
| Shuffle | Shows whether shuffle is on, and turns it on or off |

### Video

| Command | What it does |
|---|---|
| Aspect Ratio | Step through the picture shapes ([Aspect ratio](picture.md#aspect-ratio)) |
| Rotate 90° | Turn the picture a quarter turn |
| Deinterlace | Step through Auto, On and Off |
| Crop to This Frame, Manual Crop…, Reset Crop | Cropping ([Cropping](picture.md#cropping)) |
| Picture Adjustments… | Open the Picture tab ([Picture adjustments](picture.md#picture-adjustments)) |
| Save View | Keep how the picture looks now as a named view |
| Views | The file's named views, in a submenu; dimmed when it has none |
| Next View | Go to the next named view |
| Edit Views… | Rename or delete views in Properties |

### Audio

| Command | What it does |
|---|---|
| Volume Up, Volume Down | Change the volume |
| Mute / Unmute | Turn the sound off or on |
| Audio Track | The file's audio tracks, in a submenu, with a tick beside the one playing; choose one to play it. Dimmed when there are none |
| Next Audio Track | Step to the next audio track |
| Audio Earlier, Audio Later | Move the sound against the picture by 0.1 second |
| Reset Audio Offset | Put the audio offset back; shows the current offset while there is one |

### Subtitles

| Command | What it does |
|---|---|
| Turn Subtitles On / Off | Show or hide subtitles |
| Subtitle Track | **None** and the file's subtitle tracks, in a submenu, with a tick beside the one showing; choose one to show it, or **None** to turn subtitles off. Dimmed when there are none. A subtitle a plugin offers appears here once it has started; before that it is in the subtitle picker on the control bar |
| Next Subtitle Track | Step to the next subtitle track; after the last one subtitles turn off, and the next step turns the first one on |
| Subtitle Earlier, Subtitle Later | Move the subtitles by 0.1 second |
| Reset Subtitle Offset | Put the subtitle offset back; shows the current offset while there is one |
| Load Subtitle File… | Add a subtitle file to the playing video |

### View

| Command | What it does |
|---|---|
| Properties | Open the [Properties panel](tags-and-metadata.md#the-properties-panel) |
| Chapters | Open the Chapters panel |
| Queue | Open the [queue](opening-files.md#the-queue) |
| Hide Menu Bar / Show Menu Bar | Hide or show the menu bar |
| Use Slim Control Bar / Use Full Control Bar | Switch the control bar's shape |
| Always on Top | Keep Solen above other windows; ticked while on |
| Fullscreen / Exit Fullscreen | Full screen on or off |
| Mini Player / Exit Mini Player | Switch to or from the [mini player](window.md#the-mini-player) |

### Tools

| Command | What it does |
|---|---|
| Customize Control Bar… | Arrange the control bar ([Customizing the control bar](control-bar.md#customizing-the-control-bar)) |
| Plugins… | Open the Plugins page of Settings. An alert mark appears beside it when a plugin has stopped or is paused. |
| Map Audio… | Send audio channels to your speakers ([Map Audio](playback.md#map-audio)) |
| Look Up Metadata… | Look up the film with a plugin; shown only when a plugin that can do this is running ([Looking up a film](tags-and-metadata.md#looking-up-a-film)) |
| Send Feedback… | Write a problem report ([Reporting a problem](troubleshooting.md#reporting-a-problem)) |

The commands your plugins add are listed below these.

### Help

| Command | What it does |
|---|---|
| User Guide | Open this guide on the project's page on GitHub, in your default web browser (**F1**). It needs an internet connection; Solen itself sends nothing. |
| Keyboard Shortcuts… | Open Settings at the Keyboard & mouse page |
| Report a Problem… | Write a problem report (the same window as Send Feedback…) |
| About Solen | The version of Solen and of the parts it plays with, with **Copy**, **Third-party notices** and, in a final release, **Show debug options** (a pre-release such as this beta always shows them, and says so) |

## The right-click menu

Right-click the picture or the empty screen (or press **Shift+F10** or the Menu key). The menu holds:

- **Open File…**
- **Aspect Ratio**, **Rotate 90°**, **Deinterlace**, **A-B Loop**, and **Repeat** with its current mode
- **Edition**, for a file with more than one edition ([Editions](playback.md#editions))
- **Chapters**, **Copy Frame Number**, **Screenshot**
- **Crop to This Frame**, **Manual Crop…**, **Reset Crop**, **Save View**, **Edit Views…**, and **Views** when the file has named views
- **Properties**, **Customize Control Bar…** (only when you right-click the control bar), **Settings…**
- The commands your plugins add, after a line
- **Close and Delete File…**, last and apart from the rest

## The tray menu

Right-click Solen's icon in the notification area: Play or Pause, Previous, Next, Stop, Mute or Unmute, Repeat, Open File…, Show Solen and Exit, with the shortcut beside each one that has one. See [The system tray](window.md#the-system-tray).

## Deleting the playing file

**Close and Delete File…** (Ctrl+Shift+W, in the File menu and at the end of the right-click menu) asks **Delete this file?** first. **Move to Recycle Bin** sends the file to the Recycle Bin, and the next item in the queue plays. For a file on a drive with no Recycle Bin, the question says **Delete this file for good?**, and the button is **Delete**: that cannot be undone. Pressing Enter by accident chooses Cancel.
