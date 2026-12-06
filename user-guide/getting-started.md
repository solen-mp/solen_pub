# Getting started

Solen is a media player for Windows. This page covers what to know about the beta, and how to install, update and remove Solen.

[Back to the table of contents](README.md)

## About this beta

Solen is in beta. Three things are different from a finished release:

- **The installer is not signed.** Windows may warn that the publisher is unknown before Setup runs. Download Setup only from where the Solen project publishes it.
- **Solen keeps a diagnostic log.** A beta build writes a detailed log on your computer to help find bugs. Nothing is sent anywhere. See [Logs](privacy.md#logs) for where it is and what it holds.
- **Plugin downloads may change soon.** How plugins and the files they need are downloaded is still being worked on, so the steps in [Plugins](plugins.md) may change in a later version.

## Installing Solen

Run `Solen-Setup` and follow its pages. Setup installs the build made for your PC's processor (ARM or x64).

### Who Solen is for

A first install starts by asking **Who is Solen for?**:

- **For everyone on this PC** (already chosen). Everyone who signs in to this PC can use Solen. This needs administrator approval: when you choose **Next**, Windows asks for it, and Solen goes into Program Files.
- **Just for me**. Only you can use Solen, with no administrator prompt, in your own `AppData\Local\Programs\Solen` folder.

Use the arrow keys or click to choose, then **Next**. If Windows does not get administrator approval, Setup stops without changing anything; run it again and choose **Just for me**. An update does not ask: Solen stays installed the way it is.

### The license

After that, the first page shows the license agreement. Choose **I accept** to go on, or **I don't accept** to leave Setup without changing anything. **Third-party notices** opens the notices for the parts Solen is built from in Notepad.

### First-install questions

A first install asks four pages of questions. You can change every answer later in [Settings](settings.md).

1. **Make Solen yours.** Theme (Windows, Light or Dark), accent color (Blue, Violet, Green, Orange or Windows), and the language Solen plays audio and subtitles in when a file has it. More languages can be added later in [Preferred languages](settings.md#languages).
2. **Open these files with Solen.** Boxes for Video files, Audio files, Playlists, and More formats (less common types such as .ts and .wmv). Solen is added to the **Open with** list for each type you tick. It never makes itself your default player; you choose that in Windows.
3. **The player window.** Whether the controls sit over the picture or in a strip below it, a big or slim control bar, whether the menu bar is shown, what happens when you open a half-watched video again (Ask me, or Go on at once), and whether a thin position bar appears for a moment after you skip while the controls are hidden.
4. **Playing safely.** [Media isolation](settings.md#security) (Strict, recommended, or Relaxed) and whether plugins are allowed.

Then choose **Install**. When it finishes, **Open Solen** starts the player. Solen is also in the Start menu.

### Just for you, or for everyone

A first install asks which you want (see [Who Solen is for](#who-solen-is-for)). You can also say it on the command line, and Setup then does not ask: `/ALLUSERS` installs **for everyone** (Windows asks for an administrator, and Solen goes into Program Files), and `/CURRENTUSER` installs **just for you**, with no administrator prompt.

- Do not start Setup with **Run as administrator** for a just-for-you install. Setup stops and asks you to run it again without.
- If Solen is already installed just for you and you run Setup with `/ALLUSERS`, Setup asks whether to install it for everyone and remove your personal copy. Your settings and plugins are kept.

## Updating Solen

Run the Setup of a newer version. An update shows:

- **Update Solen**, saying which version is installed and which it updates to. Your settings and plugins are kept.
- **New in Solen** *version*, the release notes, when there are any, with **See all changes**.
- **Changes to how Solen works**, only when a default changed or an older setting is converted. Each changed default has a box, and nothing changes for you unless you tick it. Converted settings are listed under **Also updated for you**, and a copy of your old settings is kept beside them as `solen.toml.before-update`. If you change your mind later, use **Use the new defaults** in [Settings](settings.md#the-settings-window).

If Solen is open, Setup asks it to close first.

Setup only installs over an older version. If the same version or a newer one is installed, Setup says so and changes nothing. To reinstall the same version or go back to an older one, uninstall first.

## Uninstalling Solen

Remove Solen from Windows Settings, under Apps. The uninstaller asks one question, **Remove Solen?**, with a choice for your settings, plugins and downloaded models:

- **Keep them** (the default), if you may come back to Solen.
- **Delete them**.

Screenshots are never deleted. If Solen is still open, the uninstaller asks it to close; if it does not, you are asked whether to close it (anything open is closed without saving) or stop the uninstall.

## Silent installs

For an administrator setting up several PCs, Setup accepts these switches:

| Switch | What it does |
|---|---|
| `/VERYSILENT` or `/SILENT` | Install or update with no window and no questions |
| `/CURRENTUSER` | Install just for the signed-in person |
| `/ALLUSERS` | Install for everyone (needs an administrator) |
| `/DIR=`*folder* | Where to install |
| `/ARCH=x64` or `/ARCH=arm64` | Which processor's build to install |
| `/TASKS=`*list* | Which shortcuts to add: `startmenu`, `desktop` |

The uninstaller accepts `/VERYSILENT`, and `/PURGE=1` to delete your settings and data as well (without it, a silent uninstall keeps them).
