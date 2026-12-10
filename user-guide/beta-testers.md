# For beta testers

One page for people trying the beta: what it is, how to install it, what to try first, and how to report a problem.

[Back to the table of contents](README.md)

## What the beta is

Solen is in beta, so a few things differ from a finished release:

- **The installer is not signed.** Windows may warn that the publisher is unknown before Setup runs. Download Setup only from where the Solen project publishes it.
- **Solen keeps a diagnostic log.** The beta writes a detailed log on your computer to help find bugs. Nothing is sent anywhere.
- **The Debug page is shown** in Settings, with options for tuning and troubleshooting. See [Debug](settings.md#debug).

More about each is in [About this beta](getting-started.md#about-this-beta).

## Installing

Run `Solen-Setup`. Its first page asks **Who is Solen for?**:

- **For everyone on this PC** (already chosen) needs administrator approval, which Windows asks for when you choose **Next**.
- **Just for me** needs none.

Then Setup shows the license, asks which files to open with Solen, and installs. The first time Solen starts, it asks a few questions about how you want it to look and behave, in a window over the player (all of them can be changed later in [Settings](settings.md), and **Skip** changes nothing). The steps are in [Installing Solen](getting-started.md#installing-solen) and [The first time Solen starts](getting-started.md#the-first-time-solen-starts). To install a newer beta over an older one, see [Updating Solen](getting-started.md#updating-solen): the first start after it shows what is new.

## First things to try

- Open a video or a song with **Ctrl+O**, or drag it onto the window. See [Opening files and streams](opening-files.md).
- Open a folder with **Ctrl+Shift+O** and move through its files with **Ctrl+,** and **Ctrl+.**. See [The queue](opening-files.md#the-queue).
- Try the [control bar](control-bar.md), the [side panel](window.md#the-side-panel), [full screen](window.md#full-screen) and the [mini player](window.md#the-mini-player).
- Right-click the picture to see its [menu](menus.md#the-right-click-menu), and look through the [menu bar](menus.md#the-menu-bar).
- Pick a [theme and accent color](appearance.md), and look at [Settings](settings.md).
- Try the files you actually watch, with their subtitles and audio tracks, and a window made small and large again.

Anything that surprises you, looks wrong or does not work is worth a report.

## Reporting a problem

1. Open the report window with **Ctrl+Alt+F**, which is the default shortcut for **Screenshot + feedback**. You can also use **Help > Report a Problem…** or **Tools > Send Feedback…**. Opening it with **Ctrl+Alt+F** adds a picture of the Solen window at once.
2. Give it a **Title**, a **Category** and a **Severity**, and describe what you expected, what happened instead, and the steps to make it happen again. The details are in [Reporting a problem](troubleshooting.md#reporting-a-problem).
3. Leave **Include system details** ticked, so the report carries the versions and the last lines of Solen's small log. They hold no file names or paths.
4. Choose **Save report**.

The report is saved as one file, `Feedback-`*version*`.solen.html`, in your **Documents** folder. **Nothing is sent from Solen**: send that file to whoever asked you to test.

If it helps, also attach:

- **`solen.log`**, the small log, which holds no file names or paths.
- **`logs\solen-debug.log`**, the detailed log. A line in it can name a file, so look at it first if the name of a file matters to you. If Solen was started again since the problem, the problem is in `solen-debug.log.1`.

## Where Solen keeps things

Solen keeps its settings, logs and other data in `%APPDATA%\Solen`. Paste that into File Explorer's address bar to open it. The settings are in `solen.toml`, the small log is `solen.log`, and the detailed log is in the `logs` folder. The bottom of the Settings window shows the settings file's path, with **Reveal**. What each file holds is in [What Solen keeps on your computer](privacy.md#what-solen-keeps-on-your-computer) and [Logs](privacy.md#logs).

## Uninstalling

Remove Solen from Windows Settings, under Apps. The uninstaller asks whether to keep your settings, plugins and downloaded models (the default) or delete them. Screenshots are never deleted. See [Uninstalling Solen](getting-started.md#uninstalling-solen).
