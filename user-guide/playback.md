# Playing media

Controlling playback: pausing, seeking, speed, sound, subtitles and chapters. Default shortcuts are given in brackets; every one can be changed (see [Keyboard shortcuts](shortcuts.md)).

[Back to the table of contents](README.md)

## Play, pause and stop

- **Play or pause:** click the picture, press **Space**, or use the play button in the middle of the [control bar](control-bar.md).
- **Stop:** **Ctrl+W**, **File > Stop** or **Playback > Stop**. Stopping closes the file and goes back to the empty screen.
- **Previous and next file:** **Ctrl+,** and **Ctrl+.**, or the Previous and Next buttons on the control bar.

## Seeking

There are several ways to move through a file:

| How | What it does |
|---|---|
| Click or drag the seek bar | Jumps to that point |
| **Left** and **Right** | Normal seek, 10 seconds |
| **Shift+Left** and **Shift+Right** | Small seek, 5 seconds |
| **Ctrl+Left** and **Ctrl+Right** | Large seek, 60 seconds |
| Mouse wheel over the picture | Half a second for each notch |
| Swipe sideways with two fingers, or tilt the wheel | Small seek |
| **Q** and **E** | One frame back or forward (playback pauses) |
| Back and Forward buttons on the control bar | Normal seek |

The three seek steps are set on the [Keyboard & mouse](settings.md#keyboard--mouse) page.

### The seek bar

- **Preview pictures.** Pointing at the seek bar shows a picture of that frame, while [Seek thumbnail previews](settings.md#controls) is on (the default).
- **Precision.** [Seek bar precision](settings.md#controls) decides where a click or drag lands: **Keyframe** (the default) is fast, and **Exact** lands on the very frame but is slower on some files. The arrow keys and chapter jumps are always exact.
- **Progress line.** While the controls are hidden, a thin progress line appears for two seconds after a seek, where the control bar sits ([Progress line after a seek](settings.md#controls)).

## Chapters

- **Next and previous chapter:** **.** (period) and **,** (comma), or **Playback > Next Chapter** and **Previous Chapter**. These are dimmed for a file with no chapters.
- **The Chapters panel:** press **C**, choose **View > Chapters**, or use the **Chapters** tab of the [side panel](window.md#the-side-panel). Click a chapter to jump to it.

## Editions

Some MKV files hold more than one edition of a film (for example a theatrical cut and an extended cut). For such a file, the [right-click menu](menus.md#the-right-click-menu) has an **Edition** entry that shows the edition playing and opens a list of them. The one playing is ticked, and the list marks the default edition and any hidden one.

## Speed

- **Speed up and down:** **Ctrl+Alt+Right** and **Ctrl+Alt+Left**, or **Playback > Speed Up** and **Speed Down**. Each step is 0.25×.
- **Back to normal speed:** **Ctrl+Alt+=** or **Playback > Reset Speed**.
- **The Speed control** on the control bar shows the current speed. Click it for a slider from 0.25× to 4×.

## A-B loop

Press **L** (or choose **A-B Loop** in the Playback menu or the right-click menu) to repeat part of a file:

1. The first press sets point A at the current time.
2. The second press sets point B, and playback loops between the two.
3. The third press clears the loop.

Opening another file clears the loop. With [Remember how I left each video](settings.md#each-video) on, a loop is put back when you open that video again.

## Volume

- **Louder and quieter:** **Up** and **Down**, the mouse's Forward and Back side buttons, or **Audio > Volume Up** and **Volume Down**.
- **Mute:** **M**, **Audio > Mute**, or the speaker icon on the Volume control.
- **Maximum volume:** by default the volume stops at 100%, the file's own level. [Maximum volume](settings.md#volume) can raise that to 125% or 150%. Past 100% is louder than the file and can distort or hurt your speakers.
- **Remembering the volume:** with [Remember volume and mute](settings.md#volume) on (the default), Solen opens at the volume you left it at.

## Audio tracks

- Click the **Audio track** control on the control bar to choose a track; choosing one closes the list. Your [preferred languages](settings.md#languages) are listed first. **Shift+click** (or **Shift+Enter**) adds a track to the ones playing, or takes it out, and leaves the list open for the next.
- **Audio > Next Audio Track** steps to the next track. It has no shortcut until you give it one.

### Audio offset

If the sound is out of step with the picture, use **Audio > Audio Earlier** and **Audio Later** (0.1 second a step). **Reset Audio Offset** puts it back, and shows the current offset beside it while there is one. These have no shortcut until you give them one.

## Subtitles

- **Show or hide subtitles:** **V**, or **Subtitles > Turn Subtitles On** or **Off**.
- **Choose a track:** click the **Subtitles** control on the control bar (choosing a track there closes the list, as the audio list does), or open the **Subtitles** panel (under **More** in the [side panel](window.md#the-side-panel)). The panel lists each track with labels such as Default, Forced, SDH, Commentary, Text description, Picture, External and From a plugin, and a **Subtitles off** row. With the keyboard, Tab to a track and press **Enter** to choose it.
- **Subtitle timing:** **Subtitles > Subtitle Earlier** and **Subtitle Later** move the subtitles by 0.1 second. The Subtitles panel has the same **−0.1s**, **+0.1s** and **Reset** buttons and shows the current offset.
- **Load a subtitle file:** **Subtitles > Load Subtitle File…**, the button at the top of the Subtitles panel, or drop the file on the playing video.
- **How subtitles look:** see the [Subtitles settings](settings.md#subtitles). Font, color and bold do not apply to picture-based subtitles.

### How tracks are chosen

Solen picks tracks from your [Preferred languages](settings.md#languages): a file plays in the first of these it has audio in, with that language's forced subtitles when it has them. When it has audio in none of them, it shows full subtitles in one of them. With no languages set, English is used. [Prefer SDH subtitles](settings.md#languages) picks subtitles for the deaf and hard of hearing over plain ones when a file has both.

With [Remember how I left each video](settings.md#each-video) on, the tracks you choose for a video are put back when you open it again.

## Map Audio

**Tools > Map Audio…** opens a window for sending the file's audio channels to the speakers you have. It shows the file and track, your output device, and a grid of the video's channels against your speakers.

- **Quick setups** include **Straight through** (each channel to the speaker of its name, with extra channels folded onto the speakers you have) and **Swap left and right**, plus setups that fit the file's tracks.
- **Remember this for this file** keeps the map for that file.
- **Set as default** uses the map for files that have none saved.
- **Turn off mapping** plays the audio as it is.
- If the audio is passed through to a receiver, it cannot be mapped until it is decoded; the window offers **Decode here and map**.

The related options are in the [Map Audio settings](settings.md#map-audio).

## Resuming where you stopped

With [Remember where I stopped](settings.md#resume) on (the default), reopening a video you stopped partway shows a small bar over the picture, such as **Resume at 41:12 / Start over**, for ten seconds. Set [Reopening a video I stopped partway](settings.md#resume) to **Resume at once** to skip the question. Music is never resumed.

## The time readout

Click the time on the control bar to step through what it shows: elapsed and total time, elapsed time, time remaining, and the frame number.
