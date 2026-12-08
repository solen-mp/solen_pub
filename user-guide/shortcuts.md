# Keyboard shortcuts and mouse actions

Every action Solen has, with its default shortcut, and how to change them. The groups are the ones on the **Keyboard & mouse** page of Settings. An action marked "none" has no shortcut until you give it one.

[Back to the table of contents](README.md)

## File

| Action | Default shortcut |
|---|---|
| Open file… | Ctrl+O |
| Open folder… | Ctrl+Shift+O |
| Play link or file from clipboard | Ctrl+V |
| Open settings | none |
| Close and delete file | Ctrl+Shift+W |
| Save settings to MKV | none |
| Close window | none |
| Exit Solen | Ctrl+Q |

## Playback

| Action | Default shortcut |
|---|---|
| Play / pause | Space |
| Previous file | Ctrl+, |
| Next file | Ctrl+. |
| Volume up | Up, Mouse Forward |
| Volume down | Down, Mouse Back |
| Mute / unmute | M |
| Repeat: Off / All / One | none |
| Stop | Ctrl+W |
| Shuffle: On / Off | none |
| Next audio track | none |
| Audio earlier | none |
| Audio later | none |
| Reset audio offset | none |

## Seeking

| Action | Default shortcut |
|---|---|
| Seek back | Left |
| Seek forward | Right |
| Seek back (small) | Shift+Left, Wheel Left |
| Seek forward (small) | Shift+Right, Wheel Right |
| Seek back (large) | Ctrl+Left |
| Seek forward (large) | Ctrl+Right |
| Frame back | Q |
| Frame forward | E |
| Seek back (fine) | Wheel Down |
| Seek forward (fine) | Wheel Up |

