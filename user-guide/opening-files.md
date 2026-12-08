# Opening files and streams

How to get something playing, and how Solen decides what plays next.

[Back to the table of contents](README.md)

## The empty screen

When nothing is playing, Solen shows its logo and a dashed box that says **Drop a file or a folder**. The box holds two buttons:

- **Open File…** opens a file picker. Its shortcut (Ctrl+O by default) is shown on the button when the window is wide enough.
- **Play Link or File from Clipboard** plays what you copied (Ctrl+V by default).

Double-clicking an empty part of the screen also opens the file picker. Right-clicking it opens the [right-click menu](menus.md#the-right-click-menu).

Under the box, the [Recent](#recent-files) list shows the files you played last, when there is room for it.

If a file failed to open, the reason stays on this screen until something plays, with a **Try again** button.

## Opening a file

- Choose **Open File…** on the empty screen, in the File menu or in the right-click menu, or press **Ctrl+O**.
- Pick one or more files. Several files picked together go into the [queue](#the-queue). With [Sort files opened together](settings.md#playback) on (the default), they play in natural order, so Episode 2 comes before Episode 10.

## Opening a folder

Choose **File > Open Folder…** or press **Ctrl+Shift+O**, and pick a folder. Solen queues the media in it and plays it in natural order. Subfolders one level down are searched too, so a show folder with a folder for each season plays every season in order. (The depth can be changed on the [Debug page](settings.md#debug).)

Dropping a folder on the window does the same.

## Playing a link or a file from the clipboard

Copy a web address (or the path of a file), then press **Ctrl+V** or choose **Play Link or File from Clipboard** (on the empty screen and in the File menu). A link you paste yourself is always opened, including one that points to a device on your own network; under Strict [Media isolation](settings.md#security), though, such a link does not play (see [Playlists and streams](#playlists-and-streams)).

## Dragging and dropping

- Drop files or a folder on the window to play them. While a file is dragged over the empty screen, the box lights up and says **Release to open**.
- Drop a subtitle file (such as .srt, .ass or .vtt) on a playing video to add it to that video. Subtitle files are never queued as media.

## Recent files

The empty screen lists the last eight files you played, newest first, each with a bar showing how far through it you got.

- Click a file to play it again.
- Click the **×** beside a file to take it off the list.
- **Clear** asks **Clear the list?** before it empties the list.

The same files are in **File > Recent** while something is playing.

The list is shown only while both [Keep a list of recent files](settings.md#resume) and [Remember where I stopped](settings.md#resume) are on. Unlike the resume positions, this list keeps the name and location of each file.

## The queue

The queue is the list of files to play. Open it with **Ctrl+L**, **View > Queue**, the Queue control on the [control bar](control-bar.md), or the **Queue** tab of the [side panel](window.md#the-side-panel).

### Adding, reordering and removing

- **+ Add** opens a file picker and adds files to the end of the queue.
- Click a row to play it.
- Drag a row to move it.
- Click the **×** on a row to remove it.
- With the keyboard: Tab into the list, then use the Up and Down arrows to move, Page Up, Page Down, Home and End to jump, **Enter** to play, **Delete** to remove, and **Alt+Up** or **Alt+Down** to move a row.

The row the keyboard is on stays on the same file when you use the mouse: a row you drag becomes the marked one, and removing another row with its **×** leaves the mark where it was.

When the pointer is over a row, the full path of that file is shown at the bottom of the panel.

### Shuffle and repeat

The two buttons beside **+ Add** turn **Shuffle** on or off and step **Repeat** through Off, All and One. **Repeat All** plays the queue again from the top when it ends; **Repeat One** plays the current file again. The same choices are in the Playback menu, on the control bar and in [Settings](settings.md#playback).

### Saving and clearing the queue

The **More** button (**…**) holds:

- **Save queue…**, which saves the queue as a playlist file (`.m3u8`).
- **Clear queue**, which empties it.

### Restoring the queue at start

With [Offer to restore the queue](settings.md#playback) on (the default), Solen offers, when it starts, to bring back the queue you had when you closed it. Only a queue of two or more files is kept. **Not now** throws the old queue away.

## What plays next

When the queue finishes and [Repeat](settings.md#playback) is off, [Auto-play next in folder](settings.md#playback) decides whether Solen goes on with other files in the same folder:

- **Sequential** (the default) continues only a numbered run, such as episode 3 to episode 4, and leaves unrelated clips alone.
- **All media** plays the next file in the folder in natural order.
- **Off** stops at the end of what you opened.

**Previous File** and **Next File** (Ctrl+, and Ctrl+.) move through the queue.

## Playlists and streams

Solen opens `.m3u` and `.m3u8` playlist files.

- **Network streams in playlists.** By default a playlist may not point to internet radio or other streams, because a playlist you did not write can send the player to links you did not choose. Those entries are skipped and Solen says how many. Turn on [Allow network streams in playlists](settings.md#security) only for playlists you trust.
- **Streams from your own network.** By default a playlist entry or a dropped link that points to this computer or your home network (such as `http://localhost/…`, `http://192.168.1.5/…` or `http://nas/…`) is not opened. Turn on [Allow streams from your own network](settings.md#security) if you stream from your own media server. A link you paste yourself, or open again from Recent, is always opened.
- **Your own network under Strict.** With [Media isolation](settings.md#security) on Strict (the default), web streams are played by a second player that may reach the internet only. Windows keeps it from this computer, and usually from the devices on your home network too, so a stream from your own server does not play there, whether it came from a playlist, a dropped link or a paste, and whatever Allow streams from your own network says. To play from your own server, choose Relaxed.

## Films split over several files

Some films are split into several MKV files that name each other. [MKV segments](settings.md#playback) decides what Solen does:

- **Combine** (the default) joins the parts on one seek bar, with a mark where each part begins.
- **Autoplay** starts the next part when one ends; each part keeps its own seek bar.
- **Off** plays each file alone.

Solen looks for the other parts only in the same folder. A missing part shows as a mark and is skipped.

## Files that load with a video

With [Load matching files from the folder](settings.md#files) on (the default), opening `Film.mp4` also loads `Film.srt`, a picture and audio named for it, and the folder's cover picture (`cover.jpg`, `cover.jpeg` or `cover.png`). The cover shows for a song, or any file with no picture. Only files in the same folder are loaded.

## Opening files from Explorer

Setup adds Solen to the **Open with** list for the file types you chose. To make Solen the default player for a type, choose it in Windows' Default apps settings.

With [Allow multiple windows](settings.md#window) off (the default), opening another file while Solen is running plays it in the window that is already open. With it on, each file opens its own window.

## File types

Solen's file picker and folder search recognize these types:

- **Video:** MP4, MKV, MOV, WebM, AVI, M4V, MPG, MPEG, TS, M2TS, WMV, FLV, MTS, VOB, OGV, 3GP
- **Audio:** MP3, FLAC, WAV, M4A, AAC, OGG, Opus, MKA, WMA
- **Playlists:** M3U, M3U8
- **Subtitles** (loaded with a video, never on their own): SRT, ASS, SSA, VTT, SUB, IDX, SUP, SMI, MKS, LRC

Setup's Files page ticks the common types and leaves the rest under **More formats**.
