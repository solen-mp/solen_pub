# Troubleshooting and feedback

What to do when something does not work, and how to report a problem.

[Back to the table of contents](README.md)

## Reporting a problem

Open the report window with **Help > Report a Problem…**, **Tools > Send Feedback…**, or **Ctrl+Alt+F**. If playback is unavailable, the empty screen also has a **Report a Problem** button.

1. Fill in a **Title** (required), choose a **Category** and a **Severity** (Low, Medium or High; an idea has none), and write a **Description**: what you expected, what happened instead, and the steps to make it happen if you can.
2. Leave **Include system details** ticked to add the Solen and Windows versions, your plugins, and the last lines of Solen's own log. These hold no file names or paths.
3. Add screenshots:
   - When you open the window with **Ctrl+Alt+F**, a picture of the Solen window is added at once. Untick **Only the Solen window** on it to keep the whole screen instead.
   - **Take screenshot** lets you drag a rectangle anywhere on the screen (**Whole screen** takes all of it; **Esc** cancels).
   - **Add image** adds a picture file.
   - Give each screenshot a title and say what to look at. A screenshot's title starts as its window's title, which can be the name of the file that is playing; you can edit it.
4. Choose **Save report**. The report is saved as one file, `Feedback-`*version*`.solen.html`, in your Documents folder.

**Nothing is sent from Solen.** Send the file to whoever asked for it. After saving, **Open folder** shows it, and **New report** starts another.

## Playback is unavailable

If the empty screen says **Playback is unavailable**, the part of Solen that plays media could not start.

- If it says **Strict media isolation couldn't start**, choose **Open Settings** and set [Media isolation](settings.md#security) to **Relaxed**. Relaxed still keeps the player from changing your files or starting programs, but lets it read anything you can.
- Otherwise, restart Solen.
- If that does not help, choose **Report a Problem**.

## A file will not play

The reason stays on the empty screen until something plays, with **Try again**. When a file in the queue will not play, Solen names it and goes on to the next one.

- With [Media isolation](settings.md#security) set to Strict, the player can read only the file it is given.
- A stream from this computer or a server on your home network does not play under Strict, even with [Allow streams from your own network](settings.md#security) on: Windows keeps the stream player from those addresses. Choose Relaxed to play it. See [Playlists and streams](opening-files.md#playlists-and-streams).
- If the file still will not play, [report it](#reporting-a-problem), with the reason Solen gave.

## Some playlist entries were skipped

A playlist may not point to internet streams, or to devices on your own network, unless you allow it. Solen says how many entries it skipped. See [Playlists and streams](opening-files.md#playlists-and-streams).

## No sound, or the wrong speakers

- Check [Output device](settings.md#output) on the Audio page. A device that is not connected shows "(not connected)".
- With [Exclusive mode (WASAPI)](settings.md#output) on, Solen takes the device for itself, and other apps are silent while it plays.
- If [Map Audio](playback.md#map-audio) is on for the file, choose **Turn off mapping** in its window.
- Check that Solen is not muted (**M**) and that the volume is up.

## Subtitles do not look as set

- Font, Color and Bold do not apply to picture-based subtitles; the Subtitles page says so while one is playing.
- Subtitles with their own styling (ASS/SSA) keep it unless [Use my style for styled subtitles](settings.md#subtitles) is on.

## Another program cannot rename, move or delete the playing file

[Lock the playing file](settings.md#playback) (on by default) holds the file that is playing, and the other program gets a "file in use" message naming Solen. Stop the file (**Ctrl+W**), or turn the setting off.

## A write to a video file failed

Your changes are kept. Try the write again from Properties, or discard them there. If the message says the file changed while it played, turn on [Lock the playing file](settings.md#playback). If the write stopped partway, Properties offers to put the earlier version back (see [If a write did not finish](tags-and-metadata.md#if-a-write-did-not-finish)).

## A plugin will not install

- **Its signature does not match**, or it could not be checked: see [Signatures](plugins.md#signatures).
- **Solen could not reach the list of signing keys**: go online and open the plugin again.
- **A folder with the plugin's name is already in the plugins folder** and Solen cannot read it: installing replaces that folder and everything in it.

## A shortcut does nothing

- On **Settings > Keyboard & mouse**, check what the action is bound to. Binding a key to one action takes it from any other, and that row says so.
- While the menu bar is shown, **Alt** with a menu's letter opens that menu, unless you bound that combination to something yourself.
- **Reset shortcuts** puts every shortcut back.

## Putting settings back

- The revert button beside a changed setting puts that one back.
- **Reset page** puts back one page; **Reset everything** puts back everything, plugins' switches and permissions included (see [The settings window](settings.md#the-settings-window)).
- After an update, Solen converts settings an older version wrote the first time it starts, and says so once in a short message. Your old settings are kept beside them as `solen.toml.before-update`.
- An update applies an answer from Setup's pages only when you changed it there, so a setting you changed in Solen stays as you set it.

## Logs

For where Solen's logs are and what they hold, see [Logs](privacy.md#logs).