The seek steps (5, 10 and 60 seconds by default) are set at the top of the Keyboard & mouse page (see [Seek steps](settings.md#seek-steps)). A fine seek is half a second. Wheel Left and Wheel Right are a sideways swipe or a tilt of the wheel, and work only while [Swipe left and right to skip](settings.md#mouse-wheel) is on. When [Zoom with the wheel](settings.md#mouse-wheel) is set to None, the plain wheel zooms instead, and the fine seeks have no default.

## Speed

| Action | Default shortcut |
|---|---|
| Speed down | Ctrl+Alt+Left |
| Speed up | Ctrl+Alt+Right |
| Reset speed | Ctrl+Alt+= |
| A-B loop | L |

## Panels and chapters

| Action | Default shortcut |
|---|---|
| Toggle queue | Ctrl+L |
| Toggle menu bar | Ctrl+M |
| Slim / full control bar | none |
| Customize control bar | none |
| Toggle mini player | P |
| Cycle time readout | none |
| Toggle chapters | C |
| Picture adjustments | none |
| Next chapter | . (period) |
| Previous chapter | , (comma) |
| Toggle properties | I |

## Frames

| Action | Default shortcut |
|---|---|
| Screenshot | S |
| Copy frame number | Ctrl+Shift+F |
| Crop to this frame | X |
| Manual crop | Shift+X |
| Reset crop | Ctrl+X |
| Save view | Shift+Alt+X |
| Edit views | none |
| Next view | Alt+X |
| View 1 to View 8 | none |
| Screenshot + feedback | Ctrl+Alt+F |

## Subtitles

| Action | Default shortcut |
|---|---|
| Show / hide subtitles | V |
| Next subtitle track | none |
| Subtitle earlier | none |
| Subtitle later | none |
| Reset subtitle offset | none |
| Load subtitle file | none |

## Picture

| Action | Default shortcut |
|---|---|
| Cycle aspect ratio | A |
| Rotate video | R |
| Cycle deinterlace | D |

## Zoom and pan

| Action | Default shortcut |
|---|---|
| Zoom in | =, Shift++ (the + key), Ctrl+Alt+Wheel Up |
| Zoom out | -, Shift+_ , Ctrl+Alt+Wheel Down |
| Reset zoom to fit | Ctrl+0 |
| Pan left | Ctrl+Shift+Left |
| Pan right | Ctrl+Shift+Right |
| Pan up | Ctrl+Shift+Up |
| Pan down | Ctrl+Shift+Down |

The wheel's zoom follows [Zoom with the wheel](settings.md#mouse-wheel): with Shift chosen it is Shift and the wheel, with Alt it is Alt and the wheel, and with None the plain wheel.

## Window

| Action | Default shortcut |
|---|---|
| Always on top | none |
| Grow window | Ctrl+Wheel Up |
| Shrink window | Ctrl+Wheel Down |
| Toggle fullscreen | F, F11, Alt+Enter |
| Cancel / close panel | Escape |
| User guide | F1 |

**Escape** does one thing a press: it leaves control bar editing, dismisses a message, closes the side panel, or leaves full screen, in that order.

F11 and Alt+Enter came after the others. If you had already given either of them to another action or to a plugin's command, it stays there, and fullscreen keeps F and the other.

## Keys the menus use

| Key | What it does |
|---|---|
| Shift+F10, or the Menu key | Opens the right-click menu in the middle of the window |
| F10 | Opens or closes the menu bar's first menu (while the menu bar is shown) |
| Alt+F, Alt+P, Alt+V, Alt+A, Alt+S, Alt+W, Alt+T, Alt+H | Open the File, Playback, Video, Audio, Subtitles, View, Tools and Help menus (while the menu bar is shown) |
| Arrows, Enter, Esc | Move through, choose from and close an open menu |
| The keyboard's Play/Pause, Next, Previous and Stop keys | Play or pause, the next or previous file, and Stop, while Solen is in front; from any program while a file is loaded with [Media keys from any program](settings.md#playback) on (see [Media keys and Windows' media controls](window.md#media-keys-and-windows-media-controls)) |

A shortcut you bind yourself to F10, Shift+F10 or Alt and a letter wins over what the menus do with that key: it runs your action while no menu is open. With a menu open, F10 still closes it and the letters still open menus. The Menu key cannot be bound.

## Mouse actions

| Action | What it does |
|---|---|
| Click the picture | Play or pause |
| Double-click the picture | Full screen on or off |
| Drag the picture | Move the window (not in full screen) |
| Right-click | The right-click menu; over the control bar it also offers **Customize Control Bar…** |
| Wheel over the picture | Seek half a second a notch |
| Ctrl + wheel | Grow or shrink the window |
| Ctrl+Alt + wheel | Zoom the picture |
| Swipe sideways, or tilt the wheel | Small seek |
| Mouse Forward and Back side buttons | Volume up and down |
| Point at the seek bar | Preview picture of that frame |
| Click the time on the control bar | Change what the time shows |
| Double-click an empty part of the empty screen | Open a file |

The wheel and the side buttons are shortcuts like any other, and can be changed on the Keyboard & mouse page.

## Changing a shortcut

1. Open **Settings > Keyboard & mouse** (or **Help > Keyboard Shortcuts…**).
2. Find the action and choose **Rebind**.
3. Press the new key or combination, press a side mouse button, or turn the wheel. **Esc** or a click cancels, and nothing changes.

- A new key replaces the action's keys and keeps what the mouse does for it. A new wheel or mouse button replaces all of its shortcuts.
- If another action already had that shortcut, it is taken from that action, and that action's row says so.
- A key that cannot be a shortcut is refused, and the action's own row says **That key can't be bound**.
- **Clear** removes an action's shortcut.
- **Reset shortcuts**, at the bottom of the page, puts every shortcut back. It asks **Reset all shortcuts?** first; press it again within four seconds to confirm. **Reset page**, at the top, puts back the seek steps as well.
- **Search settings** finds a shortcut by its action's name or its keys, and choosing the result goes straight to that action's **Rebind**.
- Plugins' commands are listed under **Plugins** on the same page and can be given shortcuts the same way.

The shortcuts you set are shown beside their commands in the menus.

## Holding a key down

Holding a key repeats seeking, volume, speed, frame steps, the audio and subtitle offsets, zoom, pan and the window size. Other actions happen once a press.
