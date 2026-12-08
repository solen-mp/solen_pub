# Picture and video

Changing how the picture looks: cropping, shape, turning, zooming, color adjustments, saved views and screenshots.

[Back to the table of contents](README.md)

## Cropping

Cropping trims black bars or any part of the picture you do not want to see.

| Command | Default key | Where |
|---|---|---|
| **Crop to This Frame** | X | Video menu, right-click menu |
| **Manual Crop…** | Shift+X | Video menu, right-click menu |
| **Reset Crop** | Ctrl+X | Video menu, right-click menu |

- **Crop to This Frame** looks at the frame on screen and trims the black bars it finds. It works on files on your computer, not on streams.
- **Reset Crop** shows the whole frame again.
- How each video starts is set by [Crop](settings.md#video) in Settings: **Original** shows the full frame, **Auto** trims letterbox bars. The menu commands change only the video that is playing; the next one starts as Settings say.

### Manual crop

**Manual Crop…** puts a selection over the picture:

- Drag to select the area to keep. Drag a corner to resize it, or an edge to move it.
- The arrow keys move it (with Shift, in bigger steps).
- The buttons along the bottom pick a fixed shape, **Any** for any shape, and **Turn** to turn the shapes between landscape and portrait. Number keys pick the shapes, **0** is any shape, **O** turns them, and **C** centers the selection.
- **Apply** (or **Enter**) crops; **Cancel** (or **Esc**) leaves the picture as it was.

## Aspect ratio

Press **A** or choose **Aspect Ratio** (Video menu or right-click menu) to step through Fit, Fill, Stretch, 16:9, 4:3 and 21:9. The choice applies to the video that is playing.

## Rotating

Press **R** or choose **Rotate 90°** to turn the picture a quarter turn clockwise.

## Deinterlacing

Press **D** or choose **Deinterlace** to step through Auto, On and Off, for interlaced video. The choice applies to the video that is playing.

## Zoom and pan

| Action | Default |
|---|---|
| Zoom in | **=** (or **+**), or Ctrl+Alt with the wheel up |
| Zoom out | **-**, or Ctrl+Alt with the wheel down |
| Reset zoom to fit | **Ctrl+0** |
| Pan left, right, up, down | **Ctrl+Shift** with an arrow key |

Six zoom steps double the picture's size. Each pan step moves the picture a twentieth of the window. Which modifier the wheel needs to zoom is set by [Zoom with the wheel](settings.md#mouse-wheel).

## Picture adjustments

Open **Video > Picture Adjustments…** or the **Picture** tab (under **More** in the [side panel](window.md#the-side-panel)). It has sliders for **Brightness**, **Contrast**, **Saturation**, **Hue** and **Gamma**, and its heading says **Original** or **Adjusted**.

- **Auto** measures the frame on screen once and sets brightness, contrast and saturation.
- **Continuous Auto** keeps measuring about every half second while it is on.
- **Reset** beside a slider's number puts that one back. So does a double-click on its name, or **Delete** on the slider.
- **Reset all** puts every slider back.
- **Save into the file** writes the adjustments into an MKV or WebM file, so they come back with it (see [Saving your settings into the video file](tags-and-metadata.md#saving-your-settings-into-the-video-file)). It is available only for a file that can hold them. When nothing is adjusted and the file already holds saved adjustments, the button reads **Remove from the file** and takes them out.

When you play a video again, Solen offers the adjustments you set on it before. They are never applied without your yes, and never offered for another video.

## Named views

A view is a way of showing one video, kept under a name: its crop, its turn, its zoom and its pan. A video can have up to eight views.

| Command | Default key | Where |
|---|---|---|
| **Save View** | Shift+Alt+X | Video menu, right-click menu |
| **Next View** | Alt+X | Video menu, Views control on the control bar |
| **Edit Views…** | none | Video menu, right-click menu |
| **View 1** to **View 8** | none | Video menu and right-click menu, under **Views** |

- **Save View** keeps how the picture looks now as a new view.
- **Views** (in the Video menu and the right-click menu) lists the video's views by name.
- **Edit Views…** opens [Properties](tags-and-metadata.md#the-properties-panel), where each view can be renamed or deleted.

Views are kept on this computer while [Remember how I left each video](settings.md#each-video) is on. For an MKV or WebM video, they can also be written into the file (see [Named views in the file](tags-and-metadata.md#named-views-in-the-file)).

## Screenshots

Press **S**, or choose **Screenshot** (File menu or right-click menu), to save the frame on screen.

- Screenshots go to a **Solen** folder in your Pictures folder, unless you choose another [Folder](settings.md#screenshots).
- They are saved as JPEG (quality 90) by default, or as PNG. See the [Screenshot settings](settings.md#screenshots).
- Subtitles that are showing are in the screenshot. Solen's controls never are.

**Copy Frame Number** (Ctrl+Shift+F, or the right-click menu) copies the number of the frame on screen.

## HDR and picture quality

- [HDR passthrough](settings.md#video) sends HDR video to an HDR display as it is. A display that is not HDR gets it tone-mapped, as set by [Tone-mapping](settings.md#video).
- [Picture quality](settings.md#video) trades sharpness when the video is scaled against graphics power.
- [Ambient fill](settings.md#appearance) fills the bars around a video with a soft blur of the picture instead of black.
