# Privacy and your data

What Solen sends over the network, what it keeps on your computer, and where.

[Back to the table of contents](README.md)

## What goes over the network

Solen sends no reports, logs or usage data anywhere. A [problem report](troubleshooting.md#reporting-a-problem) is a file saved on your computer, which you choose whether to share.

Solen connects to the internet only for these:

- **What you play.** A web address you open, or a stream in a playlist (see [Playlists and streams](opening-files.md#playlists-and-streams)). With [Media isolation](settings.md#security) set to Strict, a file on your computer is played with no network at all, and a web stream is played by a separate player that has the network and nothing else.
- **Checking a plugin's signature.** When you open a signed plugin to install it, Solen fetches the list of plugin signing keys from the plugin repository on GitHub. The last list it fetched is kept, and used for a while if the network is down.
- **Plugin downloads.** When a plugin needs files, Solen reads its download list, a public file signed by Solen's author, from GitHub (no account needed) and downloads the files from the sites listed, after asking you (see [Downloads](plugins.md#downloads)).
- **Plugins themselves**, only with a permission for each site, and only while [Allow plugins to use the network](settings.md#plugins) is on.

**Help > User Guide** (or **F1**) hands one fixed address to your web browser, which then does the connecting; Solen sends nothing with it.

## What Windows shows

By default Windows is told nothing of what Solen plays. With [Media keys from any program](settings.md#playback) on (it is off until you turn it on), while a file is loaded Solen tells Windows' media controls the title and whether it is playing, so the media keys work from any program (see [Media keys and Windows' media controls](window.md#media-keys-and-windows-media-controls)). Windows shows that title in its media pop-up, and on the lock screen if the computer is locked while the file is loaded, where anyone at the computer can see it and use Play, Pause, Previous and Next. Turning the setting off clears it from Windows at once.

- The title is the media's own title or the file's name, never its folder or full path, and no picture is sent.
- Nothing goes over the network for it, and Solen keeps nothing of it. When the file is closed or Solen exits, Windows stops showing it.
- [Keep a list of recent files](settings.md#resume) does not change this: the title is shown while the file is loaded, whether or not the list is kept.

## What Solen keeps on your computer

Solen keeps its data in its own folder, `%APPDATA%\Solen` (paste that into File Explorer's address bar to open it). The bottom of the Settings window shows the settings file's path, with **Reveal**.

| What | File or folder | Holds |
|---|---|---|
| Settings | `solen.toml` | The settings, shortcuts and control bar you have changed; anything not listed uses its default |
| Earlier settings | `solen.toml.before-update` (and numbered copies) | Your settings as they were before an update converted them |
| Where you stopped | `resume.toml` | An anonymous fingerprint of each video and a time, never its name or location |
| Each video's choices | `tracks.toml` | Tracks, zoom, loop, crop, timing and named views, under a key made from each file's contents |
| Picture adjustments | `picture.toml` | The adjustments set on each video, to offer them again |
| Recent files | `recent.toml` | The last files you played, **with their names and locations** |
| The last queue | `queue.toml` | The queue Solen ended with, to offer it back |
| What Solen has shown | `welcome.toml` | Whether the first-run questions are still to be asked, which release's What's new you have seen, and the changed defaults still to offer; no setting |
| Logs | `solen.log` and the `logs` folder | See [Logs](#logs) |
| Plugins | `plugins`, `plugin-data`, `plugin-cache` | Installed plugins, their settings and saved data, and their caches |
| Downloaded components | `components` | Files plugins downloaded |
| Safety copies | `journal` | The part of a video file Solen is about to change, until the write is confirmed (see [If a write did not finish](tags-and-metadata.md#if-a-write-did-not-finish)) |

Saved service keys and plugin secrets are kept in the Windows Credential Manager, not in this folder.

Outside the data folder:

- **Screenshots** go to the **Solen** folder in your Pictures folder, unless you choose another [Folder](settings.md#screenshots).
- **Problem reports** are saved in your Documents folder.
- **Next to your videos**, Solen writes a `Film.mkv.solen` file only if you turn on [Keep looked-up info beside my videos](settings.md#files).
- **Video files** are changed only when you confirm a write (see [Tags, metadata and the video file](tags-and-metadata.md)).

### Clearing what Solen remembers

- **Settings > Playback > Forget where I stopped** clears the resume positions.
- **Settings > Playback > Forget how I left each video** clears each video's choices and views.
- Turning off **Keep a list of recent files** empties the Recent list at once; **Clear** on the empty screen does the same.
- **Clear queue** in the queue's **…** menu empties the queue.
- Uninstalling with **Delete them** removes the data folder's contents (screenshots are never deleted).

## Logs

Solen keeps two logs. Neither is sent anywhere; they are there for you to attach to a problem report if you choose.

- **`solen.log`**, beside the settings, is small and holds no file names or paths. Its size is set by [Diagnostic log size](settings.md#debug) (256 KB by default). The last lines of it go into a problem report when **Include system details** is ticked.
- **`logs\solen-debug.log`** is the detailed log. It is written by default in pre-release builds such as this beta, and otherwise only when [Detailed log](settings.md#debug) is set to On. Unlike `solen.log`, a line in it can name a file. When Solen starts, the previous run's log is kept as `solen-debug.log.1`, and a log that reaches 8 MB is rolled the same way. If Solen stops responding, a dump of what it was doing may be saved in the same folder; the newest six are kept.

To stop the detailed log, set [Detailed log](settings.md#debug) to Off; it takes effect the next time Solen starts.
