# The player window

The window, its title bar, the side panel, full screen and the mini player, and how Solen appears in the taskbar and the system tray.

[Back to the table of contents](README.md)

## The title bar

Solen draws its own title bar. From right to left it has **Close**, **Maximize** (or **Restore Down**), **Minimize**, a **pushpin** that keeps Solen [on top](#always-on-top), and a **Settings** button. While something plays, it also has **Properties** and **Queue** buttons, which open those tabs of the [side panel](#the-side-panel).

The Settings button is always there on the empty screen. While a video plays, it is there only when [Show Settings in the title bar](settings.md#controls) is on (the default).

## Moving and resizing

- **Move the window** by dragging its title bar, or by dragging anywhere on the picture (except in full screen).
- **Resize** by dragging an edge or a corner. With [Lock aspect while resizing](settings.md#window) on (the default), the window keeps the picture's shape as you drag.
- **Grow or shrink the window** from its center with **Ctrl** and the mouse wheel.
- **The size a video opens at** is set by [Size on open](settings.md#window): the same window area for every video (Same area, the default), the largest that fits the screen, or the video's actual size.
- **Where the window opens.** With [Remember where the window was](settings.md#window) on (the default), Solen reopens where it was closed, on the same screen, maximized if it was.

The smallest the window can be is 480 by 270 pixels.

## Snapping

Point at the **Maximize** button to get the Windows 11 snap layouts, as on any other window. Windows+Up maximizes the window. [Lock aspect while resizing](settings.md#window) leaves a window snapped to a side or a corner alone.

## Always on top

Click the **pushpin** in the title bar, choose **View > Always on Top**, or turn on [Always on top](settings.md#window) to keep Solen above other windows. Click it again to stop.

## Full screen

- Press **F**, **F11** or **Alt+Enter**, double-click the picture, choose **View > Fullscreen**, or use the Fullscreen control on the control bar.
- Press **Esc** or one of those keys again, or choose **View > Exit Fullscreen**, to leave full screen.

**Esc** does one thing a press: it first leaves control bar editing, then dismisses a message on screen, then closes the side panel, and then leaves full screen.

## The mini player

The mini player is a small window for keeping a video playing while you do something else.

- Press **P**, choose **View > Mini Player**, or use the **Mini player** control on the control bar.
- Drag the picture to move it. It snaps to the edges of the screen.
- It stays above other windows.
- Its title bar has one button, **Back to the normal window**. Pressing **P** again, or choosing **View > Exit Mini Player**, does the same.

## The side panel

The side panel opens at the right of the window. Its tabs are **Chapters**, **Queue**, **Properties** and **More**, which holds **Subtitles**, **Picture** and **Plugins**. Chapters, Properties, Subtitles and Picture are dimmed when nothing is playing.

- Open a tab with its shortcut (**C** for Chapters, **Ctrl+L** for the Queue, **I** for Properties), from the View menu, or from its control on the control bar.
- **Esc** closes the panel.
- Drag the panel's left edge to make it wider or narrower. Double-click the edge to put the default width back. With the keyboard, Tab to the edge, then use Left and Right; Home puts the default width back.
- **Pop out the panel** (the button at the top right of the panel) puts it in a window of its own. In that window, a pushpin keeps it on top, and **Dock to the player** puts it back. Closing that window while Properties is being edited asks about your changes, as closing the panel does.
- With [Panels grow the window](settings.md#window) on, opening the panel widens the window instead of covering the picture, and a long list makes the window taller instead of scrolling. This does not apply when the window is maximized, in full screen or in the mini player.

The tabs are described in [The queue](opening-files.md#the-queue), [Chapters](playback.md#chapters), [The Properties panel](tags-and-metadata.md#the-properties-panel), [Subtitles](playback.md#subtitles), [Picture adjustments](picture.md#picture-adjustments) and [Plugin panels](plugins.md#using-plugins).

## The menu bar

The menu bar has the File, Playback, Video, Audio, Subtitles, View, Tools and Help menus (see [Menus](menus.md)).

- Show or hide it with **Ctrl+M**, **View > Hide Menu Bar** (or **Show Menu Bar**), or [Show menu bar](settings.md#controls).
- **F10** opens the first menu, and **Alt** with a menu's letter opens that menu. Hold **Alt** to see the letters underlined.
- When the window is too narrow for every menu, the ones that do not fit are under a **…** button.

## The controls and the pointer

Over a playing video, the title bar, the menu bar and the control bar fade away when the pointer is still, and come back when it moves. The pointer hides with them. [Auto-hide delay](settings.md#controls) sets how long they wait (1.5 seconds by default, or Never). Keyboard shortcuts do not bring them back.

With [Title, menu and control bars](settings.md#controls) set to **Outside the video**, the bars sit on strips of their own that never fade, and the window grows by the strips so the picture keeps its size. That applies only with the control bar along the bottom, and not in a small window, full screen or the mini player. On the control bar's strip, where there is no control, dragging moves the window as dragging the picture does, and the mouse wheel does what it does over the picture.

## The taskbar and Alt+Tab

- Pointing at Solen's taskbar button shows a preview with **Previous**, **Play/Pause** and **Next** buttons under it. They are dimmed while nothing is loaded.
- The taskbar button fills with the playing file's progress.
- The taskbar preview and the Alt+Tab view show the video that is playing.

## Media keys and Windows' media controls

The keyboard's **Play/Pause**, **Next**, **Previous** and **Stop** keys work while Solen's window is in front.

To have them work from any program, turn on [Media keys from any program](settings.md#playback) (off by default). Windows then shows the file's name in its media pop-up and on the lock screen, which is why it is off until you choose it. With it on, while a file is loaded, Solen takes part in Windows' media controls:

- The media keys work even when another program is in front. Windows sends them to the program that is playing, so they do not take the keys away from another player you are using.
- Windows' media pop-up (its media flyout, which opens beside the volume when you press a media key or a volume key) shows Solen, the title and whether it is playing, with Previous, Play or Pause, and Next buttons.
- The title is the media's own title, or the file's name when it has none; never its folder. For a web stream with no title it is the last part of the address.

Turning the setting off takes effect at once: Windows stops showing Solen, and the media keys again work only while Solen is in front. With nothing loaded, Solen leaves the media controls either way. What Windows shows, including on the lock screen, is described under [What Windows shows](privacy.md#what-windows-shows).

## The system tray

Solen puts an icon in the notification area of the taskbar.

- **Left-click** it to show or hide Solen. A double-click counts as one click.
- **Right-click** it for the tray menu: Play or Pause, Previous, Next, Stop, Mute or Unmute, Repeat, Open File…, Show Solen and Exit. Play and Stop are dimmed when nothing is loaded.

[Tray menu style](settings.md#window) chooses between this text menu and a compact bar of icons.

## Several windows

With [Allow multiple windows](settings.md#window) off (the default), opening a file while Solen is running plays it in the open window. Turn it on to give each launch its own window.

## Closing Solen

- **Ctrl+Q** or **File > Exit** quits Solen.
- The title bar's **Close** button or **Alt+F4** closes the window, which closes Solen. If a plugin has a window open on its own, Solen keeps running for it.
- **Ctrl+W** only stops the file and goes back to the empty screen.

If you have unwritten changes in [Properties](tags-and-metadata.md#the-properties-panel), Solen asks whether to write them before it closes.
