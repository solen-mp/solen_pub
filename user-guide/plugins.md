# Plugins

Plugins add features to Solen. Each one runs walled off from the rest of your computer, and can do only what you give it permission to do.

**Beta note:** how plugins and the files they need are downloaded may change soon, so some of the steps below may be different in a later version.

[Back to the table of contents](README.md)

## Where plugins live in Solen

Plugins are managed on the **Plugins** page of Settings. Open it with **Tools > Plugins…**, or from [Settings](settings.md#plugins). At the top of the page:

- **Run plugins** turns every plugin off, or back on, from the next time Solen starts.
- **Allow plugins to use the network** keeps every plugin off the network at once, whatever it was granted.

## Installing a plugin

Plugins come as `.solen-plugin` files from whoever made them. To install one, do any of these:

- On the Plugins page, choose **Install from file…** and pick the file.
- Double-click the file in File Explorer.
- Drop the file on the Solen window.

The **Plugin setup** window opens. It shows:

- **Install** *name*, with its version, its author and its id, and a description.
- The plugin's welcome message, if it has one.
- What it can do (see [Permissions](#permissions)).
- Choices it lets you make before installing, if any, under **Set up**.
- What it brings with it, and what it needs to download (see [Downloads](#downloads)).
- **Turn it on after installing** (ticked), for a plugin that is new to this computer.

Choose **Install**. Some plugins walk you through the same things in steps, with **Back** and **Next**, and show their own settings when the install is done.

While it installs, the window lists each step. **Run in background** hides the window while the install goes on; the Plugins page then shows the install with a **Show** button and the download's progress. **Cancel download** stops a download, and **Try again** retries one that failed. When it is done, choose **Done**, or **Open settings** to go to the plugin.

To update a plugin, install the newer file the same way; the window says **Update**. Installing an older version says **Install older version**.

### Signatures

A plugin's maker can sign it, so Solen can check it has not been changed since. When you open a signed plugin, Solen asks the plugin repository online for the list of signing keys, and shows **Checking its signature…** until it knows.

- **A good signature** is shown in green, and you can install as usual.
- **An unsigned plugin** shows "Unsigned plugin. Only install from trusted sources." Tick **I trust where this file came from**, and the button says **Install anyway**.
- **A signature that does not match** means the package was changed after it was signed. It is blocked, and the window says why, unless [Allow unchecked plugins](settings.md#advanced) is on.
- **If Solen cannot reach the list of signing keys**, the plugin cannot be installed yet. Go online and try again, or turn on Allow unchecked plugins and open it again; the window offers **Open Settings** for that.

## Permissions

A plugin asks for permissions when it is installed. The Plugin setup window lists them:

- **Sensitive permissions**, those that reach beyond the plugin's sandbox, are shown in amber cards under **It can reach beyond its sandbox to**.
- **Standard permissions**, inside its sandbox, are folded under a **Show** button.

Switching a plugin on gives it its standard permissions. Each sensitive permission is asked for separately: on the plugin's card, choose **Allow…**, and Solen asks **Grant a sensitive permission?**, with **Not now** and **Grant**. Grant it only to a plugin you trust.

On a plugin's card, point at a standard permission, or reach it with Tab, to see what it allows. You can **Revoke** a permission, or allow it again. If a plugin is updated and asks for something new, its card says so and asks again.

A plugin that needs a site on the internet has a permission for each site, shown on its card, and needs [Allow plugins to use the network](settings.md#plugins) on as well.

A plugin can also be given access to folders of your choosing, with **Add folder…** on its card, and **Remove** beside each folder to take it back.

## Downloads

Some plugins need more files to work, such as a program or a model. These are downloaded from the sites in Solen's download list, a public list signed by Solen's author, and Solen checks each file before anything uses it.

- **When installing:** the Plugin setup window says what the plugin needs and its size, with a box to **Download what it needs after installing**. Untick it to download later.
- **When a plugin asks later:** Solen asks **Download for the plugin** *name***?**, listing each file and its size, with three answers:
  - **Download** downloads them this once.
  - **Always allow** lets the plugin download without asking.
  - **Not now** stops what it was doing.
- A plugin you have allowed to download says **Downloads what it needs without asking.** on its card. **Ask first** takes that back.
- A plugin whose files are missing says **Not downloaded yet**, with a **Download** button.

### Components

The files plugins download are listed under **Components** on the Plugins page, with the space they take and which plugin uses each.

- **Download** or **Finish download** fetches a missing or incomplete one.
- **Repair** downloads a damaged one again.
- **Delete** removes one, after asking. Solen downloads it again if something needs it. A component that is downloading is not deleted: cancel the download first.
- **Delete unused** removes every component no installed plugin uses, after asking. It keeps one that is downloading, and one that a plugin being installed uses, even if it was in the list it asked about.
- **Check downloaded files** reads each file again to make sure it is still the one Solen downloaded.

## Managing installed plugins

Each installed plugin has a card under **Installed**. Click the card to see its details. A card has:

- the plugin's name, version and description, how many permissions it has, and how many are sensitive;
- a switch to turn it **On** or **Off** at once;
- its permissions, under **Beyond its sandbox** and **Standard permissions**;
- the commands it **Adds to the Tools menu**;
- its author, in the plugin's own words;
- **Clear cache**, which empties the plugin's cache;
- its own **Settings**, when it has any;
- **Remove…**.

## Using plugins

Depending on what it does, a plugin can add:

- commands to the **Tools** menu and the right-click menu, after a line, sometimes in a submenu of their own;
- controls to the [control bar](control-bar.md#every-control);
- a panel, which opens in the **Plugins** tab of the [side panel](window.md#the-side-panel) (under **More**);
- commands that can be given shortcuts, listed under **Plugins** on the [Keyboard & mouse](shortcuts.md#changing-a-shortcut) page;
- options that the Settings search finds.

A plugin's commands are marked with a plug icon. If a plugin is paused or has stopped, its commands are marked with an alert, and so is **Tools > Plugins…**.

## Removing a plugin

On the plugin's card, choose **Remove…**. Solen asks **Remove** *name***?**: its files and permissions are removed, and it stops (if it is in the middle of something, it finishes that first). Turn on **Also delete its settings and saved data** to remove those too. Choose **Remove**, or **Keep it** to change your mind.

## Keys for online services

At the bottom of the Plugins page, under **Advanced**:

- A **key** for each online service that plugins may be allowed to use. Type or paste it and choose **Save**; **Clear** asks for a second press before it removes the key.
- **Folders: Plugins**, with **Reveal**, opens the folder plugins are kept in.

## If a plugin cannot run

If the Plugins page says this build has no plugin runtime, plugins are listed but will not load in this version of Solen.
