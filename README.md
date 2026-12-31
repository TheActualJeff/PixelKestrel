<p align="center"><img src="pixelkestrel.png" width="104" alt="PixelKestrel golden eye and kestrel"></p>
<h1 align="center">PixelKestrel</h1>
<p align="center"><strong>Image browser and viewer for Windows</strong><br><strong>Free for any use, including personal and commercial work.</strong><br>Watch new renders arrive, compare versions and collect your favorites without moving the originals.</p>
<p align="center"><a href="Download.md"><strong>Download for Windows x64</strong></a> · <a href="#first-steps">First steps</a> · <a href="#supported-formats">Formats</a> · <a href="#credits">Credits</a></p>

[Download Setup](https://github.com/TheActualJeff/PixelKestrel/releases/download/v0.1.34/PixelKestrel-Setup-v0.1.34.exe) · [Download portable](https://github.com/TheActualJeff/PixelKestrel/releases/download/v0.1.34/PixelKestrel-v0.1.34.exe) · [SHA-256 checksums](https://github.com/TheActualJeff/PixelKestrel/releases/download/v0.1.34/SHA256SUMS.txt)

![The Horizons Live Collection in Classic, with a grid of twenty landscape illustrations](collections-classic.png)

## From a folder full of renders to a shortlist

**Follow a batch as it finishes.** Point a Live Collection at your output folder and include subfolders. If ComfyUI starts a new date folder overnight, the collection picks it up. Pause updates while you review a set, then resume to catch up.

**Find the version you want.** Compare two images side by side. Star the ones worth keeping or drop a few into the Basket for later. Filter by badge across nested folders to bring back your favorites or images with embedded workflows.

**Arrange a folder by hand.** Drag one or more thumbnails between images. Switch back to **Sort → Custom** any time to restore the order you saved for that folder. Drag collections and favorite folders up or down to put the ones you use most at the top.

**Keep the files where they are.** Add an image to several collections without creating extra copies. Each collection remembers its own sort order.

## First steps

1. Open a folder and double-click a thumbnail to view it fullscreen.
2. Middle-click to switch to the Filmstrip Viewer. Pick a neighboring image along the bottom, then middle-click again to return to fullscreen.
3. Right-click an image in fullscreen and choose **Add to Collection**. Press **Esc** to return to the gallery.

![Filmstrip Viewer displaying Daybreak and the neighboring images in the set](filmstrip-classic.png)

## Make it yours

**Folder Colour** — Right-click a folder and choose **Folder Colour**. Pick a colour, rename the six labels under **Edit Labels…**, or use **Clear Colour**. The colours appear in the folder tree and gallery and stay local to PixelKestrel.

**Save Frame** — Open an animated GIF or WebP in the viewer. Move the pointer to show the pause and save buttons, or right-click and choose **Save Current Frame As…**. Save the displayed frame as a full-resolution PNG with transparency. Use the play button to resume paused playback.

Rearrange toolbar buttons, customize mouse actions and keyboard shortcuts, or switch among three themes. Preview thumbnail sizes and spacing before you apply them.

![Gallery settings showing a live preview and thumbnail controls](settings-classic.png)

For large folders, open **Settings → Database & Cache → Build Thumbnail Cache**. Stop whenever you need to. Select the same folder again to reuse finished previews.

Drag commands onto the toolbar preview to add them, or drag a button off to remove it. Press **Esc** to cancel a drag.

![Classic toolbar customizer with the Golden Eye icons](toolbars-classic.png)

[Installation and cache tips](Download.md)

## Supported formats

**Amiga images** — Open indexed ILBM and 8-bit chunky PBM images with .iff, .ilbm or .lbm extensions. The viewer supports ByteRun1 compression, HAM6, HAM8, Extra Half-Brite, ILBM masks, transparent color indices and pixel aspect correction. IFF animations and 24-plane images are outside this release.

**Phone photos** — JPEG thumbnails and the viewer follow the camera’s orientation tag. Older JPEG thumbnails refresh as needed. The original files stay untouched.

Browse JPEG, PNG, GIF, WebP, BMP, TIFF, ICO, JPEG XR, JPEG XL, PSD and XCF files. AVIF and camera RAW support depend on the decoders installed in Windows. Layered previews may differ from the original editor. Open **Help → System Information** to check your computer.

## Credits

**Designed by Jeff. Built with Lyra.**

*PixelKestrel was developed with AI assistance using OpenAI’s ChatGPT and Codex.*

PixelKestrel uses the [Microsoft .NET Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), [JPEG XL](https://github.com/libjxl/libjxl), [WebP and SharpYUV](https://github.com/webmproject/libwebp), [XZ Utils (liblzma)](https://github.com/tukaani-project/xz) and other libraries. See the [current third-party notices](THIRD-PARTY-NOTICES.txt) for component credits, license texts and patent grants.

PixelKestrel is a free download. The application source is private.
