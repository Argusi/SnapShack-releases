# SnapShack

A fast photo browser for Windows. Point it at a folder and flip through years of photos — JPG, PNG, TIFF, HEIC, WebP, RAW files from Nikon, Fujifilm, Canon, Sony and most other cameras, DNG and Photoshop files, 3D models and your videos too — without waiting. Rate and find the good ones, compare them, print them, and send the one you want to your editor.

![SnapShack showing a folder of photos as thumbnails, with stars, color labels and video, GIF and ON1 badges, and the folder tree on the left](docs/main-window.png)

> [!IMPORTANT]
> **Microsoft Defender or SmartScreen may now and then warn about SnapShack.** That's a false alarm: SnapShack has no malicious code. SnapShack is code-signed (the publisher shows as Bruce David Maloney), but a new signature has to build up trust with Microsoft first, and until it has, Defender's machine-learning check (detection names ending in `!ml`) can still distrust a new download. See [Install](#install) and the guide's [Updates](GUIDE.md#updates) section for how to let it run. If you'd like a second opinion first, upload the download to [VirusTotal](https://www.virustotal.com).

**Contents:** [Install](#install) · [Getting started](#getting-started) · [Browsing](#browsing) · [The viewer](#the-viewer) · [Ratings and search](#ratings-labels-and-search) · [Compare](#comparing-photos) · [Calendar and map](#calendar-and-map) · [Slideshow](#slideshow-and-screen-saver) · [Videos](#videos) · [3D models](#3d-models) · [Printing](#printing) · [Editors and export](#editors-export-and-copy) · [Organizing](#organizing-your-files) · [Shortcuts](#keyboard-shortcuts) · [Supported files](#supported-files)

## Install

Each release on [Releases](https://github.com/Argusi/SnapShack-releases/releases) comes two ways. Both are the same SnapShack; pick one.

- **Setup:** download `SnapShack-<version>-win-x64-setup.exe` and run it. It installs SnapShack just for you into `%LocalAppData%\Programs\SnapShack` and adds it to the Start menu.
- **Portable:** download `SnapShack-<version>-win-x64.zip`, unzip it into any folder and run `SnapShack.exe`.

Neither needs admin rights or a .NET install. SnapShack is code-signed, but while its signature is new, the first time you run it Windows SmartScreen may still say "Windows protected your PC". Click **More info**, then **Run anyway**. If Defender removes it instead, see the guide's [Updates](GUIDE.md#updates) section.

Updates come from inside the app: **? → Check for updates** (SnapShack also checks once a day and asks before downloading anything).

## Getting started

1. Pick a folder in the tree on the left, or click **Open folder…** (Ctrl+O).
2. Double-click a photo to view it. **←** and **→** flip, **Esc** goes back to the grid.
3. Right-click a photo for everything else: rate it, compare, print, export, or **Open in…** your editor.

This page is a tour of what SnapShack does. The full [guide](GUIDE.md) has every detail; in the app, **F1** (or **? → How to use SnapShack**) opens it and **? → What's new** opens the [changelog](CHANGELOG.md).

## Browsing

The first visit to a folder makes a thumbnail of every photo, the ones on screen first. RAW files show the camera's own preview instead of being decoded, so a folder of NEFs fills in in seconds. After that the folder opens instantly, and only new or changed photos are redone. The grid only draws what's on screen, so 50,000 photos scroll as smoothly as 50.

- **Sort** by name or by the date the photo was taken, either way round (**View ▾**).
- **Include subfolders** shows a whole tree of folders as one list: sort it by date to see a year at a glance.
- **Folder tiles** show the subfolders as tiles with a photo from inside; double-click to go in, **Backspace** to come back up.
- **Favorites** keep the folders you use most at the top of the tree (**Ctrl+D** adds the open folder).
- **Stacks:** a RAW, its JPEG and your edits with the same name show as one tile with a **⧉** badge, and the viewer has a strip to flip between versions.
- **Types** shows only some kinds of files, say just RAWs or just videos.
- **Badges** tell you what a tile is (RAW, PSD, HEIC, GIF, 3D, ▶ 0:34 for a video) and **ON1** marks photos you've edited in ON1 Photo RAW.
- The grid **keeps up with the folder**: when your editor saves a new file next to the original, it appears straight away.
- **ⓘ** (or **I**) shows the selected photo's date, camera, lens and exposure beside the grid.

![Folder tiles: each subfolder as a tile with a photo from inside it](docs/folder-tiles.png)

More: [Browsing folders](GUIDE.md#browsing-folders), [Stacks](GUIDE.md#stacks).

## The viewer

Double-click a photo, or select it and press **Enter**.

![The viewer with the info panel open: date taken, size, camera, lens, rating, label and keywords](docs/viewer.png)

- **Flip** with the mouse wheel or the arrow keys. The photos either side are already loaded, so flipping is instant.
- **Zoom** with Ctrl + mouse wheel around the pointer, drag to look around, **Z** or a double-click for 100%, **F** for fullscreen. Zooming in past the preview loads full resolution in place.
- **Info** (**I**) shows when it was taken, the camera and lens, shutter speed, aperture, ISO, GPS, artist and copyright.
- **Check exposure and focus:** **H** for a histogram, **J** to blink blown highlights and blocked shadows, **P** to paint the sharpest edges green so you see where focus landed, and hold **L** for a round 100% loupe under the pointer.
- **Animated GIFs** play and loop.
- **RAW files keep the look your camera gave them.** SnapShack shows the camera's own preview, and when it has to decode the RAW (zooming in on a Fujifilm file, say) it matches that decode to the camera's look, even when you underexpose to protect highlights.
- **Colors are matched to your monitor's profile**, and the profile inside each photo (Adobe RGB, Display P3, ProPhoto) is honored.

More: [The viewer](GUIDE.md#the-viewer), [RAW files](GUIDE.md#raw-files), [Color](GUIDE.md#color).

## Ratings, labels and search

Press **1** to **5** for stars (**0** clears them) and **6**, **7**, **8**, **9** for a Red, Yellow, Green or Blue label, the same keys as Lightroom, in the grid, the viewer, Compare or a slideshow. With several photos selected, one key rates them all. **View ▾ → Rating** and **Label** then show only, say, ★★★★ or more.

Ratings are saved in a standard `.xmp` sidecar next to the photo, the one ON1, Lightroom and Bridge read: SnapShack never writes to the photo file itself, and ON1 or Lightroom settings already in a sidecar are kept. Ratings already in your photos (from Lightroom, Bridge or Windows) show too.

**Search** (**Ctrl+F**) finds photos by file name, folder, camera, lens, keyword or year. Every word must match; `"exact phrase"`, `-word` to leave out, `1995-1999` for a range of years and `2019-06` for a month all work. Turn on Include subfolders on your top folder to search the whole archive.

![A search for "lake" finding photos by keyword and by name](docs/search.png)

More: [Ratings and labels](GUIDE.md#ratings-and-labels), [Searching](GUIDE.md#searching).

## Comparing photos

Select 2, 3 or 4 photos (Ctrl+click) and press **C** to see them side by side. Zooming and panning are linked, so every photo follows to the same spot, and **Z** shows them all at 100%: the quickest way to pick the sharpest of a burst. Click a photo and press a rating key to star the keeper.

![Two photos side by side in Compare, each with its stars and label](docs/compare.png)

More: [Comparing photos](GUIDE.md#comparing-photos).

## Calendar and map

**Calendar** (**D**) shows your photos by the date they were taken: years with a bar for each month, then a year's months, then a month as a calendar page with a picture on each day. Click a day to see its photos. **On this day** (**Shift+D**) shows what you took on today's date in earlier years.

![The Calendar showing the months of 2014, each with a sample photo and how many photos were taken](docs/calendar.png)

**Map** (**M**) puts every photo that recorded where it was taken on an OpenStreetMap map, grouped into numbered circles that split up as you zoom in. Click one to see those photos. Both show what the grid shows, so a search or a rating filter narrows them down.

More: [Calendar](GUIDE.md#calendar), [Map](GUIDE.md#map).

## Slideshow and screen saver

Press **S** for a full-screen slideshow with a soft fade, starting from the selected photo. **Space** pauses, **← →** step, **↑ ↓** change the timing, and the rating keys work, so a slideshow is also a quick way to pick favorites.

SnapShack can also be your **Windows screen saver**: a random slideshow of the folders you choose, on every monitor. Set it up in **⚙ Settings → Screen saver**.

More: [Slideshow](GUIDE.md#slideshow), [As the screen saver](GUIDE.md#as-the-screen-saver).

## Videos

Clips from old camcorders to today's phones sit in the grid with your photos, showing their length, and sort by the date they were filmed. Open one like a photo: nothing plays until you press **Space**.

![A video paused in the viewer, with the play button, seek bar, speed and volume](docs/video.png)

- Scrub with the seek bar, **Shift+← →** to jump 5 seconds, **,** and **.** to step a frame.
- Hold the mouse button on a playing video for 2×, or **Shift + wheel** for 0.25× to 4×; the sound keeps its pitch.
- **Ctrl+C** copies the frame you're on as a picture, like a screenshot without the framing.

More: [Videos](GUIDE.md#videos).

## 3D models

3D printing files sit with your photos too, with a **3D** badge. **3MF** projects from Bambu Studio, PrusaSlicer and other slicers show the plate picture saved inside them, and a project with several plates gets a strip to flip through them. **STL**, **OBJ**, **PLY** and **glTF/GLB** files are drawn, in their own colors if they have any, and zooming in draws them again sharp from the mesh.

More: [3D models](GUIDE.md#3d-models).

## Printing

**Ctrl+P** lays the selected photos out on pages at your printer's real paper size.

![The Print window: four photos in cells on a landscape Letter page, the photo strip on the left and the printer, paper and margins on the right](docs/print.png)

- **Drag** photos on from the strip, resize them by a corner, and they snap into line with the margins and each other.
- **Cells** lay a page out as 1, 2, 4, 6 or 9 per page, or your own grid, with empty cells as slots to drop photos into. **Crop to fill** and **Turn to fit** make each photo as big as it can be.
- **Exact sizes:** type 5x7 and the photo prints exactly that size. **Duplicate** fills a sheet with wallet prints.
- The **ppi badge** on each photo says whether it will print sharp (green), a little soft (amber) or soft (red).
- RAW files print from full resolution, never the small preview. **Undo** covers every change, and your layout stays until SnapShack closes.

More: [Printing](GUIDE.md#printing).

## Editors, export and copy

- **Open in your editor:** right-click → **Open in ON1 Photo RAW** (or PhotoCraft, Photoshop, Lightroom, or any program you add), or **Ctrl+E** for the first one. SnapShack finds the editors you have installed.
- **Export** (**Ctrl+Shift+E**) saves copies as JPEG, TIFF (8 or 16-bit), PNG, WebP, AVIF or JPEG XL, resized with gentle sharpening, in sRGB or the photo's own profile, with or without camera details and location. The originals aren't touched.
- **Copy image** (**Ctrl+C**) puts one photo on the clipboard as a picture, ready to paste into email, chat or Word; with several selected it copies the files instead.

More: [Opening photos in your editor](GUIDE.md#opening-photos-in-your-editor), [Exporting copies](GUIDE.md#exporting-copies).

## Organizing your files

SnapShack only changes your files when you ask it to, and **Ctrl+Z** takes it back.

- **Rename** (F2), **Move to**, **Copy to** and **Delete** (to the Recycle Bin) from the right-click menu. ON1 and `.xmp` edit files go with their photo.
- **Drag and drop** photos and folders onto a folder in the tree or a folder tile, like in Explorer: move on the same drive, copy to another, Ctrl to copy, Shift to move. Drag in from Explorer, or out to Explorer, the desktop or an editor.
- **Rotate** with **Ctrl+R** and **Ctrl+L**. JPEG and TIFF get a new orientation tag, the same small note a camera writes, so the picture isn't re-saved and keeps its quality. Other types aren't changed; SnapShack remembers the turn.
- **Undo** (Ctrl+Z) brings back deletes, moves, copies, renames, rotations and ratings, even after you've opened another folder.
- **From Explorer:** the setup adds SnapShack to **Open with** and **Browse with SnapShack** to folders' right-click menu. It never takes over which app opens your photos; you choose that in Explorer.

More: [Deleting, moving, copying and renaming](GUIDE.md#deleting-moving-copying-and-renaming), [Rotating](GUIDE.md#rotating), [Opening photos from Explorer](GUIDE.md#opening-photos-from-explorer).

## Keyboard shortcuts

Nearly everything has a key. Press **?** for a window with the keys for the screen you're on, and a box to find one.

![The Keyboard shortcuts window showing the grid's keys, with a find box at the top](docs/shortcuts.png)

The full tables are in the guide: [Keyboard shortcuts](GUIDE.md#keyboard-shortcuts).

## Supported files

| | |
|---|---|
| Photos | JPG, PNG, TIFF, HEIC/HEIF, WebP, AVIF, BMP, GIF (animated GIFs play), ICO icons |
| RAW | Nikon NEF/NRW, Fujifilm RAF (X-Trans too), DNG (including phone RAW), Canon CR3/CR2/CRW, Sony ARW/SR2/SRF, Olympus ORF, Panasonic RW2, Pentax PEF, Samsung SRW, Leica RWL, Hasselblad 3FR, Phase One IIQ, Minolta MRW, Kodak DCR/KDC, Epson ERF |
| Photoshop | PSD, PSB (needs "Maximize Compatibility", see the guide) |
| 3D models | 3MF (Bambu Studio, PrusaSlicer and others: the plate picture inside), STL, OBJ, PLY, glTF/GLB (drawn) |
| Video | MP4, MOV, AVI, MTS/M2TS, MPG, 3GP, WMV, M4V, MKV, camcorder MOD/TOD/DV/VOB/M2T/TS, WebM, 3G2, FLV (H.264, HEVC, MPEG-4, Motion JPEG, MPEG-2 and more) |

## Where SnapShack keeps things

Thumbnails, settings and a log are in `%LocalAppData%\SnapShack`. Deleting that folder resets SnapShack; thumbnails are rebuilt as you browse. Your photos are never touched by that.

## Credits

The photos in the screenshots are CC0 photos from Wikimedia Commons: see [the photo credits](docs/CREDITS.md).

## Licence

Free to use. See [LICENSE](LICENSE). SnapShack includes third-party software under its own licences: see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
