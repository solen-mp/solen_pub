# Tags, metadata and the video file

What Solen shows about a file, how to edit its tags, and everything that can write into a video file. Solen never changes a video file without asking you first and showing every change it will make.

[Back to the table of contents](README.md)

## The Properties panel

Open Properties with **I**, **View > Properties**, **Properties** in the right-click menu, the Properties button in the title bar, or the **Properties** tab of the [side panel](window.md#the-side-panel). It has small tabs:

- **Overview**: the main facts about the file, with its cover picture, and its [named views](#named-views-in-the-file).
- **Tracks**: the file's tracks. A **Filter tracks** box narrows the list.
- **Chapters**: the chapter list.
- **Credits**: cast and crew. The tab is there when the file has credits, and while Properties is being edited, so the first can be added.
- **Tags**: the file's tags.
- **File**: facts about the file itself, such as its size and dates.

## Which files can be edited

Solen can edit Matroska and WebM files (.mkv, .mka, .mks and .webm). For other files, Properties shows information only.

## Editing a file's tags

1. Choose **Edit** at the top of Properties. (To edit a single row instead, right-click the row's name.)
2. Change the fields you want. While editing you can:
   - change, paste or remove the **cover picture** (**Paste**, **Choose file…**, **Remove**), on the Overview tab;
   - turn a track's flags on or off, on the Tracks tab: Default, Forced, SDH, Commentary, Original language, Visually impaired and Text descriptions;
   - rename a chapter, change its time, set it to where the video is now, delete it, or choose **Add chapter here**, on the Chapters tab;
   - add an actor (with a character, if you like) or a crew member, on the Credits tab;
   - add a tag from a list of known tags, or one with a name of your own, and delete a tag, on the Tags tab.

   If Solen refuses something you add (a tag with no value, for example), it says why and leaves what you typed in the form, so you can correct it.
3. Choose **Save** to review and write the changes, or **Cancel** to drop them.

If the side panel is popped out into its own window, closing that window while editing ends the editing, as closing the panel does, and Solen asks before writing anything.

Nothing is written while you edit. Your changes are held until you save or cancel.

## Writing changes to the file

When you save, Solen asks **Write changes to** *file***?** and lists every change.

- **Write changes** writes them. The file is changed in place, and what each change replaces is kept, so that a write that stops partway can be undone (see [below](#if-a-write-did-not-finish)).
- **Discard changes** throws your changes away.
- **Keep editing** goes back to Properties with your changes still there.

Pressing Enter by accident chooses Keep editing, not Write.

When the write is done, Solen says how many changes it wrote. If it fails, your changes are kept: you can try the write again from Properties, or discard them there. If the file was changed by another program while it played, Solen suggests turning on [Lock the playing file](settings.md#playback).

If the file no longer has a track, edition or attached file that your changes are about (another program rewrote it, or another file now has its name), Solen writes nothing and says so, because the rest of your changes may not be about the file you reviewed. Discard the changes and make them again.

Sometimes Solen cannot write your changes at all, and says so instead of asking: for example, when a plugin has staged a different value for the same tag, or the player reports a different file from the one Solen opened. Your changes are kept then too. Properties says why they were not written, with **Drop them** under the note to throw them away. When Properties can still edit the file (a plugin's value in the way, for example), you can change them instead: choose **Edit**, change them, and choose **Save** to try again. When it cannot (another file reported, for example), the note offers only **Drop them**. Closing Solen with such changes offers only **Discard and close** and **Don't close**.

A plugin that edits tags asks through the same question, naming itself, and nothing it staged is written until you choose **Write changes**.

## If a write did not finish

If Solen was stopped in the middle of writing to a file (by a crash or a power cut, for example), Properties says so the next time you open that file, with two buttons:

- **Restore the previous version** puts the file back as it was before the write.
- **Keep this one** keeps the file as it is.

Solen keeps the safety copy for 30 days by default ([Keep unfinished edit journals](settings.md#debug)).

## Closing with unwritten changes

If you close Solen while Properties holds changes you have not written, Solen asks **Write your changes to** *file* **before closing?**, with **Write changes**, **Discard and close** and **Don't close**.

If you open another file while changes to the first are unwritten, Solen keeps them for you. Properties then says so, with **Drop them** to throw them away. To write them, open that file again.

## Saving your settings into the video file

Solen remembers the crop, offsets, loop, picture adjustments and views you set for a video on this computer. **File > Save Settings to MKV…** writes them into the video file instead, so they go with the video wherever it goes.

1. Choose **File > Save Settings to MKV…** while an MKV or WebM video is playing.
2. Solen asks **Save settings into** *file***?**, with a box, all ticked, for each thing there is to save:
   - a crop you drew (it is also kept as a view named **Saved crop**);
   - the audio offset and the subtitle offset;
   - the A-B loop;
   - the picture adjustments;
   - the named views.
   It can also offer to remove settings saved in the file before.

   An offset is saved on one of the file's own tracks. If the audio or subtitle track playing was loaded from a separate file (or none is chosen), that offset is not listed, and the question says why.
3. Untick what you do not want, and choose **Review changes**. The usual [write question](#writing-changes-to-the-file) lists every change before anything is written.

A crop rule such as Auto or 16:9 is not saved this way; only a crop rectangle you drew is.

When you open a video that carries these settings, Solen uses them while [Use the settings a video carries](settings.md#files) is on (the default).

The Picture tab's **Save into the file** button saves the picture adjustments the same way, with only the picture ticked. With nothing adjusted, it reads **Remove from the file** when the file holds saved adjustments, and removes them the same way.

## Named views in the file

The [named views](picture.md#named-views) of a video are kept on this computer. In Properties, the Overview tab shows them in a **Views** card, headed **Views · Embedded** when the file holds the same views, or **Views · Not embedded** when it does not. While editing, each view can be renamed or deleted there, and **Save into the file** writes them into an MKV or WebM file.

With [Ask to write views to the video file](settings.md#each-video) on (the default), Solen asks **Write views to the video file?** when you close it after making, renaming or deleting views that the file does not hold:

- **Write views** goes on to the usual write question.
- **Never for this video** stops asking for that video.
- **Not now** closes without writing.

## Looking up a film

When a plugin that can look up films is running, **Tools > Look Up Metadata…** asks it about the playing file. Solen shows the matches it finds to pick from, then the changes it proposes, each with a box. Changes for which the file already has a value start unticked. Nothing is written until you choose **Write changes**.

With [Keep looked-up info beside my videos](settings.md#files) on, a lookup plugin can also save what it found in a small `Film.mkv.solen` file beside the video, and Solen reads it when the video opens. It is off by default.
